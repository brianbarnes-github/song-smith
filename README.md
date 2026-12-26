<p align="center">
  <img src="docs/banner.jpg" alt="Songsmith ABC Creator: Shape every note." width="100%">
</p>

# Songsmith

**Songsmith** is a MIDI editor and ABC creator for *The Lord of the Rings Online*, for Windows, Linux and macOS. Open any MIDI file, shape it in a piano-roll editor, hear it through LOTRO-style instrument sounds, and render a LOTRO-ready ABC file that keeps the feel, beat and rhythm of your music.

> Songsmith is a work in progress and is shared for early testing. Feedback is welcome; see [Feedback](#feedback).

## Why Songsmith

The MIDI is the source of truth. Songsmith makes as few decisions for you as it can: the ABC reflects your MIDI as literally as LOTRO's format allows, and it only changes things when LOTRO forces it (the instrument's playable range, the 6-note chord limit, one tempo and meter per part). No hidden smoothing or clean-up passes. If the MIDI has detail, the ABC shows it.

## Features

### Edit
- Piano-roll MIDI editor with velocity and pitch-bend lanes, grid and swing, snap to grid and snap to key
- Quantize, Humanize, Transpose and Bake Pitch Bends, each with a live preview and a single undo step
- Split, join, legato, copy and paste across tracks, and track sections you can move, resize and delete
- Tempo and meter editor with a multi-meter ruler, and key detection for the song

### Refine
- Instrument card per part: transpose, volume, delay, usable range and chord-note filters
- **Note Maps** for pitched instruments, and **Drumsmith**, a drum-kit editor for mapping GM drums to LOTRO drum sounds (Maestro `.txt` import and export)
- **Chordsmith**: turn big chords into 1 to 6 notes you choose, to stay under LOTRO's 64-note polyphony cap
- Range band always shown, so out-of-range notes are visible while you edit

### Arrange
- Dockable panels: Parts, MIDI Editor, LOTRO Preview, Mixer, ABC Mixer, Volume, Level Meter and Loudness Timeline, with layouts you can save
- Song-wide fade-in and fade-out
- **Song Versions**: keep named variations of one song in a single `.songsmith` file
- Loop ranges, playback rate, and mute and solo per track

### Create
- Playback in two modes: plain MIDI, or **LOTRO** mode using LOTRO instrument sounds at your written dynamics
- Loudness meter per part, coloured against each instrument's measured dynamic thresholds
- **Render** to LOTRO ABC, WAV, FLAC, Ogg Vorbis, MP3 or MIDI, with diagnostics and a polyphony histogram
- Seventeen built-in themes plus your own custom themes, and hover tips you can turn down or off

## Download

Open the [Releases](../../releases) page. Each release holds one file per system, with Songsmith, the ABC Player and the LOTRO instrument sounds in it.

### Windows (64-bit)

1. Download the latest `song-smith-setup-<version>.exe`.
2. Run it.

The installer is not signed, so the first time you run it Windows shows this box:

![Windows protected your PC](docs/windows-protected-your-pc.png)

Click **More info**, then **Run anyway**.

### Linux (64-bit Intel or AMD)

1. Download `Songsmith-<version>-x86_64.AppImage`.
2. Mark it as runnable and start it: `chmod +x Songsmith-<version>-x86_64.AppImage`, then `./Songsmith-<version>-x86_64.AppImage`.

It needs Ubuntu 24.04, Debian 13, Fedora 40 or a newer system. Run it once with `--install` to add both programs to your applications menu.

### macOS (11 or newer, Apple Silicon or Intel)

1. Download `Songsmith-<version>-macos.dmg` and open it.
2. Drag both apps, Songsmith and Songsmith ABC Player, to Applications, and keep them in the same folder.
3. The apps are not signed with an Apple certificate, so macOS blocks the first open of each. Try to open the app, then allow it under **System Settings ▸ Privacy & Security ▸ Open Anyway**.

On a Mac, press Cmd where Songsmith says Ctrl.

The Linux and macOS versions are new and in their first beta. Band Helper and the ABC Player's Game files sound are Windows only.

## Quick start

1. **File → Import → MIDI…** and pick a MIDI file.
2. Double-click a track row to open it in the editor. Fix notes, quantize, or transpose.
3. Assign each part a LOTRO instrument on the instrument card. Press **Space** to listen; switch the transport toggle to **LOTRO** to hear it with LOTRO sounds.
4. **Song → Render…** (`F5`) to write the ABC. `F6` repeats your last render with no questions.
5. **File → Save** keeps everything, including your edits and settings, in a `.songsmith` file.

## Command-line converter

The Windows installer also installs `engines/forge.exe`, the converter that Songsmith uses. Run `forge.exe --help` to convert MIDI to ABC from a terminal. On Linux it is the AppImage's `--forge` option, and on a Mac it is `forge` inside `Songsmith.app/Contents/MacOS`.

## Feedback

Please open an [issue](../../issues) with what you were doing, what you expected, and what happened. A short MIDI file that shows the problem helps a great deal.

For questions, help and general discussion, join the [Songsmith Discord](https://discord.gg/8RBeMycc).

## Credits and licences

- The bundled playback SoundFont is the GPL-2 TimGM6mb bank, renamed `SongSmith.sf2`. Its licence text and notice are installed under `resources/licenses/`.
- `SongSmith-LOTRO.sf2` was built by the Songsmith project. Its instrument sounds come from the game and are © Standing Stone Games.
- Built with [JUCE](https://juce.com) and [TinySoundFont](https://github.com/schellingb/TinySoundFont) (MIT). The GS, XG and GM2 instrument names come from [JZZ-midi-GM](https://github.com/jazz-soft/JZZ-midi-GM) (MIT).

*The Lord of the Rings Online* is a trademark of Standing Stone Games. Songsmith is an independent fan tool and is not affiliated with or endorsed by Standing Stone Games, Middle-earth Enterprises or the Tolkien Estate.
