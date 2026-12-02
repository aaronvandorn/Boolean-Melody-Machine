# Boolean Melody Machine — notes for Claude

Generative melody and harmony: Boolean gates between Euclidean clocks, per-voice LFO + S&H quantized to scale, selectable synth engines and envelopes. Hosts the Form conductor (FORM-LINK.md). There is no live Web MIDI I/O yet (MIDI file export only). Note: the page currently loads in light mode, while the standard is dark by default.

## Ecosystem rules (shared by all of Aaron's music apps)

- This app is one of a set of single-file web apps on GitHub Pages (`aaronvandorn.github.io/<Repo>/`): Logic-Rhythm, Boolean-Melody-Machine, Choir, Tape-Loop-Deck, Mixing-Desk, Drum-Foundry, Axis-Stack, P-6, plus the planned Logic-Groove-Box. Everything lives in `index.html`. There is no build step.
- Shared modules are pasted into `index.html` between marker comments, and the repo keeps a source copy: Jam Link (`jam-link.js`, see JAM-LINK.md), Jam Clips (`jam-clips.js`), Kit Link (`kit-link.js`) and Form Link (FORM-LINK.md). Edit the source copy, paste the same block into every app that uses it, and check that the copies match. Don't change a module in one app only.
- Look: Tape Loop Deck hardware-console style, dark by default, Light/Dark toggle on `<html data-theme>`. The light theme uses Logic Rhythm's light palette, with blue as the accent in place of amber. Clock colors `--c0`–`--c5` are the same in both themes. Fonts are Archivo Narrow and Space Mono.
- Every app has Jam Link transport (40–240 BPM, 4 beats to the bar), Jam Clips MIDI + WAV export, and MIDI-learnable major controls, and follows Form Link where it applies (quantize to the bar's `scale`).
- US English spelling in UI text and docs.
- Push finished changes to this repo unless Aaron says a change is only a test.
