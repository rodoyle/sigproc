---
date: 2026-12-01
status: draft — planning only
source: infra (consider a common VLAN for all wired NICs, or otherwise isolate sigproc/waterfall traffic)
depends_on: docs/plans/service-c2-and-networking.md (Decision 5), docs/plans/unicast-retirement.md
related: docs/plans/channelizer-amd64-and-node-placement.md, docs/plans/capture-throughput-benchmark.md
---

# LAN topology and traffic isolation

Infra's suggestion: put all wired NICs in the K3s cluster on a common VLAN, or
otherwise isolate sigproc/waterfall traffic. This records what the current
configuration *requires*, what isolation would buy, and what it would break.

## What the current design assumes about the LAN

These are hard constraints encoded in code and config, not preferences:

* **Multicast does not route here.** `[forwarding.multicast] ttl = 1`, so a router
  hop decrements it to zero and drops it. Senders and receivers must share an L2
  segment (or have an mrouter that is deliberately configured).
* **The group and interface are pinned.** `group = 239.255.49.2`, `port = 4820`,
  `interface = 192.168.0.55` - a literal node address. Re-addressing a segment
  without editing this config silently moves the sender to a different interface.
* **Control is an exact peer tuple.** `[control] ctrl_addr = 192.168.0.55`,
  `ctrl_port = 4991`, `authorized_controller = "192.168.0.15:50000"`. The Windows
  host is authorized by its address *and* source port. A VLAN that changes either
  endpoint's address breaks control until the config is changed with it.
* **Capture is `hostNetwork: true`** on the Pi, so its traffic is on whatever
  segment that host's NIC is on, and it competes with nothing else on that NIC
  except its own control and metrics.

## What isolation would buy

1. **A real boundary for an unauthenticated mutation endpoint.** The channelizer's
   `POST /config` has no auth, and a NodePort (the only LAN-exposure mechanism
   available, since infra's kubectl cannot bind the node address via
   port-forward) binds *every* node's address on whatever segment the node is on.
   A dedicated segment limits both blast radius and casual exposure - though it is
   a compensating control, **not** authentication. Same lesson as the VRT path:
   trusted network is not a credential.
2. **Containment of the multicast flood.** 8 MB/s at 2 MS/s today, potentially
   40 MB/s at 10 MS/s (see `capture-throughput-benchmark.md`). Keeping that off the
   household/desktop segment is worth doing on its own.
3. **A named place to put the L2 duplicate-frame investigation.** The double-frame
   problem is a path property that appears only on the wired segment. A VLAN with
   IGMP snooping makes "which device re-injects the frame" a bounded search
   instead of a flat-LAN hunt.

## What isolation would *not* buy

* **It does not remove the duplicate frames.** If an AP/extender/WDS path is
  re-injecting the frame (see `unicast-retirement.md`), it will keep doing so
  inside a VLAN unless that device is moved or reconfigured.
* **It does not make Cilium/Multus viable.** That is a BTF/eBPF limitation on the
  Pi, unrelated to L2 separation.
* **It does not solve the channelizer's input path.** A pod on a VLAN still cannot
  join multicast without `hostNetwork`, Multus, or a routed multicast path.

## Shape to design against (not decided)

```text
        +--------------------------- VLAN A: trusted ops (management) -------+
        |  Windows workstation 192.168.0.15    k3s control plane / API       |
        +----------------------------+---------------------------------------+
                                     |
                        trunk (802.1Q) on wired uplinks
                                     |
        +--------------------------- VLAN B: RF data plane ------------------+
        |  rpi-four-2 (capture, hostNetwork)  x86 host (channelizer/demod)   |
        |  multicast 239.255.49.2:4820        waterfall consumer             |
        +--------------------------------------------------------------------+
```

The decision inside this shape is *how much* moves to VLAN B: only the RF/data
path (control stays on A), or the whole cluster (which costs an authorised
controller re-addressing and re-pinning of the config tuples).

## Migration steps, in an order that cannot lock us out

1. **Inventory the L2 path first.** Which devices are between the capture host and
   the wired receivers, and which of them can carry a tagged VLAN? This is also
   the duplicate-frame evidence gathering, so it is not extra work.
2. **Create the VLAN on one switch, one trunk, and one test host.** Prove
   multicast delivery (`test/vrt_listener.py --interface <vlan addr>`) and control
   (a query-only `vrt_lan_control.py query --trusted-lan` from the authorised
   host) *before* moving the sender.
3. **Move capture last**, because it holds the sole B210 and its config pins an
   interface address. Its `[forwarding.multicast] interface`, `[control]` block and
   `authorized_controller` must change in the same edit as the addressing, or the
   stream lands on the wrong interface and control stops answering.
4. **Keep a rollback:** the old flat-LAN addressing stays documented until a full
   sweep and a waterfall observation have passed on the new segment.

## Acceptance

* One copy per datagram on the data-plane segment, measured with two receivers on
  that segment (the existing two-subscriber byte-identical check).
* Control reachable from exactly the authorised host tuple and refused from an
  unauthorised address on the same segment.
* The RF data plane carries no traffic other than sigproc/waterfall streams and the
  control/metrics sockets they need.
* Capture's pinning (`interface`, `ctrl_addr`, `authorized_controller`) is updated
  atomically with the addressing change, and the restore path is written down.

## Open questions

* Does the AP/extender path support 802.1Q trunking at all, or does the copier sit
  on a device that cannot?
* One VLAN for the whole cluster, or split data-plane from control-plane?
* Does the waterfall UI stay on the trusted segment (it is a browser client) while
  its consumer sits on the RF segment?
* Address plan: DHCP reservations vs static, and who owns the DHCP scope.
* Does isolating the segment make the NodePort exposure decision easier or harder
  (fewer hosts reachable, but no auth either way)?
