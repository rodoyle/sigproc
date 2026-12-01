---
date: 2026-11-25
status: cancelled 2026-12-01 — retained as a prerequisite checklist and blocker record
owns: sigproc (Windows sweep client)
depends_on: infra (configmap patches, image restarts, C2 route)
---

# Live 140-150 MHz sweep: run plan and prerequisites

Run `sigproc-sweep` from the native Windows host against the deployed chain and
record every requested and applied step, the observed reception, and the
restoration of the original settings.

## Why this was cancelled

The operator cancelled the live-sweep goal on 2026-12-01, before the run. Not
because the controller is wrong - its unit and simulated-socket tests pass - but
because the chain could not be driven, and because the run exposed a design
question that has to be settled first.

The blockers, in dependency order:

1. **The channelizer pod could not start.** `sigproc-channelizer-54b56c955b-rxpw2`
   sat at 0/1 for 44+ minutes failing to pull its image (`lookup ghcr.io: Try
   again`), while host-network capture kept streaming. Pod networking on
   rpi-four-2 was broken; a rollout restart would have produced a second dead pod.
2. **The applied Service has no C2 port.** Live `svc/sigproc-channelizer` exposes
   only 4810/UDP and 8080/TCP. The repo's manifests already declare
   `containerPort: 4820` (`deploy/channelizer-deployment.yaml:92-93`) and
   `c2_listen = "0.0.0.0:4820"` (`deploy/channelizer-configmap.yaml:43`), so the
   applied Service object is older than the code and needs re-applying.
3. **LAN exposure is unauthorised.** Infra's `kubectl` runs on Windows, so
   `port-forward --address 192.168.0.55` cannot bind; the only mechanism is a
   NodePort, which binds every node's LAN address, against an unauthenticated
   `POST /config` and a flannel that does not enforce NetworkPolicy.
4. **Both configmaps must change before startup.** Capture applies analog
   bandwidth only at init, so 145 MHz / 10 MS/s / 10 MHz BW has to come from
   config, not a live execute - otherwise 8 of 10 MHz is filter skirt.
5. **10 MS/s on the Pi is unmeasured, and was unmeasurable that night.** The node
   was flapping, so any drop would have been indistinguishable from the flap.

What the attempt produced anyway, and why it is worth keeping:

* The live chain was independently verified from Windows: multicast
  `239.255.49.2:4820` decoding 317 data + 1 context per second, zero invalid, at
  915 MHz / 2 MS/s.
* The channelizer's C2 port, listener and container port were confirmed in the
  manifests, so the Service mismatch is a deployment lag, not a design gap.
* Waterfall's consumer was found to hold **stale metadata by construction**: its
  centre frequency is a static CLI flag, the VITA49 context payload is never
  decoded, and rows carry no per-row frequency at all. It is therefore not a
  witness for a sweep, which is why their own decision record now segments the
  waterfall into per-dwell panels.
* The consumer's socket buffer (425,984 B) is already dropping at 2 MS/s, so a 5x
  rate increase would drown it - a prerequisite recorded in
  `capture-throughput-benchmark.md`.

The design question the run forced, now recorded in
`survey-modes-and-orchestration.md`: 140-150 MHz is *one* dwell at 10 MS/s, so
this controller is a band-at-once channel walk, not a wideband survey. A
400-700 MHz survey is a different problem with a moving centre.

## Observed starting state (2026-11-25, verified from Windows)

`python test/vrt_listener.py --group 239.255.49.2 --port 4820 --interface 192.168.0.15`
decoded, in one second, 317 data packets and 1 context packet from
`192.168.0.55:36117`, zero invalid, context reporting:

    frequency 915.000 MHz   rate 2 MS/s   bandwidth 2 MHz   gain 30 dB

So capture is healthy and the LAN multicast path works. Two facts also learned
the hard way, both of which shaped this plan:

* `192.168.0.55:9087` (capture metrics) refuses TCP from the Windows host, so
  multicast is the only observation path available from here.
* The channelizer's C2 is a `ClusterIP` on 4820, so it is not reachable from the
  LAN at all today.

## Why the chain has to be reconfigured, not just retuned

The sweep holds the radio still and walks the band by moving only the
channelizer's digital channel. Three independent config facts block that:

1. **Span.** A 10 MS/s capture spans exactly 140-150 MHz, so 800 channels of
   12.5 kHz tile the licensed band with no RF retune mid-sweep. At the current
   2 MS/s the capture spans 1 MHz and the band is unreachable.
2. **Analog bandwidth.** Capture applies `bandwidth` only at startup
   (`capture/src/capture.rs` calls `set_rx_bandwidth` once during init), and no
   client in the repo sends a bandwidth execute: `test/vrt_set_rate.py` sets rate
   only, and `vrt_lan_control.py tune` is deliberately RF-frequency-only. A
   10 MS/s stream through a 2 MHz filter carries signal across roughly +-1 MHz
   of the 10 MHz span, so eight of ten megahertz would be skirt and noise. The
   sweep would "cover" the band while observing nothing, which is exactly the
   unobserved reception this goal forbids claiming.
3. **Channel plan.** The channelizer derives its channel plan from
   `[rf] sample_rate`. A 10 MS/s input with a 2 MS/s config maps every digital
   offset to the wrong absolute frequency - the sweep would report success while
   tuning somewhere else.

## Cluster-side prerequisites (infra owns kubectl)

### 1. Channelizer C2 route

    kubectl -n default port-forward svc/sigproc-channelizer 14820:4820 --address 192.168.0.55

run on `rpi-four-2` so it binds the node LAN address. The sweep then uses
`192.168.0.55:14820`. A NodePort on that one port is an acceptable alternative,
but note `POST /config` is unauthenticated today (see
`sweep-controller.md`), which is why a scoped forward is preferred.

### 2. Both configmaps, then restart both deployments

Capture (`sigproc-config`, key `config.toml`), `[rf]` block - gain 30.0 and
antenna RX2 unchanged, `[forwarding]` and `[control]` untouched:

    center_freq = 145_000_000
    sample_rate = 10_000_000
    bandwidth   = 10_000_000

Channelizer (`sigproc-channelizer-config`), `[rf]` block:

    center_freq = 145_000_000
    sample_rate = 10_000_000
    bandwidth   = 10_000_000

    kubectl -n default rollout restart deploy/sigproc deploy/sigproc-channelizer

The capture `[control]` block must stay as it is (`ctrl_addr 192.168.0.55`,
`ctrl_port 4991`, `authorized_controller 192.168.0.15:50000`): it is the
independent path used to query and restore receiver state.

## The run (Windows, this repo)

    ./target/release/sigproc-sweep.exe \
        --channelizer-c2 192.168.0.55:14820 \
        --start-hz 140006250 --stop-hz 149993750 --step-hz 12500 \
        --settle-ms 120 \
        --report-file docs/live/sweep-2026-11-25.json

Notes:

* No `--capture-c2`: capture HTTP C2 is not enabled in the deployed config, so
  the wideband fit check uses `--wideband-rate-hz 10000000` (the default).
  `--apply-rf` stays off: this run must not move the front end.
* 800 steps at 120 ms settle plus one observation each is roughly four to five
  minutes. The controller lock is held for the whole run, including restore.
* Every step records what the channelizer said it *applied*; a step whose
  readback disagreed would be counted as unconfirmed rather than as a success.

Bounded smoke first, to fail fast on a wiring mistake:

    ./target/release/sigproc-sweep.exe \
        --channelizer-c2 192.168.0.55:14820 \
        --start-hz 140006250 --stop-hz 140031250 --max-steps 5 \
        --report-file docs/live/sweep-smoke.json

## Verification, in the order it must be done

1. **Applied readback.** The report's `applied_matching()` count equals the
   number of steps attempted, and each step's `offset_hz` matches its target
   minus the fixed centre.
2. **Observed reception.** For a sample of dwell points, capture the channelizer
   output from the LAN and record power and peak offset, so the claim is
   "received on these channels" and not "tuned to these channels".
3. **UI context/sync.** The waterfall session confirms, from its consumer side,
   that displayed centre and span follow the applied readback and that the
   context stream does not go stale across retunes. This is the part the sweep
   cannot attest to on its own.
4. **Restoration.** The sweep restores the channelizer's original digital
   channel on every exit path and reports the readback. Then infra reverts both
   configmaps and restarts, and the same multicast listener must decode a
   context line reading 915.000 MHz / 2 MS/s / 2 MHz again.

## What this does not establish

* Sustained 10 MS/s over the Pi's USB 3 is unproven; if the stream drops, that
  is the concrete gap to record, not a band-coverage claim.
* Nothing here touches the CNI or the multicast-export migration; the unicast
  retirement gate (criterion 4: measured wired copies-per-datagram of 1.0)
  remains exactly where it was.
