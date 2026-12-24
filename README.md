# openSmacker

A tunable percussion synthesizer plugin for snares, toms, bells, and rim shots. Each hit layers a struck drum body, wires, and a transient. The pitch, tail, drive, reverb, reverse, output, and MIDI controls work the same way as in openKicker.

[Download latest release](https://github.com/alanmarcero/openSmacker-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openSmacker](docs/screenshots/preview.png)

## Features

The editor has three pages. `Hit` shapes the sound, `Perform` holds flams, rolls, velocity, and MIDI, and `Effects` holds reverse, drive, compressor, echo, and reverb. `Advanced controls` adds the less common controls to every page.

- Four drums (`Snare`, `Tom`, `Bell`, `Rim`) on pads next to a waveform of the hit as it plays, with every effect included.
- A pitch dive of up to 6 octaves, and a second, faster snap of up to 5 octaves for a harder attack. `Root` sets the note that `Audition` and rolls play, and `Tracking` sets how far the pitch follows the keys.
- Four wire sources (`Snare Wires`, `White Sizzle`, `Velvet Air`, `Metallic Ring`) and four transients (`Stick`, `Mallet`, `Rimshot`, `Laser`), each with its own level and filters.
- Separate decay times and curves for the body and the wires, from 15 ms to 4 s until silence.
- `Hold MIDI notes` turns the drum into an instrument with an ADSR envelope and up to 8 notes. `Mono` lets each hit stop the one before it.
- `Freeze` renders the hit into the project and plays the recording on every key. Levels, filters, and effects stay live.
- Flams of 1 to 5 strokes, and host-synced rolls with accents and probability.
- Reverse swells that land on the beat, 4x oversampled drive, a parallel compressor, a tempo echo, and a reverb with a gate that reopens on every hit.
- A 3-band EQ with frequencies that snap to notes, and a lookahead limiter that holds every peak below `Ceiling`.
- 56 factory presets in six styles: 16 Uplifting, and 8 each in Rolling, Progressive, Psy, Tech, and Classic.
- Searchable user presets with favorites in `Documents/Alan Marcero/openSmacker/Presets`, a patch library, undo and redo, A/B compare, and drag and drop of the hit as a 24-bit WAV.

## Outputs and latency

The main stereo output comes with three optional stereo outputs for the body, the wires, and the transient. They follow the level and the filters of their layer and skip the effects.

The limiter looks 64 samples ahead, and the plugin reports that latency to the host. The zero-latency mode in `Setup` turns the lookahead off.

## Projects from version 2

Version 3 has a new synth. Projects, A/B slots, and user presets from version 2 load with their controls converted, their MIDI CC assignments, and their frozen hits. They do not sound identical, so keep version 2 for a mix that must not change.

## Installation

Install with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) (recommended) to download and place plugin binaries automatically.

For manual installation on Windows x64, download `openSmacker-Windows.zip` from the [latest GitHub Release](https://github.com/alanmarcero/openSmacker-releases/releases/latest), extract it, and copy the formats you use into standard system plugin directories:

- VST3 (`openSmacker.vst3`): `C:\Program Files\Common Files\VST3`
- CLAP (`openSmacker.clap`): `C:\Program Files\Common Files\CLAP`
- LV2 (`openSmacker.lv2`): `C:\Program Files\Common Files\LV2`
- Standalone (`openSmacker.exe`): run from any folder

If macOS or Linux release archives are published later, standard plugin folders are `/Library/Audio/Plug-Ins/VST3`, `/Library/Audio/Plug-Ins/Components` (AU), and `/Library/Audio/Plug-Ins/LV2` on macOS, and `~/.vst3` and `~/.lv2` on Linux. Rescan plugins in your DAW after copying files.

## Platform status

All plugins in this collection are in beta, and features or parameters may change between releases. Prebuilt GitHub releases currently target Windows x64; macOS and Linux builds are not yet kept up to date. Source code is available at [alanmarcero/openSmacker](https://github.com/alanmarcero/openSmacker).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
