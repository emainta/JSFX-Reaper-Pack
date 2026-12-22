# High Frequency Thickener (HFT)

**High Frequency Thickener**, aka HFT, is a high frequency limiter and saturator designed to add analog warmth and air to mixes and instruments.

![High Frequency Thickener](../images/hft.png)

## Controls & Commands Reference
- **Threshold (dB)**: Sets the limiting threshold for high frequencies.
- **HF Level (Post) (dB)**: Independent post-limiter high frequency gain trim (`-24` to `+12 dB`).
- **Release (ms)**: Auto-adjusting release time for high frequency limiting.
- **Crossover (Hz)**: Frequency split point above which limiting and saturation are applied.
- **Listen**: Solos the high-frequency band being processed for monitoring.
- **Oversampling**: Internal oversampling factor to prevent aliasing.
- **CLIP / GR Meter**: Real-time gain reduction metering and clip indication.

## Changelog

### Version 1.3.0 (2026-12-21)
* Replaced `Ceiling` with independent `HF Level (Post)` trim (`-24.0` to `+12.0 dB`)
* Minimal flat dark skin (`540×210`) with copper accent
* Inverted Gain Reduction meter (`-24` to `0 dB` right-to-left)
* Horizontal faders with interactive drag, shift fine-tune, wheel, and double-click reset

## Disclaimer!
This JSFX plugin is designed for use in REAPER. Place the `High Frequency Thickener` file into REAPER's `Effects` directory and rescan plugins.
