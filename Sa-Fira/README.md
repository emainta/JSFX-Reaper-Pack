# Sa-Fira

**Sa-Fira** is an advanced waveshaper and harmonic saturation plugin based on the classic *Bad Buss Mojo* by Scott Stillwell, featuring true odd/even harmonic separation, HFT-style flat dark GUI, interactive visualizations, and an English hover helper.

![Sa-Fira](../images/sa-fira.png)

## Features
- **True Odd / Even Separation**: Odd controls generate strictly odd harmonics (`f(-x) = -f(x)`), while Even controls generate strictly even harmonics with automatic DC blocking.
- **Percentage Amounts**: Control Odd and Even amounts in percent (`0%` to `100%`), fully operational at any knee setting.
- **Visualizations**: Three real-time visual displays: Shaper Transfer Curve, Added Harmonics FFT Spectrum (4096-point), and Energy Share balance.
- **Oversampling**: High-quality internal anti-aliased oversampling up to 16x.
- **Hover Helper**: Built-in English explanations for every control and display when enabled.

## Controls & Commands Reference

### ODD Block (Left)
- **ODDINESS (dB)**: Onset depth for odd-harmonic saturation (`0` to `60 dB`). Higher values engage saturation earlier and produce richer odd harmonics.
- **ODD AMT (%)**: Strength of the symmetric odd saturation (`0%` to `100%`).
- **ODD KNEE (dB)**: Softness of the odd saturation threshold (`0` = firm, `6` = very soft).

### EVEN Block (Right)
- **EVENNESS (dB)**: Onset depth for even-harmonic generation (`0` to `60 dB`). Higher values introduce harmonic warmth and asymmetry earlier.
- **EVEN AMT (%)**: Strength of pure even-harmonic generation (`0%` to `100%`).
- **EVEN KNEE (dB)**: Softness of the even harmonic onset (`0` = firm, `6` = very soft).

### GENERAL Block (Bottom)
- **MOD A (%)**: Blend control for the asymmetric/symmetric soft-clipper stage (*Bad Buss Mojo* style smooth saturation).
- **MOD B (%)**: Blend control for the sine waveshaper stage (adds soft foldback and upper harmonics).
- **OVERSAMPLE (x)**: Internal oversampling factor (`1x` to `16x`) to minimize digital aliasing.
- **LIMIT**: Toggles brickwall limiting to `0 dBFS` to prevent digital overloads.
- **OUTPUT (dB)**: Post-shaper output level trim (`-24` to `+12 dB`).
- **HELP**: Toggles interactive English hover tooltips for all controls and meters.

### Visualizations & Metering
- **Shaper Curve**: Real-time graphical transfer function (Grey = dry reference, Copper = odd-only symmetric curve, Violet = final transfer curve showing asymmetry).
- **Added Harmonics (FFT)**: 4096-point frequency spectrum analyzer (`20 Hz` - `20 kHz`) showing individual dry, odd, and harmonic frequency distributions.
- **Energy Balance**: RMS share percentage of dry, odd, and even signal components, plus overall harmonic dB relative to dry.
- **CLIP LED & Output Meter**: Peak output level metering with visual clipping indicator.

---
## Disclaimer & Installation
This JSFX plugin is designed for use in REAPER. Place the `Sa-Fira` folder into REAPER's `Effects` directory and rescan plugins.
