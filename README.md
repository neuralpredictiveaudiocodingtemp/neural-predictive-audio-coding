# Supplemental Material

Supplemental material for the paper *"Neural Predictive Audio Coding."*

We insert a small neural network as a deterministic, drop-in predictor in an otherwise conventional MDCT-based perceptual audio codec. The network estimates the next MDCT coefficient block from a short context of previously reconstructed blocks, and the encoder transmits the quantized residual. We compare MLP and CNN predictors against a non-predictive baseline and a per-line NLMS linear predictor.

## Contents

- `listening_test_samples/` — audio stimuli from the MUSHRA listening test (see below).

## Listening test samples

The `listening_test_samples/` directory contains the stimuli used in the MUSHRA listening test (ITU-R BS.1534). All conditions are encoded at ~110 kbps (2.494 bits/sample/channel, mono duplicated to stereo, 44.1 kHz, 16-bit WAV).

There is one subdirectory per test item, each containing:

| File | Condition |
|------|-----------|
| `original.wav` | Uncoded reference |
| `baseline_w512.wav` | Non-predictive baseline, 512-sample MDCT window |
| `linear_w512.wav` | NLMS linear predictor, 512-sample window |
| `mlp_w512.wav` | MLP predictor, 512-sample window |
| `cnn_w512.wav` | CNN predictor, 512-sample window |
| `baseline_w2048.wav` | Non-predictive baseline, 2048-sample window (longer-window reference) |

Test items: `glockenspiel`, `harpsichord`, `organ`, `flute`, `cello`, `soprano`, `male_speech` (drawn from the EBU SQAM set).
