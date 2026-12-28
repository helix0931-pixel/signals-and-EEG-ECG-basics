# S1 — Signals and EEG/ECG Basics

## Objective

Build the foundational signal-processing instinct needed for every later biosignal
module in the project (H2 real-time filter, B1 arrhythmia classifier, C4 EMG arm,
etc.): a biosignal is not just a line over time — it's a mixture of frequencies,
and most of what you do to it (cleaning, filtering, feature extraction) depends on
being able to move between the time view and the frequency view.

## Dataset

- **Source:** PhysioNet MIT-BIH Arrhythmia Database
- **Tooling:** `wfdb` (Python), fetched directly via `physionet://mitdb/latest/<record>`
- **Records used:**
  - `100` — clean reference recording
  - `108` — noisier recording, used to study baseline wander

## What was built

1. **Data loading pipeline** — fetch a real ECG record (two channels: `MLII`, `V5`),
   confirm sampling rate (`fs = 360 Hz`) and physical units (mV).
2. **Time-domain visualization** — plot voltage vs. time, correctly scaled using
   `sample_index / fs`. Verified R-peaks, beat regularity, and noise texture by eye.
3. **Frequency-domain visualization** — FFT via `numpy.fft`, with DC-offset removal
   (mean-centering) before transforming, to avoid the 0 Hz component dominating the
   plot scale.
4. **Noise diagnosis, two cases compared:**
   - Record 100: clean, no isolated powerline spike.
   - Record 108: visible **baseline wander** (slow drift between beats) — a
     low-frequency artifact that overlaps the signal's own frequency range rather
     than appearing as a separate, easily isolated spike.
5. **Applied filtering** — designed and applied a 4th-order Butterworth high-pass
   filter (cutoff ≈ 0.5 Hz) using `scipy.signal.butter` + `filtfilt`, removing
   baseline wander from record 108 while preserving R-peak timing (confirmed via
   before/after overlay — `filtfilt`'s forward-backward pass avoids phase shift).

## Theory covered

| Topic | Core takeaway |
|---|---|
| Frequency decomposition | Any signal = sum of sine waves at different frequencies; this is *why* filtering is possible at all. |
| Filter types | Low-pass / high-pass / band-pass / notch — same mechanism, different kernel. |
| Nyquist–Shannon theorem | Sampling rate must be ≥ 2× the highest frequency present, or that content aliases into a false, indistinguishable lower frequency — fixable only *before* sampling (anti-aliasing), never after. |
| Convolution | "Slide, multiply, add" — the mechanical operation underlying every filter; a `[1]` kernel is the no-op baseline. |
| FIR vs IIR | FIR: fixed window, always stable, can be phase-linear, costs more compute. IIR: feedback-based, cheaper, risks instability, distorts phase unless compensated (e.g. `filtfilt`). Choice depends on the downstream task, not just raw compute cost — e.g. R-peak timing work favors phase-linearity over minimum compute. |

## Key practical lessons (debugging log)

- `wfdb`'s `rdrecord`/`pn_dir` API is deprecated → use `read_record` with a
  `physionet://<db>/latest/<record>` path and an explicit `layout` argument.
- Installing a package mid-session doesn't retroactively register new URL protocols
  (`fsspec`) — a full runtime restart is required, not just re-importing.
- `plt.plot(x, y)` argument order mistakes (signal vs. time swapped) silently
  produce a valid-but-wrong plot rather than an error — always sanity-check axis
  labels/ranges against expected physical units.
- FFT cutoff frequencies must be **normalized by Nyquist** (`cutoff_hz / (fs/2)`)
  before passing to `scipy.signal.butter` — passing raw Hz silently designs the
  wrong filter with no error thrown.
