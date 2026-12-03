<h1 align="center">Valhalla Ubermod - Multi-Mode Modulation Plugin for Windows 10/11</h1>

<p align="center"><i>Valhalla Ubermod is a modulation effects plugin built around dual delay lines, modulated filters, chorus and pitch-shift modes. It suits sound designers, producers and mix engineers who want movement and character in their tracks rather than a single fixed chorus or flanger. The tempo-synced LFOs make it easy to lock modulation to the beat in a session.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-06b6d4?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Valhalla Ubermod on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://arunfeng.github.io/valhalla-ubermod/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Valhalla Ubermod

Valhalla Ubermod is a modulation effects plugin from Valhalla DSP, a company known for its reverb and delay processors. Where most modulation plugins give you one chorus or one flanger, Ubermod combines several modes in one interface: dual delay lines, modulated filters, chorus and pitch shifting, all driven by tempo-synced LFOs. The plugin runs as a VST, VST3 and AAX effect on Windows 10 and 11, so it slots into most DAWs and editors without extra bridging. It is a sound design and mixing tool rather than a preset pack, and the controls reward hands-on exploration.

The plugin was built for people who treat modulation as part of the instrument. On Windows it shows up inside your DAW's plugin list next to your reverbs, delays and other inserts, and it processes audio in real time as part of your session. You can automate any knob, save presets in your host's format, and combine Ubermod with EQ, compression and saturation in a normal insert chain. It handles mono and stereo tracks and fits into a mixing workflow as easily as it does into a sound design one.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | No GPU requirement | No GPU requirement |
| Storage | 100 MB free for plugin files | 250 MB free for presets and installers |
| Host | VST, VST3 or AAX compatible DAW | 64-bit DAW with VST3 support |

## What It Does

* Adds modulated delay, chorus, flanger and pitch-shift character to mono and stereo tracks inside your DAW.
* Runs two independent delay lines whose times and feedback you can set separately for wide stereo movement.
* Modulates filter cutoff and resonance so the tone shifts in time with the music.
* Syncs its LFOs to your project tempo so modulation repeats on the beat rather than drifting.
* Shifts pitch by semitone and cent amounts to thicken vocals or detune synths.
* Automates any control through your host so settings change over the course of a song.
* Saves and recalls presets in the plugin interface and in your host's preset system.

## Why It's Useful

A plain plugin chorus has three knobs and sounds like every other chorus. Ubermod gives you a small modulation studio instead: you can build a wide double-tracked sound from two delay lines, then sweep a filter over it, then sync the sweep to your tempo. That range makes it useful when a part feels static and you want movement without re-recording anything.

The tempo sync matters more than it sounds. When an LFO drifts against the grid, the modulation fights the song. Ubermod locks the movement to your project tempo, so a gentle vibrato on a vocal or a rhythmic sweep on a pad lands on the beat. That is the difference between an effect that fits the track and one that has to be dialed back in the mix.

It also works as a problem solver. A synth pad that sounds thin in mono gets width from the dual delay lines. A guitar that lacks space gets a modulated filter that moves it around the stereo field. A vocal that feels too clean gets a few cents of pitch shift for a subtle doubled quality. Because everything is automatable, you can introduce the movement only where the arrangement needs it instead of leaving it on the whole track.

## Getting Started

1. Run the Valhalla Ubermod installer and choose the VST3 location that matches your DAW's plugin folder.
2. Open your DAW, rescan plugins if needed, and add Ubermod to an insert slot on a test track.
3. Open the plugin and pick a mode from the mode selector, starting with a simple chorus or dual delay setting.
4. Set the LFO rate to a musical division such as 1/4 or 1/8 and enable tempo sync so it follows your project.
5. Play audio through the track and raise the mix control until the effect sits where you want it.
6. Save the result as a preset in your host so you can recall it on other sessions.

## Common Tasks

**Widen a mono synth part.** Add Ubermod to the synth track, pick a dual delay mode, offset the left and right delay times slightly, and keep the mix around 30 percent. The part spreads across the stereo field without losing its center.

**Sync a filter sweep to the beat.** Select a modulated filter mode, set the LFO to a 1/4 or 1/8 note division, and turn on tempo sync. Raise the modulation depth until the sweep is audible in context, then automate the depth down for verses and up for choruses.

**Add a subtle detune to a vocal.** Choose a pitch-shift mode, set the shift to a few cents, and blend it under the dry signal with the mix control. It thickens the vocal without sounding like a hard effect.

**Build a moving pad texture.** Combine a long dual delay with slow filter modulation, then automate the delay feedback across the arrangement. This creates a tail that evolves through the track rather than repeating the same way each bar.

## FAQ

### Does Valhalla Ubermod work as a VST3 plugin in current DAWs?
Yes, the Windows build installs VST, VST3 and AAX versions, so it loads in hosts that support those formats, including most modern DAWs.

### Can I sync Ubermod's modulation to my project tempo?
Yes, the LFOs have a tempo sync option that locks the modulation rate to musical divisions of your host's tempo.

### What is the difference between the dual delay and chorus modes?
The dual delay mode gives you two independent delay lines for wider stereo and rhythmic effects, while the chorus mode is tuned for classic thickening and detune.

### Does Ubermod support automation of its controls?
Yes, every knob in the interface can be automated through your DAW's automation system, including mode, rate, depth and mix.

## Notes

Valhalla Ubermod and Valhalla DSP are trademarks of their respective owner. Windows is a trademark of Microsoft Corporation. Plugin formats and host compatibility are set by the vendor and your DAW.