# High Frequency Thickener

**High Frequency Thickener**, aka HFT, is an *high frequency limiter* which give an analog touch to the mix.

This is a modified version of the Event Horizon Clipper/Limiter by Scott Stillwell.
It works only on high frequencies and gives to the track an analog feel.

## Changelog

### Version 1.3.0 (2026-12-21)
* Replaced `Ceiling` with independent `HF Level (Post)` trim (`-24.0` to `+12.0 dB`, default `0.0 dB`) — limiter/clipper now normalizes directly against `Threshold`
* Hidden stock REAPER sliders (kept automatable via leading `-`)
* Switched to a minimal flat dark skin (`540×210`, single copper accent `#D97A4A`, clip red `#D94141`)
* Inverted Gain Reduction meter to drain right-to-left (`-24` → `0 dB`) in both full and compact modes
* Enlarged typography and horizontal faders with crisp thumb handle (horizontal drag on track, vertical drag on label/value, `Shift` fine-tune, wheel, double-click reset)

### Version 1.2.0 (2026-12-21)
* Fixed double low-pass filter state update per sample in crossover split
* Fixed `ceilingdb` typo so the `Ceiling` slider is properly applied to overshoot detection
* Fixed inverted gain reduction sign (`exp(-overdb * db2log)`)
* Protected auto-release and `log()` against zero/denormal values
* Clamped crossover frequency to `[20 Hz, 0.49 * srate]` (using built-in `$pi`)
* Redesigned HiDPI pure-JSFX GUI (`520×210`) with dB gain reduction meter, peak-hold, LF/HF/OUT energy meters (with threshold marker), `CLIP` LED, and clickable `LISTEN / HF SOLO` toggle
* Added interactive parameter cards (vertical drag, `Shift` fine-tune, mouse wheel, double-click reset)
* Added compact strip layout for small window heights (`gfx_h < 105`)
* Removed duplicate `Addensante Analogico (GUI)` file

### Version 1.1.0
* Added GUI
* Added Monitor Listening Option

### Version 1.0.0
* First release

## Disclaimer!
This is a JSFX and it is meant to be used in REAPER. JSFX are simple text files, which become full featured plug-ins when loaded into REAPER.

### How to install JS Plugins

[Quick tutorial by 'The Reaper Blog'](https://www.youtube.com/watch?v=9EegrN-gF5o)

After downloading a JS plugin, add the files into the Effects folder of REAPER’s resource folder, then scan for new plugins.
You can quickly find the resource folder from REAPER in the options menu, “Show REAPER’s resource path in explorer/finder…”
