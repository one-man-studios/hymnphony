<div align="center">

# Hymnphony

**An offline Android music player with 40 live visualizers, sound presets, an in-app equalizer and on-device Wrapped recaps.**

Forked from [Symphony](https://github.com/zyrouge/symphony) by [zyrouge](https://github.com/zyrouge) · maintained by [one-man-studios](https://github.com/one-man-studios)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84.svg?logo=android&logoColor=white)](#)
[![Releases](https://img.shields.io/badge/Download-Releases-orange.svg?logo=github)](https://github.com/one-man-studios/hymnphony/releases)

</div>

> **Note from the maintainer** — this fork contains several upgrades and tweaks that may or may not work for you, but give it a try and let me know. Bug reports and suggestions go to the [issue tracker](https://github.com/one-man-studios/hymnphony/issues).

---

## 🎬 Showcase

**Visualizer Studio — 40 reactive modes**

[![Visualizer Showcase](https://img.youtube.com/vi/M_wezxKRbMU/maxresdefault.jpg)](https://youtube.com/shorts/M_wezxKRbMU)

**Equalizer, FX Presets & Super Sync**

[![Equalizer & Presets Showcase](https://img.youtube.com/vi/lgslxL4tL5E/maxresdefault.jpg)](https://youtube.com/shorts/lgslxL4tL5E)

**Redesigned Settings**

[![Settings Showcase](https://img.youtube.com/vi/Vy5-BCikuRw/maxresdefault.jpg)](https://youtube.com/shorts/Vy5-BCikuRw)

---

## ✨ What's New (vs. upstream Symphony)

- **Audio Visualizers** — a visualizer studio with **40 reactive modes**, driven by a low-latency, perceptually calibrated analysis engine. Includes a Color & Gradient Studio for designing your own palettes.
- **Sound Presets** — saveable FX presets (Brightness/VCF, Reverb/REV, Bass/LP, Stereo/STM) with curated categories (Original, Vaporwave, Retrowave, Ultramodern).
- **Super Sync** — applying a preset synchronizes the four FX knobs, the in-app equalizer curve, the playback speed and the pitch in one go.
- **In-App Equalizer** — a full equalizer curve built into the player (no external/system equalizer app needed), alongside playback **Speed** and **Pitch** controls.
- **Hymnphony Wrapped** — Spotify-Wrapped-style monthly *and* yearly recaps, 100% on-device.
- **Pocket Mode** — fully remappable eyes-free control (volume rocker + headset button) with distinct haptic feedback per gesture.
- **Import / Export Backup** — your entire setup (settings, playlists, Wrapped history, lyrics fonts) in a single JSON file that configures the app automatically on import. Media folders are never touched.
- **Lyrics fonts** — use the system default or import your own `.ttf` / `.otf` for synced lyrics.

## 📲 Downloads

Get the latest signed APK from the [Releases](https://github.com/one-man-studios/hymnphony/releases) page
(universal, arm64-v8a and armeabi-v7a builds are provided).

Because Hymnphony uses its own application ID (`com.onemanstudios.hymnphony`), it installs **side-by-side**
with the official Symphony app — your existing Symphony setup is not touched, and Hymnphony starts fresh
with its own settings and database.

## 📖 Detailed Feature Documentation

### 1. Visualizer latency fix

The FX playback engine's `AudioTrack` buffer was cut from 0.5 s to 0.12 s, and the visualizer's
playout-delay compensation now also counts PCM that was decoded but not yet accepted by the track.
The visualizer therefore reacts in lockstep with what is audible — instead of trailing it by half a second.

### 2. Visualizer studio (40 reactive modes)

Settings → Player → FX Visualizer. 40 hand-built modes — all react live to bass, mids, treble and beats.

**Only the selected mode is ever rendered** — exactly one renderer runs per frame — and rendering fully
pauses after a short fade-out when nothing is playing, so idle battery cost is zero. The Color & Gradient
Studio lets you design the palette (custom gradient with 2–5 stops or a solid tone, four mapping modes,
background color, curated presets and a harmonious randomizer). The enable/disable toggle sits below the
player's 3-dot menu.

### 3. Hymnphony Wrapped

Spotify-Wrapped-style monthly and yearly listening statistics, 100% on-device (Room table `wrapped_events`
in the `fx_extras` database).

- **Stats** — total listening time, top artists / songs / albums / genres, best streak + active days,
  peak listening hours (24 h histogram), weekly rhythm (weekday histogram + top day), skip rate,
  completions, plays, average and longest session, unique songs / artists / genres, first-to-last listen
  dates, biggest day, plays per active day.
- **Toggles** — monthly and yearly (both default **off**). Both can be turned off to disable the entire
  Wrapped mechanism — recording stops and no popups appear, but nothing is erased: the existing history
  stays on the device and comes back when a period is re-enabled.
- **When it occurs** — a recap popup appears **only when a period just ended**: the monthly recap pops up
  during the first 7 days of a new month, and the yearly recap pops up during January after the year has
  ended. Each popup appears exactly once per period (until dismissed); it never repeats on every app
  launch. If both are due at once, the monthly one shows first and the yearly follows.
- **How it occurs** — every playback stretch is mirrored locally (song, start, heard duration,
  skipped/completed); summaries are computed from that log when a period is opened.
- **Unique designs** — every viewer opening rolls a fresh procedural design — palette, background motif,
  decorative shapes, card shapes, typography and even the page order are randomized, so no two Wrapped
  views ever look the same. A re-roll button generates another one instantly. Layout is inset-aware
  (status bar / navigation bar) and scales itself for any screen size.
- **Preview** — Settings → Hymnphony Wrapped → "Preview Wrapped" opens the freshest recorded data at any
  time (monthly preview uses the current month so far; with monthly off and yearly on, it shows the
  previous year).

### 4. Pocket Mode

Eyes-free control with ultimate customization for wired and wireless devices (Settings → Pocket Mode).

- **Volume rocker** (app in foreground) — single / double / triple press and long press, both directions;
  e.g. double-press Volume Up = next, long-press = scrub 15 s, single press still changes the music
  volume (in-app, no system slider popping up).
- **Headset button** (works everywhere via the media session) — single / double / triple click and long
  press. On one-button headsets, raise the multi-tap window (250–1200 ms) to match the achievable click
  rate.
- **Every gesture** maps to any of: nothing, play/pause, next, previous, seek forward/backward, volume
  up/down, cycle visualizer mode, cycle loop mode, toggle shuffle.
- **Distinct haptic feedback** per gesture (tick, double/triple tick, buzz, ramp, heartbeat — previewable
  in the editor). Haptics can be disabled globally.

### 5. Sound presets, in-app equalizer, speed & pitch

Settings → Player, plus the preset scroller and equalizer in Now Playing. The four FX knobs (Brightness,
Reverb, Bass, Stereo) can be dialed in live, the in-app equalizer curve shapes the sound directly, and
playback speed and pitch are adjustable per track. With **Super Sync** enabled, selecting an FX preset
synchronizes all of them at once; Originals keep a neutral EQ at 1.00x speed and 1.00x pitch, while
Vaporwave, Retrowave and Ultramodern each apply their own signature. Custom presets can be saved,
searched and applied at any time.

### 6. Lyrics fonts

Settings → Player → Lyrics font. The synced lyrics (Now Playing and the lyrics page) can use the system
default, sans-serif, serif, monospace, cursive, or your own imported `.ttf` / `.otf` file, which is
copied into the app's private storage so it survives restarts.

### 7. Backup & Restore

Settings → Backup & Restore. Export the entire setup — all app settings and configurations, playlists,
Wrapped listening history and imported lyrics fonts — into a single JSON file, and import it on any
device to configure the app automatically. **Media folders are never included or touched**; song,
artwork and lyrics caches are rebuilt from your library. Imports deduplicate Wrapped events and merge
playlists by id.

## 🙏 About / Attribution

Hymnphony is a fork of [Symphony](https://github.com/zyrouge/symphony) by
[zyrouge](https://github.com/zyrouge), an offline music player for Android. Huge thanks to the original
author and contributors — this fork would not exist without their work.

Everything runs on-device; no feature phones home.

Symphony is licensed under the [AGPL-3.0](LICENSE). In accordance with that license:

- the complete corresponding source code for every released APK is available in this repository and in
  the source tag attached to each release;
- the original `LICENSE` file is kept intact and unmodified;
- upstream attribution (this section and the in-app About screen) is preserved.

## 📄 License

[AGPL-3.0](LICENSE) — same as upstream [Symphony](https://github.com/zyrouge/symphony). Hymnphony is an
independent fork maintained by [one-man-studios](https://github.com/one-man-studios); it is not
affiliated with or endorsed by the upstream author.

---

<p align="center">Hope y'all like the upgrades I did. Merry Christmas and Happy New Year guys 🎉🎄</p>
