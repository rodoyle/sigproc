---
date: 2026-12-01
status: draft — planning only
source: infra (channelizer is arm64-only; must move off rpi-four-2)
depends_on: docs/plans/lan-topology-and-isolation.md, docs/plans/survey-modes-and-orchestration.md
related: docs/plans/capture-throughput-benchmark.md
---

# Channelizer on amd64, and where it should live

Infra's finding: `sigproc-channelizer` images are arm64-only, and the channelizer
has to move off `rpi-four-2` (where capture must keep the sole B210). This records
why it is arm64-only, what an amd64 build actually requires, and what moving it
forces us to decide.

## Why it is arm64-only today (verified in this repo)

It is pinned in four independent places, so no single change is sufficient:

| Where | Pin |
| --- | --- |
| `channelizer/Dockerfile:23`, `:68` | `FROM --platform=linux/arm64 ...` |
| `deploy/channelizer-deployment.yaml:33` | `nodeSelector: kubernetes.io/arch: arm64` |
| `deploy/kaniko-channelizer-job.yaml:51`, `deploy/kaniko-job.yaml:46`, `deploy/gha/kaniko-chain-rc.yaml:30-31` | kaniko jobs only run on `kubernetes.io/arch: arm64` |
| `.github/workflows/channelizer-test-build.yml:19` | `runs-on: ubuntu-24.04-arm` |

Images are built *in-cluster* by kaniko on the Pi node (the RC workflow is
deliberately kaniko-driven so GitHub Actions never holds registry credentials), so
"the image is arm64" is a consequence of *where kaniko runs* as much as of the
Dockerfile pin.

## Portability is not the problem

Checked rather than assumed: `common/` and `channelizer/` contain **no**
`cfg(target_arch = ...)` gates and **no** NEON/AVX/SSE intrinsics. The DSP is
portable stable Rust, and both base images (`rust:latest`,
`debian:trixie-slim`) are multi-arch. So this is build configuration and node
placement, not a port.

One caveat worth stating: the performance targets in `AGENTS.md` (16-bit IQ at
60 MSPS) will eventually *want* SIMD. Nothing today depends on it, but the moment
an aarch64 intrinsic lands, amd64 needs its counterpart - so the first intrinsic
should arrive behind a portable fallback.

## Options

**A. Switch the channelizer to amd64 only.** Drop the `--platform` pin in its
Dockerfile, point its kaniko job at an amd64 node, move the deployment's
nodeSelector to amd64. Simplest; loses arm64 channelizer images, which is
acceptable if the channelizer is leaving the Pi permanently.

**B. Multi-arch manifest list.** Build per-arch images and publish one tag
(`docker manifest create` / `crane`, or buildx with QEMU). Keeps both usable, costs
build time and a combining step, and either needs registry credentials in GitHub
Actions (which the RC workflow deliberately avoids) or a second in-cluster job plus
a combine step.

**C. Two kaniko jobs, same tag, arch-suffixed then combined.** Compromise: no GH
credentials, no QEMU emulation for the DSP build, one manifest list at the end.
Needs an amd64 build node and a small combine job.

Recommendation: **A** now, **C** later if the arm64 image keeps a consumer (the Pi
keeps capture; the channelizer's gate jobs also pin arm64 today and would need the
same treatment).

## What must be decided before it moves

1. **An amd64 node with kaniko and enough disk.** Infra owns whether one exists
   and which; the build jobs carry taints/tolerations worth preserving.
2. **How the channelizer receives its input.** Its Service declares `vita49-in`
   4810/UDP and its config listens on `0.0.0.0:4810`, but the capture configmap
   lists only a unicast destination for waterfall and the LAN multicast group -
   **no channelizer destination appears there**. A non-host-network pod cannot
   join LAN multicast, so today's intended live path is unproven. This must be
   settled together with the placement, because it decides whether the pod needs
   `hostNetwork`, a routed multicast path, or a unicast destination from capture.
3. **The C2 exposure decision** still blocks driving it from the LAN (see
   `live-sweep-run.md`): an amd64 pod elsewhere does not by itself make 4820
   reachable, and the endpoint is still unauthenticated.
4. **Whether the channelizer follows or replaces the survey's dwell logic** - open
   question 5 in `survey-modes-and-orchestration.md`.

## Confirmed 2026-12-01: two independent failures, only one of them is arch

Infra ran the image on a healthy amd64 node and got, verbatim:

    exec /usr/local/bin/sigproc-channelizer: exec format error

That is definitive for the arch question: there is no amd64 manifest, so a pull
succeeds and the container dies at exec. It also means an amd64-only image is the
right first step *even if* the channelizer stays on arm64 otherwise, because it is
what makes a healthy repro possible at all.

On `rpi-four-2` (correct arch) it does something different: it starts and exits
with code 1 **in the same second** (`startedAt == finishedAt`), restart count
climbing, no termination message. That is a startup failure, not an arch failure,
and it is not yet diagnosed: the kubelet on `.55` answers `:10250` with 502 through
the API server intermittently, and the container leaves no message.

What has been ruled out, by running the deployed config through this repo's binary:

* **Not a config rejection.** Extracting `config.toml` from
  `deploy/channelizer-configmap.yaml` and running
  `sigproc-channelizer --config <it> --dry-run` resolves the full channel plan
  (input 2 MS/s, offset 200 kHz, output 50 kS/s, decimation 40, two stages) and
  exits 0.
* **Not the forwarding destination failing to resolve.** The deployed host
  `vita49-demod.default.svc.cluster.local` does not resolve off-cluster either, and
  the binary logs a warning and keeps going: "does not resolve yet; capture will
  continue and forwarding will begin automatically once it resolves".
* **Not a bind conflict in isolation.** A normal start binds metrics 8080, C2
  4820 and the VITA49 input 4810 with no error and then waits.

So the failure is environmental or specific to the live object, not to the code
path we can exercise: most likely the live ConfigMap differs from the repo's, or
the pod's environment (user 10001, mounts, args) breaks something the local run
cannot see.

What infra can run to capture stderr (entrypoint is `ENTRYPOINT
["/usr/local/bin/sigproc-channelizer"]`, user 10001, no args in the image):

    # 1. Safe, read-only: does the config even resolve on that host?
    /usr/local/bin/sigproc-channelizer --config /etc/sigproc/config.toml --dry-run

    # 2. The real start, capturing stderr and the exit code:
    /usr/local/bin/sigproc-channelizer --config /etc/sigproc/config.toml; echo "exit=$?"

And worth pasting in full, since they cannot be diffed from here: the live
`sigproc-channelizer-config` ConfigMap, the pod's `command`/`args`/`securityContext`
after templating, and any `kubectl logs --previous` output once the kubelet
answers.

Filed by infra as **BUG-2026-12-01-01** in `D:\src\infra
docs/bugs/BUG-2026-12-01-01-sigproc-channelizer.md` (commit 8d611a5), which is the
durable record to work from. Their note also records that the earlier pull
failures on that node were transient node-side, so image auth is not worth
investigating.

Response to their three asks:

* **(a) `terminationMessagePolicy: FallbackToLogsOnError`** - applied in
  `deploy/channelizer-deployment.yaml` on the channelizer container. Cheap,
  manifests-only, and it converts an opaque same-second exit into something the API
  server can surface even when that node's kubelet will not serve logs.
* **(b) multi-arch** - see the options above. arm64-only is not intended; the
  scheduling pin is a workaround, not a design decision.
* **(c) the startup contract** - `ENTRYPOINT ["/usr/local/bin/sigproc-channelizer"]`,
  no `args` in the image or the Deployment, config path from `SIGPROC_CONFIG`
  (`/etc/sigproc/config.toml`), `RUST_LOG=info`, uid 10001, `readOnlyRootFilesystem:
  true`, no writable path needed at startup. So the reproduction is exactly:
  `/usr/local/bin/sigproc-channelizer --config /etc/sigproc/config.toml`.

## Steps (option A)

1. Remove `--platform=linux/arm64` from `channelizer/Dockerfile` (both stages) - or
   replace with `ARG TARGETPLATFORM` if option C is chosen later.
2. Add an amd64 kaniko job (nodeSelector `kubernetes.io/arch: amd64`) that pushes
   `ghcr.io/rodoyle/sigproc-channelizer:<sha>` and `:latest`.
3. Move the deployment's nodeSelector to amd64 (or drop it once the input path is
   explicit rather than accidental).
4. Re-apply the Service so the `c2` port exists (it does not on the cluster today;
   see `live-sweep-run.md` blocker 2).
5. Verify by running the pod and reading `/state` from inside the cluster before
   asking for any LAN exposure.

## Acceptance

* `docker manifest inspect ghcr.io/rodoyle/sigproc-channelizer:latest` reports
  `amd64` (and `arm64` too, if option C).
* The pod runs on a non-Pi node, consumes the wideband stream, and returns an
  applied readback that matches a requested channel.
* No remaining arm64-only pin in the channelizer's path: Dockerfile, kaniko job,
  deployment, and gate job all consistent.
* The Pi keeps exactly one B210 owner, and capture is untouched by this move.

## Open questions

* Does the Pi keep any channelizer workload (the gate jobs), or do they also move?
* Is the eventual destination an x86_64 K8s host on the same L2 segment as the
  multicast source - which is exactly the question
  `lan-topology-and-isolation.md` exists to answer?
* Does the amd64 build change the toolchain snapshot enough to matter
  (`rust:latest` floats)?
