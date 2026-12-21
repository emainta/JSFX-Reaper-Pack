# JSFX-Reaper-Pack
My Pack of JSFX for Reaper.


## List of JSFX
- *High Frequency Thickener* : aka HFT, high frequency limiter which give an analog touch to the mix;
- *Simple Volume Slider* : a simple volume slider can always be useful;

## Changelog

### 2026-12-21 (`dev`)
- **High Frequency Thickener v1.3.0**: replaced `Ceiling` with independent `HF Level (Post)` trim (`-24..+12 dB`), hid stock sliders, inverted GR meter right-to-left, and switched to minimal flat dark skin (`540×210`) with larger fonts and horizontal faders.
- **High Frequency Thickener v1.2.0**: fixed crossover/GR/auto-release DSP bugs, redesigned HiDPI pure-JSFX GUI with GR + LF/HF/OUT meters, `CLIP` LED, clickable `LISTEN` toggle, interactive parameter cards, and compact strip mode.
- **Cleanup**: removed duplicate `High Frequency Thickener/Addensante Analogico (GUI)`.
- **Repository**: imported `JSFX-dev` files into the `dev` branch.

## Generic To do list
- [ ] Add image for every plugin
- [ ] Add zip Downloader

## MTS
- [ ] Interface / delay


## Disclaimer!
This is a JSFX and it is meant to be used in REAPER. JSFX are simple text files, which become full featured plug-ins when loaded into REAPER.

### How to install JS Plugins

[Quick tutorial by 'The Reaper Blog'](https://www.youtube.com/watch?v=9EegrN-gF5o)

After downloading a JS plugin, add the files into the Effects folder of REAPER’s resource folder, then scan for new plugins.
You can quickly find the resource folder from REAPER in the options menu, “Show REAPER’s resource path in explorer/finder…”

## Some final considerations
I'm a student and an audio nerd. I do this just for fun and practice. I use Reaper almost daily so I found easier to develop my ideas in JesuSonic. I planning to develop some VSTs in C++ too in the future. For now, I find more time-efficient coding in JS. 

Being a free-time-project, don't expect daily updates. If you find any bugs, or if you have any suggestions for improvements, feel free to report them in the [issue tracker](https://github.com/emainta/JSFX-Reaper-Pack/issues), I'll have a look there every now and then.

Peace & Love 🥰
