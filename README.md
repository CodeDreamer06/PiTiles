# PiTiles

Practice memorizing the digits of π by turning it into a musical performance. Type π one digit at a time — each correct digit plays the next note of a melody, while wrong digits trigger a jarring chromatic cluster. Falling tiles across 10 lanes (one per digit) show what's coming, piano-tiles style, over a drum-and-pad backing track.

## Features

- **Musical typing** — Correct digits advance through a melody (soft triangle-wave synth); wrong digits play a dissonant cluster with a noise burst.
- **MIDI import** — Load any `.mid` file. The parser reads all tracks, extracts the note sequence and tempo, and that melody becomes what you play by typing π.
- **Background music** — Scheduled drum pattern (kick, snare, hihat) plus a 4-bar pad progression (C–Am–F–G), all synced to an adjustable tempo.
- **Visual feedback** — Lane-based note highway with the next tile highlighted, hit-line glow, particle bursts on correct hits, and a beat pulse driven by the audio scheduler.
- **Stats** — Digits typed, current streak, best streak (saved to `localStorage`), and accuracy.

## Usage

Open `index.html` in a browser.

1. Press **0–9** on your keyboard, or tap the digit pad on mobile.
2. Each correct digit plays the next note and advances one step through π.
3. Adjust the tempo slider to set the typing pace.
4. Optionally click **Import MIDI** to load a `.mid` file and perform that piece by typing.

## Built with

Plain HTML, CSS, and JavaScript using the Web Audio API. Everything lives in a single self-contained file.
