# RAPHAEL — Wisdom King AI Assistant

A retro CRT-style AI assistant powered by Google Gemini 2.5 Flash.
Persona: Raphael / Great Sage from *That Time I Got Reincarnated as a Slime*.

## Quick Start (local)

1. Get a free Gemini API key at https://aistudio.google.com/app/apikey
2. Open `index.html` in any modern browser (Chrome recommended for best TTS)
3. Paste your API key in the top bar and click **SAVE**
4. Type a message and press **Enter**

## Features

- 15 animated kaomoji face states (IDLE, THINKING, SPEAKING, ERROR, SLEEPY, and more)
- CRT scanline + screen flicker visual effects
- Thai / English Text-to-Speech toggle (Thai default)
- Multi-turn conversation memory within the session
- API key stored in browser `localStorage` — never sent anywhere except Google

## GitHub Pages Deployment

1. Push this repo to GitHub (must be public)
2. Go to **Settings → Pages**
3. Set Source: **Deploy from a branch** → `main` → `/ (root)`
4. Click **Save**

Your site will be live at:
`https://<your-username>.github.io/<repo-name>/`

## TTS Notes

- Chrome on Windows/Mac has the best Thai voice support
- If no Thai voice is available, the app falls back to English automatically
- Toggle between TH/EN with the button in the top bar

## Customization

- **Change model:** Edit `CONFIG.apiUrl` in `index.html` — swap `gemini-2.5-flash` for any Gemini model ID
- **Change persona:** Edit `SYSTEM_PROMPT` in `index.html`
- **Add face states:** Add an entry to `FACES` and a `.state-*` CSS class
