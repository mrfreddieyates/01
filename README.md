# Daily social strategy quiz

A multiple-choice quiz on social media strategy with three rounds of six questions a day (morning, 1 PM, 7 PM). Questions cover how to set up and run systems, and the best use cases for tools and tactics.

## Features

- Each round is six fresh questions written by Claude when you start it. The 64 built-in questions (and the **Learn more** button) are the backup when Claude isn't available
- Suggested follow-up questions under every question, plus a box to ask your own
- Simple lessons for each question you ask, covering what it is, how to set it up and when to use it, saved in a lessons list
- Lesson questions come back in later rounds on a spaced-review schedule
- Read-aloud using an open-source voice that runs in the browser, plus answer sounds
- Score and daily streak

## How it runs

`index.html` is built as a claude.ai artifact. Lessons, new questions from Learn more and saving to your account use claude.ai artifact features (`sample`, `db`, `user`). Opened anywhere else, the quiz, read-aloud and score still work, but those features are hidden or show a message.

## Open-source parts in `tts/`

| File | What it is | License |
| --- | --- | --- |
| `voice-1.txt` to `voice-3.txt`, `voice.json` | Piper "Kathleen" (low) voice model, split and base64-encoded | Voice dataset CC0; Piper MIT |
| `piper_phonemize.js`, `piper_phonemize.wasm` | Piper phonemizer (from `@diffusionstudio/piper-wasm` 1.0.0) | MIT / GPL-3.0 (espeak-ng) |
| `espeak.txt` | espeak-ng language data, gzipped and base64-encoded | GPL-3.0 |
| `ort.wasm.min.js`, `ort-wasm*.wasm` | ONNX Runtime Web 1.18.0 | MIT |

The model and data files are stored as base64 text because the artifact host only serves certain file types.
