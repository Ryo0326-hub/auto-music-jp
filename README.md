# auto-music-jp

AI-assisted Japanese lyric + beat generator.

## Structure
- `data/refs/` — local reference MP3s (ignored by Git)
- `data/vibes/` — JSON vibe descriptors
- `lyrics/` — prompts and generated lyric outputs
- `music/` — MIDI and rendered audio outputs
- `app/` — FastAPI/React app (later)
- `notebooks/` — experiments & EDA

## Quick start
- Put reference MP3s in `data/refs/` (won't be committed).
- Describe target vibes in `data/vibes/*.json`.
