# FrameNormalize v0.1.0

Measure a selected local audio stream using FFmpeg EBU R128 loudnorm, normalize to explicit loudness and true-peak targets, and deliver a newly verified 24-bit PCM WAV. No source changes, no automatic overwrite and no automatic dynamics processing.

## Quick start
Python 3.10+ and FFmpeg/ffprobe with loudnorm (tested FFmpeg 7.1.6) on PATH. From extracted source:
```sh
python -m framenormalize input.wav --stream 0 --target-lufs -16 --true-peak -1 --output normalized.wav --report normalized.json
python -m framenormalize footage.mov --stream 1 --target-lufs -18 --true-peak -1.5 --output selected_track.wav --report selected_track.json
```
`--stream` is explicitly required and relative to audio streams (0 = first audio stream, 1 = second), not global stream ID. This produces a standalone WAV only; source video or source media containers are not updated. The source sample rate, channel count and decoded sample count per channel must match the output exactly. Supported mono/stereo only, sample rate 8–192 kHz, minimum decoded length 400 ms. Silence, unreliable/undefined measurements, unsupported tracks and invalid targets are refused. Large WAVs can use RF64 automatically.

## Normalization and verification
- First-pass EBU R128 measurement supplies measured integrated LUFS, true peak and LRA.
- Default second pass applies a **single measured uniform gain** `target LUFS - measured LUFS`, with a small predicted peak safety margin. This avoids unnecessary dynamics alteration. If the gain cannot meet the requested true peak, the program rejects it; choose a lower target.
- Explicit `--allow-dynamic` enables two-pass FFmpeg loudnorm dynamic processing only when uniform gain cannot meet peak target. Measured input stats and target offset are supplied to the second pass. It may alter dynamics and internally resample; final source sample count, rate and channel verification remain strict. Some target combinations cannot be achieved; later remeasurement failure withholds delivery instead of claiming success. No automatic retry/relaxation.
- Target LUFS -40 to -5, maximum true peak -8.8 to -0.1 dBTP. Default loudness tolerance ±0.3 LU (configurable `--tolerance-lu` 0.1–0.5 LU); true peak has **no positive tolerance** in reported measurement. Positive gain cap default 24 dB (explicit `--max-gain-db` permits 0–60 dB). Limits reduce unsafe boosting of quiet/noisy sources.
- The staged output is independently remeasured using the same EBU R128 filter. Both actual integrated LUFS and measured maximum true peak must meet the stated targets. JSON records measured input/output, actual normalization mode, source/output SHA-256, exact decoded sample count, sample rate, channel count, duration and assumptions.
- Audio is decoded and quantized to 24-bit PCM for output. Uniform gain preserves dynamics apart from quantization. Dynamic mode is explicitly allowed and can change the signal's relative dynamics. Audio clipping/peak calculations are decoded true-peak estimates, not hardware or analog guarantees. Mono is measured as mono (dual-mono compensation disabled). No perceptual audio-quality pass, noise reduction, mastering judgment or guarantee of codec recompression behavior. Source container metadata, chapters, bit depth, original compressed packets, absolute source timestamps, gaps or video are not promised preserved in standalone WAV; duration is the exact decoded samples/rate.
- Before/after source SHA-256 and stat checks confirm unchanged source bytes in normal operation. Keep source stable throughout. Source files are read, not changed. Output and report paths must be new and their parents must exist. Staged output is withheld until all checks pass. A failed final copy may leave a partial newly created output; preexisting paths are never overwritten. Staging and final output require enough free storage. Full source hash and loudness decoding can take time.

Exit 0 = verified measured targets and source/output decoded sample structure; exit 2 = invalid/unsupported source, target or processing failure. The source file is not altered; the selected user-supplied audio is processed into a new derivative.

## Tests
```sh
python -m unittest discover -s tests -v
```
Synthetic sine tones, stereo differing channels, silence, deterministic pink noise, and generated color+test-tone media. Tests verify real linear and explicitly allowed dynamic normalization, actual LUFS/true peak, exact sample counts/rates/channels, source hash, strict failures and no overwrite. No copyrighted or third-party music fixtures. Windows/Linux CI configuration included; hosted and physical hardware tests not claimed. No license or public distribution selected.
