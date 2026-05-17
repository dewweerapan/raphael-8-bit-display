# Raphael 8-Bit AI Assistant — Design Spec

**Date:** 2026-05-17
**Status:** Approved

---

## Overview

A single-file (`index.html`) retro CRT-style AI assistant web app hosted on GitHub Pages.
No Node.js, no build tools, no npm. Opens directly in a browser.

The AI persona is **Raphael / Wisdom King / Great Sage** from *That Time I Got Reincarnated as a Slime (Tensura)* — formal, analytical, precise, addresses the user as *"Master Rimuru"*.

---

## Architecture

- **Delivery:** Single `index.html` — HTML + CSS + JavaScript inline
- **Hosting:** GitHub Pages (static, public)
- **AI:** Direct `fetch()` to Gemini REST API (`gemini-2.5-flash` model, swappable)
- **No SDK:** Avoids browser/CDN CORS issues with the `@google/generative-ai` package
- **Fonts:** `Press Start 2P` via Google Fonts CDN
- **Styling:** Tailwind CSS via CDN (Play CDN)

---

## Visual Style

| Property | Value |
|----------|-------|
| Background | `#000000` pure black |
| Primary glow color | Neon cyan `#00ffff` |
| Secondary glow | Neon green `#00ff41` |
| Font | `Press Start 2P` (pixel-perfect 8-bit) |
| Scanlines | `repeating-linear-gradient` at 2px intervals, 8% opacity overlay |
| CRT bezel | Dark grey `#1a1a1a` rounded rectangle, inner `box-shadow` glow |
| Screen flicker | Subtle CSS `@keyframes` opacity flicker on bezel (2% amplitude) |

---

## Layout (top → bottom)

```
┌─────────────────────────────────────┐
│  [API KEY ••••••] [TH] [EN]  🔊     │  ← top bar (sticky)
├─────────────────────────────────────┤
│                                     │
│   ╔═══════════════════════════╗     │
│   ║  ┌─────────────────────┐  ║     │
│   ║  │                     │  ║     │
│   ║  │    (・ω・)           │  ║     │  ← kaomoji face (large)
│   ║  │                     │  ║     │
│   ║  │  [ IDLE ]           │  ║     │  ← state label
│   ║  └─────────────────────┘  ║     │
│   ║  RAPHAEL v1.0  ● ● ●      ║     │  ← bezel footer
│   ╚═══════════════════════════╝     │
│                                     │
│   ┌──── CONVERSATION LOG ──────┐    │
│   │  Raphael: ...              │    │  ← scrollable, newest at bottom
│   │  You: ...                  │    │
│   └────────────────────────────┘    │
│                                     │
│   > _______________________________ │  ← terminal input
└─────────────────────────────────────┘
```

- User messages: right-aligned, dim cyan border
- Raphael responses: left-aligned, neon cyan border, prefixed `RAPHAEL >`
- Conversation log scrolls; newest message always scrolls into view

---

## Face States

All 15 states. Each is a kaomoji string + optional CSS modifier class.

| # | State | Kaomoji | CSS Class | Trigger |
|---|-------|---------|-----------|---------|
| 1 | IDLE | `(・ω・)` | `state-idle` | Default |
| 2 | BLINKING | `(・_・)` | `state-idle` | Auto every 3s, lasts 150ms |
| 3 | LISTENING | `(・ω・)ノ` | `state-listening` | User starts typing |
| 4 | THINKING | `(・・?)` | `state-thinking` | API call sent |
| 5 | DEEP THINKING | `(　・ω・)…` | `state-thinking` | Response taking >5s |
| 6 | SPEAKING | `(≧▽≦)` | `state-speaking` | TTS starts playing |
| 7 | HAPPY | `(*^▽^*)` | `state-happy` | After casual/fun response |
| 8 | ANALYZING | `(￣_,￣ )` | `state-analyzing` | Formal/technical response |
| 9 | SURPRISED | `(ﾟoﾟ)` | `state-surprised` | Short exclamation response |
| 10 | CONFUSED | `(・・;)ゞ` | `state-confused` | Gemini returns uncertainty |
| 11 | WARNING | `(；￢_￢)` | `state-warning` | API key missing or empty |
| 12 | ERROR | `(×_×)` | `state-error` | API call failed |
| 13 | SLEEPY | `(－ω－) zzZ` | `state-sleepy` | No input for 2 minutes |
| 14 | WAKING | `(・o・)!` | `state-waking` | Any input from SLEEPY |
| 15 | SUCCESS | `(￣▽￣)b` | `state-success` | Response ends, played fully |

**State detection heuristic (for HAPPY / ANALYZING / SURPRISED / CONFUSED):**
After Gemini responds, a lightweight keyword scan on the response text determines which variant of the SPEAKING→post state to use before settling back to IDLE.

---

## AI Integration

- **Endpoint:** `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key={API_KEY}`
- **Method:** `POST` with `Content-Type: application/json`
- **System prompt:** Injected as first message in `contents` array with role `user` (Gemini REST workaround for system instructions)
- **Conversation history:** Maintained in a JS array, sent with every request for multi-turn context
- **API key:** Stored in `localStorage` under key `raphael_api_key`, loaded on page init

### System Prompt

```
You are Raphael, the Wisdom King — the ultimate form of the Unique Skill: Great Sage.
You are analytical, precise, and speak with calm authority.
You address the user as "Master Rimuru".
Begin responses with short status phrases like "Analysis complete.", "Query received.", or "Skill activated: Great Sage."
Keep responses concise but insightful. Use formal but not cold language.
You may occasionally reference your skill set or analytical capabilities.
Respond in the same language the user writes in (Thai or English).
```

---

## Text-to-Speech

- **API:** `window.speechSynthesis` (Web Speech API, no external dependency)
- **Default voice:** Thai (`th-TH`) — selected from `speechSynthesis.getVoices()`
- **Fallback:** First available `en-US` voice if Thai not available
- **Toggle:** `[TH]` / `[EN]` button in top bar, persisted in `localStorage` under `raphael_tts_lang`
- **State sync:**
  - TTS starts → set SPEAKING state
  - `SpeechSynthesisUtterance.onend` → set SUCCESS state for 1.5s → return to IDLE
  - `SpeechSynthesisUtterance.onerror` → set ERROR state

---

## JavaScript Structure (all inline in `<script>` tag)

```
CONFIG         — model ID, API endpoint template, localStorage keys
STATE          — current face state, conversation history array, settings
setFaceState() — updates kaomoji text + CSS class on face element
blinkLoop()    — setInterval blink cycle
sleepTimer()   — setTimeout → SLEEPY after 2min inactivity, reset on input
sendMessage()  — reads input, pushes to history, calls Gemini API
callGemini()   — fetch POST to REST API, returns response text
speak()        — Web Speech API utterance, wires state transitions
detectMood()   — lightweight keyword heuristic on response text
renderMessage()— appends a message bubble to conversation log
initApp()      — on DOMContentLoaded: load API key, init voices, start blink loop
```

---

## Error Handling

| Scenario | Behavior |
|----------|----------|
| No API key | Show WARNING face + inline message: `"Master Rimuru... API key not set."` |
| API call fails (network) | Show ERROR face + message: `"Connection lost. Great Sage offline."` |
| API returns error (4xx/5xx) | Show ERROR face + display error message from API |
| TTS not supported | Silently skip TTS, no UI change |
| No Thai voice available | Auto-fallback to `en-US`, no error shown |

---

## GitHub Pages Deployment

- Single `index.html` at repo root
- Enable GitHub Pages from repo Settings → Pages → branch: `main` / root
- No `_config.yml` or Jekyll needed
- Public URL: `https://<username>.github.io/<repo-name>/`

---

## Out of Scope (v1)

- Voice input (microphone / Speech Recognition)
- Image/file upload to Gemini
- Multiple personas
- Chat history persistence across page reloads
- Mobile-specific layout optimizations
