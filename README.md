<h1 align="center">Reason Studios Reason - Modular DAW and Rack for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a65c2?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><i>Reason Studios Reason - modular DAW, virtual rack, MIDI sequencing, audio mixing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Reason Studios Reason on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Setup on Windows 10/11</h2>
​
<p align="center">
  <a href="https://limaramon.github.io/reason-studios-reason/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added native VST3 hosting for instrument and effect plugins inside the rack, with per-device patch saving in Combinator.
* Improved the mixer's channel strip rendering so sessions with 60 or more tracks open roughly 30% faster on cold start.
* Fixed a crash when loading a song that referenced a missing ReFill while the browser was sorting by date modified.
* Removed the legacy 32-bit ReWire bridge from the Options menu, since no supported host used it.
* Updated the bundled Factory Sound Bank installer to write its library index under the shared user data folder instead of per-project paths.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-10 | VST3 hosting, faster large-session load, ReWire bridge removed |
| 2026.1 | 2026-01-14 | Combinator patch saving, browser sort fix, mixer meter scaling |
| 15.4.1 | 2025-11-20 | Crash fix on MIDI import, improved audio clip stretching |
| 15.4 | 2025-10-28 | New master bus compressor curve, ReFill search speedup |
| 15.3.2 | 2025-09-09 | Fixed plugin scan hang, corrected automation lane redraw |

## Core features

* Build virtual racks by stacking instruments, effects and players, then routing them through the rear-panel patch cables or the mixer.
* Sequence MIDI in the timeline with pattern lanes, note lanes and automation clips, or play into the rack live from a keyboard controller.
* Mix with per-channel EQ, dynamics and sends in the SSL-modeled mixer, including parallel channels and grouped buses.
* Host VST3 plugins alongside native devices, with their parameters exposed to Combinator, automation and Remote mappings.
* Browse and audition patches from the browser, including ReFills, sound packs and user-saved Combinator patches.
* Run the rack as a plugin inside another DAW to bring Reason devices into an existing session.
* Record and edit audio on the timeline, with comping, time stretching and per-clip fades.
* Export mixes as WAV, AIFF or MP3, and bounce individual channels or stems in a single pass.

## Migration from previous versions

Songs saved in earlier 15.x releases open in 2026.x with their mixer, device and automation data intact. The main visible change is that the ReWire bridge has been removed, so any setup that relied on streaming audio to an external host needs to use the rack plugin instead. The Factory Sound Bank now indexes its library in the shared user data folder, which means a first launch after upgrading will rebuild that index once. User-saved Combinator patches are still stored per user and are not touched by the update.

Before upgrading, copy the `Reason` folder under `Documents` to a separate drive so your songs and patches have a known backup. Run the 2026.2 installer from the downloads page and let it place the new core library alongside the old one. On first launch, confirm the sound bank location in the Browser settings and re-point any custom ReFill folders you added manually. Older versions can stay installed side by side if you need to open a session before finishing the migration.

## FAQ

### Does a song saved in 2026.2 still open in Reason 15?
No. Files written by 2026.x use the updated rack format and will not open in 15.x. Keep a copy of any session you still need to share with someone on an older version, or export stems before saving.

### Where do Combinator patches live after the upgrade?
User-saved Combinators remain in the per-user Reason folder under Documents. The only change is that the Factory Sound Bank index moved, so rebuilt factory patches appear in the browser under the updated location.

### Can the rack plugin replace ReWire for streaming into another DAW?
Yes. The rack is available as a VST3 instrument plugin, so you can insert it on a track in your host and route audio through it, including multiple output channels where the host supports them.
​
### Does a controller map made with Remote still work in 2026.2?
Existing Remote maps load without changes. Maps that referenced the removed ReWire bridge need to point at the rack plugin instance instead, which can be done in the Remote editor.

## Notes
​
Reason and Reason Studios are trademarks of Reason Studios AB. Windows is a trademark of Microsoft Corporation. This page documents the Windows release of Reason Studios Reason and the changes shipped in each version listed.

<!-- m:e9fa8f1605 -->

