# JSFX-Reaper-Pack
My collection of custom JSFX plugins for REAPER with modern HFT-style graphical interfaces, harmonic visualizations, and hover helpers.

## List of JSFX

### 1. Sa-Fira
Advanced waveshaper based on *Bad Buss Mojo* with true odd/even harmonic separation, percentage amounts, interactive transfer curve & FFT spectrum visualizations, and English hover helper.
![Sa-Fira](images/sa-fira.png)

### 2. High Frequency Thickener (HFT)
High frequency limiter and thickener with independent post-HF level trim, gain reduction metering, and minimal flat dark GUI.
![HFT](images/hft.png)

### 3. Multiband Transient Shaper (MTS)
Transient shaper with graphical multiband display and controls.
![MTS](images/mts.png)

### 4. Simple Volume Slider
Simple volume utility slider.
![Simple Volume Slider](images/simple_volume_slider.png)

## Changelog

### 2026-12-22
- **Sa-Fira v1.8.0**: True odd/even harmonic separation (odd controls generate odd-only harmonics, even controls generate even-only harmonics with DC blocking), percentage amounts working at any knee setting, intuitive threshold ranges, and asymmetric curve display.
- **Repository Cleanup & Documentation**: Added plugin READMEs with control references and screenshots across all documentation.

### 2026-12-21 (`dev`)
- **High Frequency Thickener v1.3.0**: Replaced ceiling with independent `HF Level (Post)` trim (`-24..+12 dB`), hidden stock sliders, inverted GR meter right-to-left, and minimal flat dark skin (`540×210`) with larger fonts and horizontal faders.

## Disclaimer!
This is a collection of JSFX plugins meant to be used in REAPER. JSFX are simple text files, which become fully featured audio plugins when loaded into REAPER.

### How to install JS Plugins
[Quick tutorial by 'The Reaper Blog'](https://www.youtube.com/watch?v=9EegrN-gF5o)

After downloading a JS plugin, place the files into the `Effects` folder of REAPER’s resource directory, then scan for new plugins.
You can quickly find the resource folder from REAPER in the options menu under *"Show REAPER’s resource path in explorer/finder..."*.

## Considerations
I'm a student and an audio nerd. I develop these plugins for fun and daily use in REAPER. If you find any bugs or have suggestions, feel free to open an issue on GitHub!

Peace & Love 🥰
