# openSmacker

A tunable percussion synthesizer plugin for dance snares, toms, FM bells, and rim shots, combining modal shell synthesis, nonlinear snare wires, and four-mode transient shaping.

[Download latest release](https://github.com/alanmarcero/openSmacker-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openSmacker](docs/screenshots/preview.png)

## Features

openSmacker synthesizes four percussion voice modes (`Snare`, `Tom`, `Bell`, `Rim`) across four views (`Hit`, `Layers`, `Effects`, and `MIDI`) with an `Advanced controls` toggle for extended filter, flam, and effects parameters.

| Section | Highlights |
| --- | --- |
| Body & tuning | Struck 2-pole shell modal bank (Snare, Tom, Rim) or 4x oversampled FM synthesis (Bell), Shell Q, 15 to 1200 ms body decay, two-stage pitch sweep (-24 to +36 st), key tracking, and 12 dB/oct ZDF SVF high-pass and low-pass filters |
| Wires & sizzle | Four textures (`Snare wires` via an 8-comb nonlinearly coupled bank, `White sizzle`, `Velvet air`, `Metallic ring`), wire tension, attack/hold/decay/curve shaping, filters, and stereo width |
| Strike & flam | Four strike types (`Stick`, `Mallet`, `Rimshot`, `Laser`), strike frequency and filters, plus 1 to 5 pre-strike flam hits with spacing, decay, humanization, and stereo spread |
| Envelope & MIDI | `One-shot` or `Hold notes` ADSR (release up to 20 s), separate velocity/aftertouch/CC depth per layer, host-synced `1/8`, `1/16`, and `1/32` rolls with probability and accents, right-click `Lock Param`, and right-click MIDI CC (0-127) mapping |
| Effects & Output | 4x oversampled ADAA pre-sum saturation (`Tape`, `Tube`, `Hard clip`, `Wavefold`), parallel compressor, 8-line FDN gated reverb, echo, host-synced reverse swell, `Freeze hit`, `Drag WAV` export, stereo width, note-snapped 3-band EQ (+/-12 dB), and brickwall limiter |
| Routing & presets | 56 factory presets across 6 dance styles (Uplifting, Rolling, Progressive, Psy, Tech, Classic), main stereo output plus optional dry `Body`, `Wires`, and `Transient` auxiliary buses, 0 samples latency, Undo/Redo, A/B compare, and 70% to 200% window scaling |

User presets save to `Documents/Alan Marcero/openSmacker/Presets` with search and favorites in the preset browser.

## Installation

Install with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) (recommended) to download and place plugin binaries automatically.

For manual installation on Windows x64, download `openSmacker-Windows.zip` from the [latest GitHub Release](https://github.com/alanmarcero/openSmacker-releases/releases/latest), extract it, and copy the formats you use into standard system plugin directories:

- VST3 (`openSmacker.vst3`): `C:\Program Files\Common Files\VST3`
- LV2 (`openSmacker.lv2`): `C:\Program Files\Common Files\LV2`
- Standalone (`openSmacker.exe`): run from any folder

If macOS or Linux release archives are published later, standard plugin folders are `/Library/Audio/Plug-Ins/VST3`, `/Library/Audio/Plug-Ins/Components` (AU), and `/Library/Audio/Plug-Ins/LV2` on macOS, and `~/.vst3` and `~/.lv2` on Linux. Rescan plugins in your DAW after copying files.

## Platform status

All plugins in this collection are in beta, and features or parameters may change between releases. Prebuilt GitHub releases currently target Windows x64; macOS and Linux builds are not yet kept up to date. Source code is available at [alanmarcero/openSmacker](https://github.com/alanmarcero/openSmacker).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
