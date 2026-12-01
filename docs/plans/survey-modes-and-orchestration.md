---
date: 2026-12-01
status: draft — planning only, nothing implemented
depends_on: docs/plans/capture-throughput-benchmark.md, docs/plans/service-c2-and-networking.md
related: waterfall docs/plans/web-ui.md ("Views under a moving centre frequency")
---

# Survey modes: band-at-once vs band-in-steps

The word "survey" has been covering two different problems. They differ in
whether the RF centre moves, and almost every other decision follows from that.

## The distinction

* **Band-at-once** - the whole band of interest fits inside one capture. 140-150
  MHz is 10 MHz wide and fits in a single 10 MS/s (even 2 MS/s is 1 MHz, so 10
  MS/s is the honest figure). The RF centre never moves; only the channelizer's
  digital channel selection does. A live PSD of the whole band is truthful for
  the entire run, because nothing about the axis changes.
* **Band-in-steps** - the band is wider than the instantaneous bandwidth. A
  400-700 MHz survey is 300 MHz and needs many dwells, each captured at a centre
  the radio actually drove. Here the centre moves, and every time it moves, all
  previously drawn spectrum belongs to a different axis.

`sweep-controller.md` implements the first case for 2 m. It is **not** a wideband
survey, and its acceptance criteria should never be read as one.

## Two survey shapes, side by side

| | Band-at-once (single dwell) | Band-in-steps (N dwells) |
| --- | --- | --- |
| Example | 140-150 MHz at 10 MS/s | 400-700 MHz at <=50 MHz per dwell |
| RF centre | fixed for the whole run | steps per dwell |
| Capture state | `monitor` | `survey` |
| Live PSD | truthful throughout | truthful per dwell only |
| Channelizer | walks digital channels inside one stream | must be told each dwell's centre |
| Coverage claim | every channel or a named gap | every dwell, with gaps drawn as gaps |
| Fails if | a channel readback disagrees | dwells overlap, skip, or are relabelled |

## Capture state machine

The proposal under discussion (operator's), recorded here as the shape to design
against. Capture owns it because capture owns the RF front end.

```text
off --start--> monitor --survey request--> survey --dwell end--> monitor --stop--> off
                    ^                        |
                    +---- abort / restore ---+
```

* **off** - no stream, front end not tuned, no ownership claimed. State readable.
* **monitor** - centre, rate and bandwidth fixed and published in every context
  packet. This is the only state in which a live PSD is truthful. Any existing
  channelizer slice is valid because its input plan is stable.
* **survey** - centre follows a published dwell schedule. Rows must carry
  `dwell_id`, `center_hz` and `sample_rate_hz`; a finished dwell is immutable; an
  interrupted dwell is marked incomplete and never padded, interpolated or
  stretched.

Transition invariants:

1. `survey` is only reachable from `monitor`, never from `off` - a survey with no
   known starting state has nothing to restore to.
2. Leaving `survey` returns to the `monitor` settings that were active before it,
   read back and reported, not assumed.
3. A dwell's context packet is authoritative for that dwell; a row that cannot
   name its centre is labelled approximate and is never promoted to exact.
4. No automatic retry of an uncertain execute (same rule as the sweep
   controller): a lost reply leaves the dwell marked uncertain and stops the
   survey rather than re-sending.

## What each service owns

* **capture** - the state machine, the dwell schedule as the authority, the RF
  moves, per-dwell context (centre, rate, bandwidth), and restoration of the
  pre-survey settings on every exit path.
* **channelizer** - consumes one wideband stream. In band-at-once mode it walks
  digital channels and its input plan is stable. In band-in-steps mode it must be
  told each dwell's centre, or be bypassed for the duration - an open question
  below.
* **waterfall** - one panel per dwell, each labelled with its own centre and
  span, finished panels never relabelled; a survey is a fixed absolute axis with
  per-bin max-hold and occupancy %, unobserved bins drawn as gaps; the live
  spectrogram is dropped entirely when the centre steps faster than it can be
  labelled. Their decision record lives in `waterfall docs/plans/web-ui.md`.

## Acceptance gates

Band-at-once:

* every channel in the band visited and its applied readback matched, or a named
  gap with a reason;
* observations recorded per channel - "tuned to" is not "received on";
* the original channel restored and read back.

Band-in-steps:

* dwells tile the requested range exactly: no overlap, no skipped slice, and the
  union covers the range or the missing parts are named;
* each dwell's context centre equals the scheduled centre within the retune
  tolerance;
* occupancy is computed as observed bins over total bins, with unobserved bins
  excluded rather than interpolated;
* the pre-survey centre, rate and bandwidth are restored and read back.

Both:

* no coverage claim without observations, and no fabricated rows across a centre
  change. This is the failure the waterfall session caught: relabelling the axis
  for the newest batch silently mislabels every row already drawn.

## Open questions

1. **Is 50 MHz instantaneous even reachable?** The B210 can, but the transport
   arithmetic in `capture-throughput-benchmark.md` puts a 1 GbE sc16 ceiling near
   29 MS/s. Until that is measured, "<=50 MHz per dwell" is a target, not a fact.
2. **Dwell schedule clock.** Who timestamps dwell start/end, and are they aligned
   to the VITA49 timestamps so a consumer can attribute rows without guessing?
3. **Imperative vs declarative schedule.** The Cilium lesson applies: per-node
   imperative state is lost on restart. A schedule that lives only in a pod's
   memory cannot be reconstructed after a crash.
4. **Does aggregation belong on the capture side?** For a 300 MHz survey at
   10-50 MHz per dwell, shipping every dwell's samples is far more data than the
   final occupancy plot needs. A capture-side per-bin max-hold would cut the
   transport requirement by orders of magnitude - and would be a second,
   different output format.
5. **Channelizer role in band-in-steps.** Follow the dwells, or step aside and let
   the survey read wideband directly?
6. **Authorisation.** The state machine cannot be exposed on an unauthenticated
   mutation endpoint. `POST /config` is unauthenticated on the channelizer today
   and capture C2 has no token either, so survey control needs auth before it is
   reachable from the LAN.

## Non-goals

* No CNI migration, no UI implementation, no claim that the state machine exists.
* No change to the unicast retirement gate; that is a separate measured question.
