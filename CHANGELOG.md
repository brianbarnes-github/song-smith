# Changelog

User-facing changes, newest first. Every `feat:` or `fix:` that a user would
notice adds a plain-language line under **Unreleased** in the same commit, with
its issue number. At a release, `tools/release.sh prepare` renames **Unreleased**
to the version and date; the next change adds a new **Unreleased** section above
it. The About box's Version tab shows the newest section, so keep each section
short (15,000 bytes at most).

This file starts at the first public beta. What changed during development is in
`docs/history/CHANGELOG-development.md`.

## 0.9.0 - 2026-12-02

The first public beta of Songsmith and the ABC player.

- Songsmith turns a MIDI, ABC, Guitar Pro or MusicXML file into a LOTRO ABC song: tracks, a MIDI editor, parts with LOTRO instruments, and a preview of what the game will play.
- Hear the song with the LOTRO sounds before you take it into the game, with level and loudness meters.
- The Smiths: Aulë sets up parts after an import, Bandsmith fills them from your band, Drumsmith and Notesmith choose drum and note sounds, Chordsmith thins big chords, and the Mentor lists what is left to fix.
- Diagnostics in four levels (MIDI, LOTRO, ABC, Arrangement) find what the game will refuse or play badly, and jump to the note.
- Mixing and arranging: the ABC Mixer, Volume Shaping, the Arrangement window, and versions of a song's parts and MIDI.
- Render to ABC, WAV, FLAC, Ogg, MP3 or MIDI, whole song or one file per part.
- The ABC player plays one ABC file through the LOTRO sounds or your game's own sound files, and lets you edit its dynamics.
- One installer for both programs and the LOTRO sounds. Windows only (64-bit).
- If something goes wrong: Help ▸ System Scan and Help ▸ Save Support Bundle gather what is needed for a report. Unsaved work is offered back after a crash.
