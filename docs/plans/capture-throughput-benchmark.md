---
date: 2026-12-01
status: investigation — not started
depends_on: list item 5 (Criterion benches at 50 MSPS), docs/plans/capture-rate-observability.md
related: docs/plans/survey-modes-and-orchestration.md, docs/plans/unicast-retirement.md
---

# Capture transport throughput: what the B210 produces vs what the host ships

The question: capture is proven at 2 MS/s, the B210 is capable of far more, and
nobody has measured where the shipped ceiling actually is. Every survey design
depends on that number, so it should be measured rather than assumed.

## Arithmetic first, because it bounds the answer

Payload is `sc16` IQ: 4 bytes per complex sample. Datagrams carry 360 samples
(1440 B) plus a 20-word VITA49 header (80 B), so 1520 B on the wire.

| Rate | Samples/s | Datagrams/s | Payload | Line rate (payload + headers) |
| --- | --- | --- | --- | --- |
| 2 MS/s (today) | 2,000,000 | 5,556 | 8.0 MB/s | ~68 Mb/s |
| 10 MS/s | 10,000,000 | 27,778 | 40.0 MB/s | ~338 Mb/s |
| 20 MS/s | 20,000,000 | 55,556 | 80.0 MB/s | ~676 Mb/s |
| 50 MS/s | 50,000,000 | 138,889 | 200.0 MB/s | ~1.69 Gb/s |

Two conclusions that do not need a measurement:

1. **1 GbE cannot carry 50 MS/s as sc16.** The usable ceiling is about 940 Mb/s,
   which is roughly 28 MS/s. A 50 MHz instantaneous dwell at sc16 needs 2.5 GbE or
   wider - or a narrower sample format, or capture-side aggregation (see the
   survey design's open question 4).
2. **The datagram rate, not just the byte rate, is a constraint.** At 50 MS/s it
   is ~139k datagrams/s, which is a per-packet CPU problem as much as a bandwidth
   one.

The measured datagram rate is consistent with this model: the consumer reports
5,748 unique packets/s against a predicted 5,556 at 2 MS/s.

## What is already known to be weak

* The consumer's socket buffer is 425,984 B, which is about 52 ms at 2 MS/s and
  **about 10 ms at 10 MS/s**. It is already dropping at 2 MS/s (observed `gaps`
  stepping 88 -> 205), so a 5x rate increase would drown it regardless of the
  transport ceiling. Raising `rcvbuf` (and `net.core.rmem_max`, since
  `SO_RCVBUFFORCE` needs privilege we may not have) is a prerequisite, not an
  optimisation.
* A drop measured while the node is unstable (see below) cannot be distinguished
  from a drop caused by the rate.

## Host topology to confirm, not assume

The Pi 4's gigabit Ethernet is attached through the SoC's own MAC/PHY path rather
than through the single PCIe 2.0 lane that feeds USB 3, so USB 3 capture and
wired egress should not be competing for the same ~4 Gb/s. That is worth
confirming with the infra agent against the actual board revision before any
transport conclusion is drawn from it. If they *do* share a lane, the ceiling is
lower than the GbE arithmetic suggests.

## Measured 2026-12-01 (infra, cadvisor over a 6 h window)

The link is **not** the current bottleneck, and the number explains itself:

| Metric | Value | Reading |
| --- | --- | --- |
| `eth0` transmit peak | 16.4 MB/s (~131 Mbit/s) | exactly 2 x the 8.2 MB/s stream |
| `eth0` receive peak | 8.5 kB/s | nothing inbound |
| `wlan0` transmit peak | 3.1 B/s | the wireless NIC carries nothing |
| CPU peak | 1.1 of 4 cores | at 2 MS/s |
| Capture `/metrics` | `primary_packets_sent_total` = `multicast_packets_sent_total` = 1,274,933 | each datagram is sent **twice: once unicast, once multicast** |

So ~131 Mbit/s is 13% of gigabit, and it is 2 x the stream because capture
forwards each datagram to both destinations by design (the additive dual-path
documented in `unicast-retirement.md`). Nothing about the current behaviour
requires an L2 copier to explain the byte rate.

Consequences for the rate question:

* 10 MS/s on the **current dual path** is ~655 Mbit/s of a 1 Gbit link - nominally
  possible, but it leaves almost nothing for anything else, and the Pi is already
  at 1.1 of 4 cores at 2 MS/s.
* 10 MS/s with the **unicast path retired** is ~328 Mbit/s, which is the same
  stream for half the link cost. That is an argument for retiring unicast purely
  on capacity grounds, independent of any duplicate-frame argument.
* Neither figure is safe to assume: both want a dedicated test window on a stable
  node, which is exactly what was unavailable on 2026-12-01.

## What to measure, in order

1. **Send-path ceiling.** How fast capture can emit datagrams at all: a loopback
   (127.0.0.1) or same-host consumer removes the wire from the equation and
   isolates `sendto` cost per packet.
2. **Receive-path ceiling.** The same traffic into the real consumer with
   `rcvbuf` raised, recording drop counters rather than inferring.
3. **Wire ceiling.** Steps 1-2 across the actual LAN, at 2, 10, 20 and 28 MS/s,
   for 10 minutes each, recording loss, gaps, and CPU per rate.
4. **Format options.** Jumbo frames if the path supports them; narrower samples
   (8-bit) if a survey needs more instantaneous bandwidth than 1 GbE allows.
5. **Aggregation.** If capture-side per-bin max-hold is built, measure the
   transport cost of the aggregated output instead of raw samples.

## Acceptance

* Sustained 10 MS/s for 10 minutes with zero drops end to end - the rate the
  survey designs currently assume.
* A measured ceiling above that, so the headroom is known rather than hoped for.
* Every claim backed by counters from both ends, with the node in a stable
  `Ready` window (see the infra note below), not just a short burst.

## Blocking context recorded 2026-12-01

None of the above can be trusted while the node is flapping: `rpi-four-2` could
not resolve `ghcr.io`, could not complete container sandbox operations, and had a
pod stuck `Terminating` for ~45 minutes, while host-network capture kept
streaming. A stable `Ready` window plus a host bundle
(`scripts/diagnose-rpi-node.sh`: dmesg undervoltage/throttle, containerd journal,
PSI) is the precondition for treating any throughput number as a property of the
software rather than of a sick node.

## Relation to list item 5

Item 5 adds Criterion benches to `common::dsp` at a 50 MSPS synthetic input. That
measures the DSP pipeline, not the transport. This plan is the transport half: the
same 50 MSPS framing, applied to VITA49 encode and socket send, including the
datagram-rate cost that the DSP benches cannot see.
