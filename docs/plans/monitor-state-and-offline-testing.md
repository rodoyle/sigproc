---
date: 2026-12-01
status: decided direction — planning only, nothing implemented
depends_on: docs/plans/unicast-retirement.md, docs/plans/integer-hertz-convention.md
related: waterfall docs/plans/web-ui.md, docs/plans/live-sweep-run.md
---

# Monitor state, offline-first testing, and the corpus we do not have

This records three linked decisions taken on 2026-12-01: park channelizer and
demod as delivery targets, get the **monitor** state working end to end over
multicast with tests that do not require luck, and make a triggered recorder the
thing that produces the test corpus for the parked services.

## Where the chain actually stands

| Service | State | Reality |
| --- | --- | --- |
| `sigproc-capture` | 1/1 Running, streaming 2 MS/s | the only healthy member; sole B210 owner |
| `sigproc-channelizer` | 0/1, crash-looping | BUG-2026-12-01-01: no amd64 manifest; exits 1 in the same second on arm64 |
| `sigproc-demod` | 0/1 | downstream of a service that cannot start |

The honest description of the working chain today is:

```text
B210 -> sigproc-capture --VITA49/UDP--> multicast 239.255.49.2:4820 -> waterfall consumer
```

Everything else on the diagram is aspiration until it runs.

## Decision 1 — park channelizer and demod

They are parked as *features*, not abandoned as *bugs*:

* **Scale both to 0 replicas.** A pod cycling `Terminating -> Pending -> Error` is
  a permanent false signal; it makes the chain look broken and trains everyone to
  ignore the dashboard that matters. Keep the manifests, keep
  BUG-2026-12-01-01 open, and stop pretending they are part of the live path.
* **Both were designed ahead of evidence.** Live capture of a dynamic spectrum
  with multiple simultaneous channels is ambitious, and observing that in the wild
  takes luck or prior knowledge of where to look. Testing the channelizer against
  a real 915 MHz ISM band is a race against silence.
* **They were being validated through live deployments.** That is the real
  complaint: the crates have unit and simulated-socket coverage, but the failures
  that actually bit us (arch mismatch, same-second startup exit) could only be
  found in a cluster. Live testing was being used for discovery rather than
  confirmation.

## Decision 2 — the test rule this replaces it with

> Every live failure becomes a replayable fixture or a container-level test before
> it is closed.

Two corollaries:

* A unit test cannot catch "the image has no amd64 manifest" or "the container exits
  before it can log". A **one-shot Job** running the real image with the real
  config, securityContext and mounts can, and costs one manifest. That Job is the
  answer to BUG-2026-12-01-01 part 2, and it belongs in the gate set for any service
  we deploy - not only the channelizer.
* `kubectl exec` is not a debugging tool for a container that exits in the same
  second: there is nothing to attach to. A Job that runs `--config <real> --dry-run`
  answers the config question in one shot, and a Job that runs the real start
  answers the runtime question, with `terminationMessagePolicy:
  FallbackToLogsOnError` putting the stderr into pod status.

## Decision 3 — monitor state is the focus

`monitor` (from the state machine in `survey-modes-and-orchestration.md`) means:
the RF centre, rate and bandwidth are **fixed and published**, and nothing retunes
underneath the display. That is the only state in which a live PSD is truthful,
and it is the state we can test without needing a signal to appear.

Monitor acceptance gates, in the order they should be proven:

1. **Context truthfulness.** The context packet's centre, rate and bandwidth match
   the configuration and the applied readback, in integer hertz.
2. **Per-row metadata.** Rows carry `center_hz` and `sample_rate_hz`; a row that
   cannot name its centre is labelled approximate and never promoted.
3. **Consumer resilience.** No drops over a sustained window at 2 MS/s with the
   socket buffer raised, measured from drop counters rather than inferred.
4. **Restart resync.** Kill and restart the producer; the consumer re-joins the
   group and resumes without stale metadata.
5. **Duplicate tolerance.** The wired segment delivers ~2 copies per datagram
   today; a consumer either dedupes explicitly or is demonstrated to tolerate it.
6. **Live confirmation.** The same gates, once, against the real chain - as
   confirmation, not as discovery.

Gates 1-5 are testable offline: `fixture` already generates VITA49 files, and
`test/mcast_emit_probe.py` can put synthetic traffic on the group. What is missing
is a golden-file corpus and a consumer-side harness in the waterfall repo.

## Decision 4 — metadata comes from the context packet, not the controller

For the per-row centre question (waterfall 53ce6d1 added the fields), the decided
shape is: **the consumer decodes the VITA49 context packet** of the stream it
actually receives.

* The context packet carries what the radio and DSP *applied*. A controller
  pushing its *intent* would let the UI display a centre the chain never reached -
  the same class of error as the static `--center-freq` flag, only better plumbed.
* The consumer's `/stats` server stays GET-only. No second mutation endpoint on an
  unauthenticated network path.
* Producer-to-stream mapping matters: a **wideband** consumer decodes **capture's**
  context; a **narrowband** consumer decodes the **channelizer's**, because each
  stream's context describes that stream. Never decode a context from a stream the
  consumer does not receive.
* Band-at-once surveys need nothing else: the RF centre does not move, so the plot
  is honest throughout and only the channel selection steps. Band-in-steps falls
  out naturally - a context centre change *is* a dwell boundary.
* Replay is covered by writing context into the fixture. `fixture` already emits
  type-4 packets, so replay is honest without a push endpoint.

Decoding detail worth recording because it caused a false alarm: capture's context
reports `frequency_hz = 914999999.999999`, and the cause is that UHD represents
frequencies as `double` while the LO tunes in finite steps. The authoritative values
come from the tune itself (`tune_result_t`: `actual_rf_freq` plus `actual_dsp_freq`,
the pair the UHD tools print as "Actual TX Freq"), which capture currently discards in
favour of a fresh `get_rx_frequency` - so the DSP half of the tune is lost. Display
rounds to integer hertz; the separate RF and DSP values stay available so a real
quantisation step is not hidden. See `integer-hertz-convention.md`.

## Decision 5 — a triggered recorder is how the corpus gets built

Parking the channelizer does not make it testable; a corpus does. Nobody can
schedule a dynamic multi-channel signal at 915 MHz, so we record one when it
happens and replay it forever.

Design points that decide whether it works:

* **Pre-roll ring buffer.** A recorder that starts writing at the trigger captures
  the half-second *after* the event. Keep N seconds of history so the trigger lands
  mid-file.
* **Absolute VRT timestamps preserved**, so a replay is faithful and files from
  different times are comparable.
* **The same file format `fixture` emits**, so `channelizer --input replay --file`
  works unchanged and no second parser appears.
* **Bounded disk with a retention policy**, because a dynamic-spectrum recorder
  will fill a card without being asked twice.
* **A JSON sidecar**: centre, rate, bandwidth, trigger source, threshold, sample
  count, file bounds. A bare IQ file with no provenance rots.
* **Simple triggers first**: power/occupancy threshold, external trigger, and a
  manual "record N seconds now". Resist a rich trigger language early.
* **A new `recorder` crate, not a mode of `sink`.** `sink` exists to *assert* and a
  recorder exists to *keep*; their failure modes are opposite (sink should fail
  loudly, recorder should keep writing through hiccups).

Bring-up order: ring buffer + continuous file writing first (prove the format and
the timestamps), then threshold trigger, then retention. Only after that does the
channelizer get a corpus to be tested against.

## Consequences worth stating

* **The Pi is not network bound.** 2 MS/s costs ~131 Mbit/s (13% of gigabit) and
  the CPU peaks at 1.1 of 4 cores, with the wireless NIC idle. The ceiling is
  CPU/USB, not the link - so the VLAN/Cilium/Multus work was solving a problem we
  do not have, and the recorder (local disk, no network) sidesteps the ceiling
  entirely.
* **Unicast retirement is still worth doing**, for capacity (it halves the sender's
  egress) and for removing a second copy from every consumer's inbox.
* **Nothing here unblocks the 140-150 MHz sweep**, and nothing should: the sweep
  needs a running channelizer, which needs the bug fixed and a host that can join
  the group.

## Open questions

1. Where does the recorder write on the Pi - local disk with what retention, or a
   PVC? What is the realistic write bandwidth at 2 MS/s (8 MB/s) versus card
   endurance?
2. Does the sidecar need to be one JSON per file, or an index file per directory?
3. Which service "owns" monitor state: capture publishes it implicitly through
   context; does anything need to expose it as a first-class state, or is that
   premature until survey lands?
4. Does the waterfall consumer want to run offline against a golden corpus too, or
   is the emitter enough?
5. Trigger ownership: should the recorder trigger on channelizer-class occupancy,
   or on raw wideband power? The former needs a running channelizer, which argues
   for the latter first.

## Non-goals

* No CNI migration, no Multus, no VLAN work in this pass.
* No change to capture's RF or to the B210 ownership.
* No claim that any of this is implemented. This document records decisions and
  their ordering, not progress.
