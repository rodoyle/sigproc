---
date: 2026-12-01
status: proposed convention — not yet applied
related: docs/plans/monitor-state-and-offline-testing.md, docs/plans/vrt-lan-control.md
---

# Integer hertz, everywhere a frequency is named

## The rule

> A frequency **identity** - a centre, an offset, a band edge, a requested or
> applied tune - is an integer number of hertz. `f64` is for **continuous**
> quantities only: filter coefficients, cutoffs, gains, and the VRT wire field.

Concretely: `915_000_000`, never `915.0`, never `914999999.999999`, never "915 MHz".

## Why this keeps coming up

Capture's context packet reports `frequency_hz = 914999999.999999` for a receiver
configured at exactly `915_000_000`. The cause is arithmetic, not a wandering analog
oscillator: UHD represents frequencies as `double`, while the physical local
oscillator tunes in finite steps, so the achieved value lands on a step and then
gets carried through floating-point maths. The authoritative answer is the one UHD
returns from the tune itself - `set_rx_frequency()` yields a `tune_result_t`
carrying `actual_rf_freq` and `actual_dsp_freq`, the pair the UHD example tools
print as "Actual TX Freq". Those are the values a frequency identity should be
built from, and rounding them to whole hertz is exact rather than lossy.

* equality tests become "within 1 Hz", which quietly hides a real 1 Hz error;
* logs and CLI output read `914.999999999999 MHz`, which buries the signal;
* two services exchanging "the same" frequency can disagree in the last decimal and
  no one can tell whether that matters.

## Is there a problem making it happen? Mostly no, with three real caveats

1. **Three numbers, not one.** What we requested, what the LO actually reached
   (`actual_rf_freq`), and what UHD shifted digitally (`actual_dsp_freq`) are
   different facts, and the effective centre is `actual_rf_freq + actual_dsp_freq`.
   We currently discard the `tune_result_t` and report a fresh `get_rx_frequency`,
   which loses the DSP split entirely - see "Required fix in capture" below. Round
   each value for display, but keep them separate: a real step-quantisation error
   must stay distinguishable from a rounding artefact.
2. **The VRT wire field is fractional by design.** VITA 49.2 carries RF frequency as
   a fixed-point value (we encode with a 20-bit fraction), and external tools
   (SoapyVITA49, CubicSDR, SigDigger) will send fractional values. Decode must accept
   them; rounding happens **on ingest**, not by refusing the packet.
3. **DSP internals are legitimately continuous.** `cutoff_hz`, `stopband_hz` and NCO
   offsets in `common/src/dsp/` are `f64` and should stay that way - a decimation
   filter cutoff is not a frequency identity. A blanket "no floats" rule would be
   wrong and would fight the tooling.

Two secondary costs: renaming `--frequency-mhz` is a breaking change to our own
scripts and the runbook commands that document them, so scripts, docs and code must
move in one commit; and channelizer offsets are **signed**, so `offset_hz` must be
`i64`, not `u64`.

## Where the floats actually are (verified, not assumed)

| Site | Today | Should be |
| --- | --- | --- |
| `common/src/config.rs` `[rf] center_freq` | `u64` — already integer | keep |
| `capture/src/http_c2.rs:50-56` (request) | `rf_freq_hz`, `sample_rate_hz`, `bandwidth_hz`: `f64` | `u64` |
| `capture/src/http_c2.rs:87-90` (state) | same, `f64` | `u64` |
| `capture/src/http_c2.rs:56` `gain_db` | `f64` | keep (continuous) |
| `channelizer/src/lib.rs:135-136` | `input_rate_hz`, `output_rate_hz`: `f64` | `u64` |
| `channelizer/src/lib.rs:140` | `offset_hz`: `f64` | `i64` (signed) |
| `channelizer/src/lib.rs:69` `rate` | `f64` | `u64` |
| `common/src/vita49_control.rs` | context/command fields `f64`, q20 encode | keep wire `f64`; round on ingest |
| `common/src/dsp/**` | `cutoff_hz`, `stopband_hz`, NCO offsets `f64` | keep (continuous) |
| `test/vrt_lan_control.py:49-50` | `DEMO_FREQUENCY_MHZ = 145.310`, `--frequency-mhz` | `--frequency-hz 145_310_000` |
| `test/vrt_set_rate.py` | positional `rate` float | `--rate-hz` integer (if rate is an identity) |
| `test/vrt_listener.py` output | prints `frequency_hz` as float | print rounded integer, keep raw in verbose |

## Required fix in capture (a real bug, not a style point)

Capture discards the tune result and then re-reads a bare double:

* `capture/src/capture.rs:63` calls `set_rx_frequency(&TuneRequest::with_frequency(...), 0)?`
  and throws away the returned `TuneResult`.
* `capture/src/capture.rs:69` then uses `get_rx_frequency(0)?` as "the actual frequency".
* `capture/src/uhd_control.rs:23` repeats the discard for live retunes, and
  `capture/src/uhd_control.rs:9` again reports `get_rx_frequency(0)?` as the applied state.

The crate already gives us what we need: `uhd` 0.4's `set_rx_frequency` returns
`Result<TuneResult>`, and `TuneResult::actual_rf_freq()` / `actual_dsp_freq()` expose
exactly the pair the UHD example tools print. Discarding it means:

* **the DSP component is lost**, so if UHD implements part of a request digitally the
  reported centre is simply wrong for anyone mapping channel offsets to absolute
  frequencies - the mistake the earlier sweep work was most worried about;
* the reported value is a fresh double rather than the quantised result of this
  specific tune, so it cannot be compared against what was requested.

Fix shape: keep the `TuneResult` from every set, report `actual_rf_hz` and
`actual_dsp_hz` separately (integers after rounding), derive the effective centre as
their sum, and warn when `actual_rf_hz != requested_hz` after rounding - that is
hardware step quantisation, which is real information and must not be silently
absorbed.

## Rounding rule

Round **half away from zero** to the nearest hertz at every ingest boundary (VRT
decode, UHD readback, C2 request parse). Emit integers everywhere downstream. If
`|raw - rounded| >= 1 Hz`, log a warning that names both values - that is a real
disagreement, not formatting.

## Acceptance

* A decode test feeding `914999999.999999` yields `915_000_000` and does not warn.
* A decode test feeding `914_999_960.0` yields `914_999_960` *and* warns (40 Hz is a
  real offset, not noise).
* `grep -rn "_mhz\|MHz" --include=*.rs --include=*.py` finds no frequency CLI flags
  or log formatting outside doc prose.
* C2 JSON round-trips an integer without a decimal point: `{"rf_freq_hz":915000000}`.
* VRT control still accepts a fractional execute from an external client and applies
  the rounded integer.

## Open questions

* Is `sample_rate_hz` an identity or a continuous quantity? UHD can produce
  fractional rates (e.g. 2.4 MS/s is fine, but 2_400_000.000001 happens), so the
  same round-on-ingest treatment seems right - but a rate is arguably not a
  *frequency*, and forcing `u64` there may fight the hardware.
* Does the waterfall UI (waterfall repo) display MHz deliberately for operators? The
  wire stays integer hertz either way; display formatting is their call.
* Does the external SoapyVITA49 plugin require MHz or fractional Hz from its own
  config? Verify before changing any interface it consumes.
