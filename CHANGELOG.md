# Changelog

User-facing changes, newest first. Every `feat:` or `fix:` that a user would
notice adds a plain-language line under **Unreleased** in the same commit, with
its issue number. At a release, `tools/release.sh prepare` renames **Unreleased**
to the version and date; the next change adds a new **Unreleased** section above
it. The About box's Version tab shows the newest section, so keep each section
short (15,000 bytes at most).

This file starts at the first public beta. What changed during development is in
`docs/history/CHANGELOG-development.md`.

## 0.9.1 - 2026-12-11

- New: on the main page, right-drag across the note strips to lasso a stretch of time on the tracks you sweep. Cut, Copy and Delete (Edit menu, right-click menu, Ctrl+X, Ctrl+C, Delete) take the notes that start inside it; Paste puts them back on their own tracks at the marker (or the playhead); Paste Insert at Start or Paste Insert at Marker, each with All Tracks or Selected Tracks, first opens a gap the length of the stretch, so everything after the paste point moves later. No note is ever chopped at the lasso's edges. Each is one undo step. A right-click that does not drag now opens its menu when you let go of the button instead of when you press it (#223).
- The song details at the top of an ABC file now include the song's length, as a `% Duration: 3:45` line after `% Created:`. It follows the *Song details at the top* checkbox in Preferences > ABC Output (#222).
- New: Song > Add Bars… adds empty bars to the whole song. Choose how many, and where: at the start, at the marker or at the playhead. The bars go in at that exact place, even in the middle of a bar, and everything after it moves later on every track. One undo step takes it back (#221).
- Guitar Pro 6 files (`.gpx`) can now be imported, from File > Import > Guitar Pro… or by dropping the file on the window. Drum notes with a sound Songsmith does not know are left out and counted in the import's warnings (#220).
- A song with no name now asks for one before you render. An empty Name box is ringed in the theme's accent colour and shows the file name the ABC would take; the Render window has a new Song name box that is ringed and ready to type in; the Level 1 diagnostics and a render made without a name list a warning; and the Mentor puts a hammer on the Name box. Ignoring the warning turns all of it off for that song (#218).
- Fixed the `%trackname` label in Preferences > ABC Output being described as the MIDI track name. It writes the name you gave the part on its part card, or the instrument's name when the part has none, and the label and its tip now say so. Nothing in the ABC changes (#217).
- The ABC player now recognises an instrument in a title line by the game's name for it (Basic Flute, Student's Fiddle, Jaunty Hand-Knells) and by its abbreviation (LoA, Fl, LMF, Drm), so songs made with the `%gameinstname` and `%instabbr` labels open with the right instruments. "Student's Fiddle" was being read as the plain Fiddle. A `%%song-part` line may use those names too, titles that say "Traveller's Trusty" are read again, and Write to ABC keeps the title's own style of name (#215).
- The ABC title line has another new label, `%instabbr`, in Preferences > ABC Output: it writes a short name for the instrument (LoA for Lute of Ages, Fl for Flute, LMF for Lonely Mountain Fiddle, Drm for Drums). Make Instruments Unique numbers it too (#216).
- The ABC title line has a new label, `%gameinstname`, in Preferences > ABC Output: it writes the instrument as the game names it (Basic Flute, Student's Fiddle, Jaunty Hand-Knells). Make Instruments Unique numbers it too. The Traveller's Trusty is now named Traveller's Trusty Fiddle in every list and in the ABC (the `%instrumentname` label and the part comment). The ABC player reads the new name from a part comment (#214).
- Fixed the song length in the ABC title line (`%time`) being wrong on songs with tempo changes: it now shows the song's true length, the same as the file name. The length in both places is now cut to the whole second instead of rounded, so a song of 8:59.7 reads 8:59, not 9:00. (#213)
- Fixed a song going silent in MIDI playback after its original end when you made it longer by pasting or moving sections past the end. Many MIDI files finish each track by turning the volume down to nothing; those closing events now move to the new end of the track. A song you already made longer keeps them where they were: delete the Expression point at the old end of each track (#212).
- MIDI editor: Transpose now works from the keyboard. Press T, type the number of semitones and press Enter. The cursor starts in the Semitones box and Enter presses OK (#211).
- Aulë the Smith now lets a track sit on several parts. A band whose players are not Unique (two drummers, for example) used to keep each shared track on the first player only, so the second drummer was missing from the Drums step. Every player now keeps the tracks the band gives them. On the Parts step you can also put a track on more than one part by hand: drag it from the left onto another part, or hold Ctrl while dropping a chip to copy it. On the Fit step a shared track is listed under each part with its own transpose (#210).
- The ABC player colours the text: header lines, %% directives, comments and dynamics each have a colour you can change in Preferences > Appearance (#209).
- The ABC player's Preferences are grouped into three areas: ABC Behavior, System and Appearance (#208).
- Note Masks now work on the note the game would play. A mask rule used to look at the note in the MIDI file, so on a transposed track a rule for B4 missed the notes that ended up on B4. It now catches every note that lands on that pitch after the track, part and song transposes and the fold into the instrument's range. A song that already uses a mask on a transposed part will sound different: open the mask and check its rules. Drum Kits are unchanged (#206).
- The preview shows which notes a Note Mask moved: each is drawn at its new pitch with a yellow band (#207).
- Fixed a drum hit that stayed silent in the game when two drums of the built-in kit that share one game sound (such as Ride Bell and Ride Cymbal) overlapped at different volumes. The earlier hit now ends just before the later one starts, as for every other instrument (#201).
- MIDI editor: hold Ctrl and drag a note to copy the selected notes to another semitone or another time. The originals stay where they were. A Ctrl-click without a drag still adds a note to the selection or removes it (#202).
- MIDI editor: Paste now follows the row you click. Copy some notes, click a semitone row, then Paste (or right-click and choose Paste Here): the first copied note lands on that row and the others keep their distance from it. Paste straight after a copy, Paste at Origin and Paste at Mark still keep the copied pitches (#203).
- The ABC player and Diagnostics Level 3 no longer report a note or rest of exactly 60 ms as too short for LOTRO, except at 30, 60, 90 and 120 bpm, where the game does refuse it. Songs made with other tools that use 60 ms notes (such as BruTE at Q: 125) now play without the error (#205).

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
