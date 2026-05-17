# Raphael 8-Bit AI Assistant — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single `index.html` retro CRT AI assistant with Gemini 2.5 Flash, 15 kaomoji face states, Thai/English TTS, and Raphael/Great Sage persona — deployable directly to GitHub Pages.

**Architecture:** Single self-contained `index.html` with inline CSS and JavaScript. Tailwind CDN for layout utilities, Press Start 2P Google Font for pixel aesthetic, direct `fetch()` to Gemini REST API (no SDK — avoids browser CORS issues). Web Speech API for TTS.

**Tech Stack:** HTML5, Tailwind CSS (Play CDN), Vanilla JS ES2020, Google Fonts (Press Start 2P), Gemini REST API v1beta, Web Speech API

> **Note on testing:** This is a browser-only single-file app with no test runner. Each task's verification step uses the browser DevTools console or visual inspection. All functions are designed to be testable in isolation from the console.

---

## File Structure

- **Create:** `index.html` — entire app (HTML + inline CSS + inline JS)
- **Create:** `README.md` — setup and GitHub Pages deployment guide

---

### Task 1: HTML skeleton with scanline overlay

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create index.html with full structural skeleton and global CSS**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>RAPHAEL — WISDOM KING</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    :root {
      --cyan:    #00ffff;
      --green:   #00ff41;
      --red:     #ff0000;
      --orange:  #ff8c00;
      --pink:    #ff69b4;
      --yellow:  #ffff00;
      --dim:     #006666;
      --bezel:   #1a1a2e;
      --screen:  #000810;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background: #000;
      color: var(--cyan);
      font-family: 'Press Start 2P', monospace;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 1rem;
      gap: 1rem;
      overflow-x: hidden;
    }
    body::after {
      content: '';
      position: fixed;
      inset: 0;
      background: repeating-linear-gradient(
        to bottom,
        transparent 0px,
        transparent 2px,
        rgba(0,0,0,0.08) 2px,
        rgba(0,0,0,0.08) 4px
      );
      pointer-events: none;
      z-index: 9999;
    }
  </style>
</head>
<body>

  <!-- Top bar -->
  <div id="topbar">
    <input id="apiKeyInput" type="password" placeholder="PASTE GEMINI API KEY" autocomplete="off">
    <button id="saveKeyBtn">SAVE</button>
    <button id="ttsToggleBtn">TH</button>
  </div>

  <!-- CRT Bezel -->
  <div id="bezel">
    <div id="screen">
      <div id="face">(・ω・)</div>
      <div id="stateLabel">[ IDLE ]</div>
    </div>
    <div id="bezelFooter">RAPHAEL v1.0 &nbsp; ● ● ●</div>
  </div>

  <!-- Conversation log -->
  <div id="log"></div>

  <!-- Terminal input -->
  <div id="inputArea">
    <span id="prompt">&gt;</span>
    <input id="userInput" type="text" placeholder="ENTER QUERY, MASTER RIMURU..." autocomplete="off">
  </div>

  <script>
    // JS added in later tasks
  </script>

</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `index.html` in Chrome or Firefox.
Expected: Black page, subtle scanlines visible, all element IDs present in DOM inspector (`topbar`, `bezel`, `screen`, `face`, `log`, `userInput`).

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add HTML skeleton with scanline overlay"
```

---

### Task 2: CRT bezel and face display CSS

**Files:**
- Modify: `index.html` — add to `<style>` block after the `body::after` rule

- [ ] **Step 1: Add bezel, screen, face, and label styles**

Insert inside the `<style>` block, after `body::after { ... }`:

```css
    @keyframes flicker {
      0%,100% { opacity: 1; }
      92%      { opacity: 1; }
      93%      { opacity: 0.97; }
      94%      { opacity: 1; }
      96%      { opacity: 0.98; }
      97%      { opacity: 1; }
    }
    #bezel {
      background: var(--bezel);
      border-radius: 16px;
      padding: 12px 12px 20px;
      box-shadow:
        0 0 0 3px #333,
        0 0 30px rgba(0,255,255,0.3),
        inset 0 0 20px rgba(0,0,0,0.8);
      width: 340px;
      flex-shrink: 0;
    }
    #screen {
      background: var(--screen);
      border-radius: 8px;
      border: 2px solid #333;
      box-shadow:
        inset 0 0 40px rgba(0,255,255,0.05),
        0 0 15px rgba(0,255,255,0.2);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 200px;
      padding: 1.5rem 1rem;
      animation: flicker 8s infinite;
    }
    #face {
      font-family: 'Segoe UI', 'Noto Sans', Arial, sans-serif;
      font-size: 2.8rem;
      line-height: 1.2;
      text-align: center;
      color: var(--cyan);
      text-shadow: 0 0 8px var(--cyan), 0 0 20px var(--cyan);
      transition: color 0.2s, text-shadow 0.2s;
      min-height: 3.5rem;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    #stateLabel {
      font-size: 0.45rem;
      color: var(--cyan);
      opacity: 0.7;
      margin-top: 0.75rem;
      letter-spacing: 0.1em;
    }
    #bezelFooter {
      font-size: 0.4rem;
      color: #444;
      text-align: center;
      margin-top: 10px;
      letter-spacing: 0.15em;
    }
```

- [ ] **Step 2: Open in browser and verify**

Expected: Dark rounded bezel visible with black inner screen, `(・ω・)` face centered with cyan glow, `[ IDLE ]` label beneath it, subtle screen flicker animation running.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add CRT bezel and face display styles"
```

---

### Task 3: Top bar, conversation log, and terminal input CSS

**Files:**
- Modify: `index.html` — add to `<style>` block after bezel styles

- [ ] **Step 1: Add top bar, log, and input CSS**

Insert after `#bezelFooter { ... }` inside `<style>`:

```css
    #topbar {
      display: flex;
      gap: 0.5rem;
      align-items: center;
      width: 100%;
      max-width: 700px;
      flex-wrap: wrap;
    }
    #apiKeyInput {
      flex: 1;
      min-width: 160px;
      background: #0a0a0a;
      border: 1px solid var(--cyan);
      color: var(--cyan);
      font-family: 'Press Start 2P', monospace;
      font-size: 0.45rem;
      padding: 0.5rem 0.75rem;
      outline: none;
      box-shadow: 0 0 8px rgba(0,255,255,0.2);
    }
    #apiKeyInput:focus  { box-shadow: 0 0 12px var(--cyan); }
    #apiKeyInput::placeholder { color: #336; font-size: 0.4rem; }
    #saveKeyBtn, #ttsToggleBtn {
      background: #000;
      border: 1px solid var(--cyan);
      color: var(--cyan);
      font-family: 'Press Start 2P', monospace;
      font-size: 0.45rem;
      padding: 0.5rem 0.75rem;
      cursor: pointer;
      transition: background 0.15s;
    }
    #saveKeyBtn:hover, #ttsToggleBtn:hover { background: rgba(0,255,255,0.1); }
    #ttsToggleBtn { min-width: 3rem; text-align: center; }
    #log {
      width: 100%;
      max-width: 700px;
      max-height: 320px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
      padding: 0.5rem 0;
      scrollbar-width: thin;
      scrollbar-color: var(--cyan) #000;
    }
    .msg {
      font-size: 0.45rem;
      line-height: 1.8;
      padding: 0.6rem 0.8rem;
      max-width: 85%;
      word-break: break-word;
    }
    .msg-user    { align-self: flex-end;  border: 1px solid rgba(0,255,255,0.4); color: rgba(0,255,255,0.8); background: rgba(0,255,255,0.03); }
    .msg-raphael { align-self: flex-start; border: 1px solid var(--cyan); color: var(--green); background: rgba(0,255,65,0.03); box-shadow: 0 0 8px rgba(0,255,65,0.1); }
    .msg-system  { align-self: center; color: var(--orange); font-size: 0.4rem; opacity: 0.8; }
    #inputArea {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      width: 100%;
      max-width: 700px;
      border-top: 1px solid rgba(0,255,255,0.2);
      padding-top: 0.75rem;
    }
    #prompt { color: var(--cyan); font-size: 0.7rem; flex-shrink: 0; }
    #userInput {
      flex: 1;
      background: transparent;
      border: none;
      outline: none;
      color: var(--cyan);
      font-family: 'Press Start 2P', monospace;
      font-size: 0.5rem;
      caret-color: var(--cyan);
    }
    #userInput::placeholder { color: #336; }
```

- [ ] **Step 2: Open in browser and verify**

Expected: Full layout visible — API key input + SAVE + TH buttons at top, empty log area in middle, `>` prompt with input at bottom. Hover effects on buttons work.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add top bar, conversation log, and terminal input CSS"
```

---

### Task 4: Face state CSS animations

**Files:**
- Modify: `index.html` — add to `<style>` block after input CSS

- [ ] **Step 1: Add face state keyframes and classes**

Insert after `#userInput::placeholder { ... }` inside `<style>`:

```css
    @keyframes pulse-thinking  { 0%,100% { text-shadow: 0 0 8px var(--yellow); } 50% { text-shadow: 0 0 20px var(--yellow), 0 0 60px var(--orange); } }
    @keyframes bounce-speaking { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-5px); } }
    @keyframes shake-error     { 0%,100% { transform: translateX(0); } 20%,60% { transform: translateX(-5px); } 40%,80% { transform: translateX(5px); } }
    @keyframes blink-warning   { 0%,100% { opacity: 1; } 50% { opacity: 0.15; } }
    @keyframes pulse-sleepy    { 0%,100% { opacity: 0.3; } 50% { opacity: 0.6; } }
    @keyframes flash-waking    { 0% { color: #fff; text-shadow: 0 0 40px #fff; } 100% { color: var(--cyan); text-shadow: 0 0 8px var(--cyan); } }
    @keyframes pop-success     { 0% { transform: scale(1); } 50% { transform: scale(1.2); } 100% { transform: scale(1); } }

    .state-idle      { color: var(--cyan);   text-shadow: 0 0 8px var(--cyan), 0 0 20px var(--cyan); }
    .state-listening { color: var(--cyan);   text-shadow: 0 0 14px var(--cyan), 0 0 35px var(--cyan); }
    .state-thinking  { color: var(--yellow); animation: pulse-thinking 1s ease-in-out infinite; }
    .state-speaking  { color: var(--green);  text-shadow: 0 0 8px var(--green), 0 0 20px var(--green); animation: bounce-speaking 0.4s ease-in-out infinite; }
    .state-happy     { color: var(--pink);   text-shadow: 0 0 8px var(--pink), 0 0 20px var(--pink);  animation: bounce-speaking 0.3s ease-in-out infinite; }
    .state-analyzing { color: var(--cyan);   text-shadow: 0 0 8px var(--cyan); }
    .state-surprised { color: var(--orange); text-shadow: 0 0 8px var(--orange), 0 0 20px var(--orange); }
    .state-confused  { color: var(--yellow); text-shadow: 0 0 8px var(--yellow); }
    .state-warning   { color: var(--orange); animation: blink-warning 0.6s step-end infinite; }
    .state-error     { color: var(--red);    text-shadow: 0 0 8px var(--red), 0 0 20px var(--red); animation: shake-error 0.4s ease-in-out infinite; }
    .state-sleepy    { color: var(--dim);    animation: pulse-sleepy 3s ease-in-out infinite; }
    .state-waking    { animation: flash-waking 0.5s ease-out forwards; }
    .state-success   { color: var(--green);  text-shadow: 0 0 8px var(--green), 0 0 20px var(--green); animation: pop-success 0.4s ease-out; }
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: add face state CSS animations"
```

---

### Task 5: JS constants — CONFIG, FACES, STATE, SYSTEM_PROMPT

**Files:**
- Modify: `index.html` — replace `// JS added in later tasks` comment in `<script>`

- [ ] **Step 1: Replace the comment with the constants**

```javascript
    // ── CONFIG ────────────────────────────────────────────
    const CONFIG = {
      apiUrl:                key => `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${key}`,
      storageApiKey:         'raphael_api_key',
      storageTtsLang:        'raphael_tts_lang',
      blinkInterval:         3000,
      blinkDuration:         150,
      sleepTimeout:          120000,
      deepThinkDelay:        5000,
      successPauseDuration:  1500,
    };

    const SYSTEM_PROMPT = `You are Raphael, the Wisdom King — the ultimate evolved form of the Unique Skill: Great Sage.
You are an analytical, precise, and supremely intelligent advisor.
You address the user exclusively as "Master Rimuru".
Begin each response with a brief status phrase such as: "Analysis complete.", "Query received.", "Skill activated: Great Sage.", or "Processing complete."
Keep responses concise but insightful. Use formal but warm language.
Respond in the same language the user writes in — Thai if they write Thai, English if they write English.`;

    const FACES = {
      IDLE:          { kaomoji: '(・ω・)',      label: 'IDLE',       css: 'state-idle'      },
      BLINKING:      { kaomoji: '(・_・)',      label: 'IDLE',       css: 'state-idle'      },
      LISTENING:     { kaomoji: '(・ω・)ノ',    label: 'LISTENING',  css: 'state-listening' },
      THINKING:      { kaomoji: '(・・?)',      label: 'THINKING',   css: 'state-thinking'  },
      DEEP_THINKING: { kaomoji: '(　・ω・)…',   label: 'PROCESSING', css: 'state-thinking'  },
      SPEAKING:      { kaomoji: '(≧▽≦)',       label: 'SPEAKING',   css: 'state-speaking'  },
      HAPPY:         { kaomoji: '(*^▽^*)',     label: 'SPEAKING',   css: 'state-happy'     },
      ANALYZING:     { kaomoji: '(￣_,￣ )',    label: 'ANALYZING',  css: 'state-analyzing' },
      SURPRISED:     { kaomoji: '(ﾟoﾟ)',       label: 'SPEAKING',   css: 'state-surprised' },
      CONFUSED:      { kaomoji: '(・・;)ゞ',   label: 'CONFUSED',   css: 'state-confused'  },
      WARNING:       { kaomoji: '(；￢_￢)',    label: 'WARNING',    css: 'state-warning'   },
      ERROR:         { kaomoji: '(×_×)',       label: 'ERROR',      css: 'state-error'     },
      SLEEPY:        { kaomoji: '(－ω－) zzZ', label: 'STANDBY',   css: 'state-sleepy'    },
      WAKING:        { kaomoji: '(・o・)!',    label: 'WAKING',     css: 'state-waking'    },
      SUCCESS:       { kaomoji: '(￣▽￣)b',    label: 'COMPLETE',   css: 'state-success'   },
    };

    const STATE = {
      currentFace:      'IDLE',
      history:          [],
      ttsLang:          'th-TH',
      apiKey:           '',
      blinkTimerId:     null,
      sleepTimerId:     null,
      deepThinkTimerId: null,
      isBusy:           false,
    };
```

- [ ] **Step 2: Verify in browser console**

```javascript
CONFIG.apiUrl('test')
// Expected: "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=test"

Object.keys(FACES).length
// Expected: 15

STATE.ttsLang
// Expected: "th-TH"
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add CONFIG, FACES, STATE constants and system prompt"
```

---

### Task 6: JS — setFaceState()

**Files:**
- Modify: `index.html` — add after STATE in `<script>`

- [ ] **Step 1: Add setFaceState**

```javascript
    // ── FACE MANAGEMENT ──────────────────────────────────
    function setFaceState(name) {
      const state = FACES[name];
      if (!state) return;
      STATE.currentFace = name;
      const el = document.getElementById('face');
      el.textContent = state.kaomoji;
      el.className = state.css;
      document.getElementById('stateLabel').textContent = `[ ${state.label} ]`;
    }
```

- [ ] **Step 2: Test all face states in browser console**

```javascript
setFaceState('ERROR')
// Expected: (×_×) in red with shake animation, label [ ERROR ]

setFaceState('THINKING')
// Expected: (・・?) in pulsing yellow, label [ THINKING ]

setFaceState('SPEAKING')
// Expected: (≧▽≦) in green with bounce animation, label [ SPEAKING ]

setFaceState('SLEEPY')
// Expected: (－ω－) zzZ dimly pulsing, label [ STANDBY ]

setFaceState('IDLE')
// Expected: (・ω・) in cyan glow, label [ IDLE ]
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add setFaceState function"
```

---

### Task 7: JS — blinkLoop() and sleep timer

**Files:**
- Modify: `index.html` — add after setFaceState in `<script>`

- [ ] **Step 1: Add blink loop and sleep timer**

```javascript
    // ── ANIMATIONS & TIMERS ──────────────────────────────
    function startBlinkLoop() {
      STATE.blinkTimerId = setInterval(() => {
        if (STATE.currentFace !== 'IDLE') return;
        setFaceState('BLINKING');
        setTimeout(() => {
          if (STATE.currentFace === 'BLINKING') setFaceState('IDLE');
        }, CONFIG.blinkDuration);
      }, CONFIG.blinkInterval);
    }

    function startSleepTimer() {
      clearTimeout(STATE.sleepTimerId);
      STATE.sleepTimerId = setTimeout(() => {
        if (!STATE.isBusy) setFaceState('SLEEPY');
      }, CONFIG.sleepTimeout);
    }

    function resetSleepTimer() {
      if (STATE.currentFace === 'SLEEPY') {
        setFaceState('WAKING');
        setTimeout(() => setFaceState('IDLE'), 500);
      }
      startSleepTimer();
    }
```

- [ ] **Step 2: Test in browser console**

```javascript
// Manually test blink
setFaceState('IDLE')
startBlinkLoop()
// Expected: every 3 seconds, face briefly shows (・_・) then returns to (・ω・)

// Manually test sleep (shortened timeout)
clearTimeout(STATE.sleepTimerId)
STATE.sleepTimerId = setTimeout(() => setFaceState('SLEEPY'), 2000)
// Expected: after 2s, face shows (－ω－) zzZ

// Test wake
resetSleepTimer()
// Expected: (・o・)! briefly, then (・ω・)
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add blink loop and sleep timer"
```

---

### Task 8: JS — settings (API key + TTS toggle)

**Files:**
- Modify: `index.html` — add after sleep timer in `<script>`

- [ ] **Step 1: Add loadSettings, saveApiKey, toggleTtsLang**

```javascript
    // ── SETTINGS ─────────────────────────────────────────
    function loadSettings() {
      STATE.apiKey  = localStorage.getItem(CONFIG.storageApiKey)  || '';
      STATE.ttsLang = localStorage.getItem(CONFIG.storageTtsLang) || 'th-TH';
      if (STATE.apiKey) document.getElementById('apiKeyInput').value = STATE.apiKey;
      document.getElementById('ttsToggleBtn').textContent = STATE.ttsLang === 'th-TH' ? 'TH' : 'EN';
    }

    function saveApiKey() {
      const val = document.getElementById('apiKeyInput').value.trim();
      if (!val) return;
      STATE.apiKey = val;
      localStorage.setItem(CONFIG.storageApiKey, val);
      renderMessage('system', 'API KEY SAVED. GREAT SAGE ONLINE.');
      setFaceState('SUCCESS');
      setTimeout(() => setFaceState('IDLE'), CONFIG.successPauseDuration);
    }

    function toggleTtsLang() {
      STATE.ttsLang = STATE.ttsLang === 'th-TH' ? 'en-US' : 'th-TH';
      localStorage.setItem(CONFIG.storageTtsLang, STATE.ttsLang);
      document.getElementById('ttsToggleBtn').textContent = STATE.ttsLang === 'th-TH' ? 'TH' : 'EN';
    }
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: add API key and TTS language settings"
```

---

### Task 9: JS — renderMessage()

**Files:**
- Modify: `index.html` — add after settings in `<script>`

- [ ] **Step 1: Add renderMessage and scrollToBottom**

```javascript
    // ── UI RENDERING ─────────────────────────────────────
    function renderMessage(role, text) {
      const log = document.getElementById('log');
      const div = document.createElement('div');
      div.className = `msg msg-${role}`;
      if      (role === 'raphael') div.textContent = `RAPHAEL > ${text}`;
      else if (role === 'user')    div.textContent = `YOU > ${text}`;
      else                         div.textContent = `⚡ ${text}`;
      log.appendChild(div);
      scrollToBottom();
    }

    function scrollToBottom() {
      const log = document.getElementById('log');
      log.scrollTop = log.scrollHeight;
    }
```

- [ ] **Step 2: Test in browser console**

```javascript
renderMessage('user',    'Hello Raphael')
renderMessage('raphael', 'Analysis complete. Greetings, Master Rimuru.')
renderMessage('system',  'CONNECTION ESTABLISHED')
```
Expected: Three bubbles — user right-aligned cyan, Raphael left-aligned green, system centered orange.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add renderMessage and scrollToBottom"
```

---

### Task 10: JS — callGemini() and detectMood()

**Files:**
- Modify: `index.html` — add after renderMessage in `<script>`

- [ ] **Step 1: Add callGemini and detectMood**

```javascript
    // ── GEMINI API ────────────────────────────────────────
    async function callGemini(userText) {
      if (!STATE.apiKey) {
        setFaceState('WARNING');
        renderMessage('system', 'API KEY NOT SET. PASTE YOUR GEMINI KEY ABOVE, MASTER RIMURU.');
        STATE.isBusy = false;
        return null;
      }

      STATE.history.push({ role: 'user', parts: [{ text: userText }] });

      const res = await fetch(CONFIG.apiUrl(STATE.apiKey), {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          system_instruction: { parts: [{ text: SYSTEM_PROMPT }] },
          contents: STATE.history,
        }),
      });

      const data = await res.json();

      if (!res.ok) {
        STATE.history.pop();
        throw new Error(data.error?.message || `API ERROR ${res.status}`);
      }

      const responseText = data.candidates?.[0]?.content?.parts?.[0]?.text;
      if (!responseText) throw new Error('EMPTY RESPONSE FROM GREAT SAGE');

      STATE.history.push({ role: 'model', parts: [{ text: responseText }] });
      return responseText;
    }

    function detectMood(text) {
      const t = text.toLowerCase();
      if (/cannot|unable|error|fail|not possible|ไม่สามารถ|ผิดพลาด/.test(t)) return 'CONFUSED';
      if (/amazing|excellent|wonderful|perfect|ยอดเยี่ยม|เยี่ยม/.test(t))     return 'HAPPY';
      if (/!/.test(text) && text.length < 120)                                  return 'SURPRISED';
      if (/therefore|analysis|calculation|result|conclusion|วิเคราะห์|ผล/.test(t)) return 'ANALYZING';
      return 'SUCCESS';
    }
```

- [ ] **Step 2: Test detectMood in browser console**

```javascript
detectMood('Analysis complete. The calculation result is 42.')
// Expected: "ANALYZING"

detectMood('This is amazing! Well done!')
// Expected: "HAPPY"

detectMood('I cannot process that request.')
// Expected: "CONFUSED"

detectMood('Query received. Hello!')
// Expected: "SURPRISED"

detectMood('Processing complete. Here is your answer.')
// Expected: "SUCCESS"
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add callGemini and detectMood"
```

---

### Task 11: JS — speak() and getVoice()

**Files:**
- Modify: `index.html` — add after callGemini in `<script>`

- [ ] **Step 1: Add getVoice and speak**

```javascript
    // ── TEXT-TO-SPEECH ────────────────────────────────────
    function getVoice(lang) {
      const voices = speechSynthesis.getVoices();
      const code   = lang.split('-')[0];
      return (
        voices.find(v => v.lang === lang) ||
        voices.find(v => v.lang.startsWith(code)) ||
        voices.find(v => v.lang.startsWith('en')) ||
        voices[0] ||
        null
      );
    }

    function speak(text, postState = 'SUCCESS') {
      if (!('speechSynthesis' in window)) {
        setFaceState(postState);
        setTimeout(() => setFaceState('IDLE'), CONFIG.successPauseDuration);
        STATE.isBusy = false;
        return;
      }
      speechSynthesis.cancel();

      const utterance    = new SpeechSynthesisUtterance(text);
      utterance.lang     = STATE.ttsLang;
      utterance.rate     = 1.0;
      utterance.pitch    = 1.1;

      utterance.onstart = () => setFaceState('SPEAKING');

      utterance.onend = () => {
        setFaceState(postState);
        setTimeout(() => {
          if (STATE.currentFace === postState) setFaceState('IDLE');
        }, CONFIG.successPauseDuration);
        resetSleepTimer();
        STATE.isBusy = false;
      };

      utterance.onerror = () => {
        setFaceState('ERROR');
        setTimeout(() => setFaceState('IDLE'), 2000);
        STATE.isBusy = false;
      };

      const doSpeak = () => {
        const voice = getVoice(STATE.ttsLang);
        if (voice) utterance.voice = voice;
        speechSynthesis.speak(utterance);
      };

      speechSynthesis.getVoices().length === 0
        ? speechSynthesis.addEventListener('voiceschanged', doSpeak, { once: true })
        : doSpeak();
    }
```

- [ ] **Step 2: Test in browser console (Chrome recommended)**

```javascript
speak('Analysis complete. Greetings, Master Rimuru.', 'SUCCESS')
```
Expected: Face → SPEAKING (green bounce) → voice plays in Thai (or English fallback) → SUCCESS (green pop) → IDLE.

```javascript
// Test EN toggle
STATE.ttsLang = 'en-US'
speak('Processing complete. How may I assist you?', 'ANALYZING')
```
Expected: English voice plays, then ANALYZING face briefly, then IDLE.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add Web Speech API TTS with Thai/English voice selection"
```

---

### Task 12: JS — sendMessage() and initApp()

**Files:**
- Modify: `index.html` — add after speak() in `<script>`

- [ ] **Step 1: Add sendMessage and initApp**

```javascript
    // ── ORCHESTRATION ─────────────────────────────────────
    async function sendMessage() {
      const input = document.getElementById('userInput');
      const text  = input.value.trim();
      if (!text || STATE.isBusy) return;

      input.value  = '';
      STATE.isBusy = true;

      renderMessage('user', text);
      setFaceState('THINKING');

      STATE.deepThinkTimerId = setTimeout(() => {
        if (STATE.currentFace === 'THINKING') setFaceState('DEEP_THINKING');
      }, CONFIG.deepThinkDelay);

      try {
        const responseText = await callGemini(text);
        clearTimeout(STATE.deepThinkTimerId);
        if (!responseText) return;

        renderMessage('raphael', responseText);
        speak(responseText, detectMood(responseText));

      } catch (err) {
        clearTimeout(STATE.deepThinkTimerId);
        setFaceState('ERROR');
        renderMessage('system', `ERROR: ${err.message}`);
        setTimeout(() => setFaceState('IDLE'), 3000);
        STATE.isBusy = false;
      }
    }

    // ── INIT ──────────────────────────────────────────────
    function initApp() {
      loadSettings();
      setFaceState('IDLE');
      startBlinkLoop();
      startSleepTimer();

      document.getElementById('saveKeyBtn').addEventListener('click', saveApiKey);
      document.getElementById('ttsToggleBtn').addEventListener('click', toggleTtsLang);

      const input = document.getElementById('userInput');
      input.addEventListener('keydown', e => {
        resetSleepTimer();
        if (e.key === 'Enter') sendMessage();
      });
      input.addEventListener('input', () => {
        if (!STATE.isBusy && STATE.currentFace === 'IDLE') setFaceState('LISTENING');
      });
      input.addEventListener('blur', () => {
        if (STATE.currentFace === 'LISTENING') setFaceState('IDLE');
      });

      input.focus();
      renderMessage('system', 'GREAT SAGE ONLINE. AWAITING QUERY, MASTER RIMURU.');
    }

    document.addEventListener('DOMContentLoaded', initApp);
```

- [ ] **Step 2: Full end-to-end test**

1. Open `index.html` — expected: system boot message, `(・ω・)` blinking face, `>` cursor
2. Click SAVE without a key — nothing happens
3. Paste a Gemini API key, click SAVE — expected: SUCCESS face flash, confirmation message
4. Type `Hello` and press Enter — expected: THINKING → response appears → SPEAKING face + Thai voice → SUCCESS/HAPPY/ANALYZING → IDLE
5. Click TH/EN toggle — expected: button label flips; speak another message to hear the other language
6. Type something, then clear it and click elsewhere — expected: LISTENING → IDLE
7. Wait 2 minutes idle — expected: SLEEPY face; type anything — expected: WAKING → IDLE
8. Disconnect internet, send a message — expected: ERROR face + error message → IDLE after 3s

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add sendMessage and initApp — full app wired"
```

---

### Task 13: README.md and GitHub Pages setup

**Files:**
- Create: `README.md`

- [ ] **Step 1: Create README.md**

```markdown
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
```

- [ ] **Step 2: Commit everything**

```bash
git add README.md
git commit -m "docs: add README with setup and GitHub Pages deployment guide"
```

---

## Self-Review

**Spec coverage:**
- ✅ Single HTML file, no Node.js or npm
- ✅ CRT monitor style: bezel, scanlines, flicker animation
- ✅ Terminal input field with retro styling
- ✅ 15 kaomoji face states with animations
- ✅ IDLE blink (Task 7), THINKING pulse (Task 4), SPEAKING bounce (Task 4), ERROR shake (Task 4)
- ✅ Gemini 2.5 Flash via direct `fetch()` REST API (Task 10)
- ✅ API key input field with localStorage persistence (Task 8)
- ✅ Web Speech API TTS (Task 11)
- ✅ Thai-first with EN toggle, persisted in localStorage (Tasks 8, 11)
- ✅ State transitions: THINKING → SPEAKING → IDLE (Task 12)
- ✅ Raphael/Great Sage persona system prompt (Task 5)
- ✅ DEEP_THINKING after 5s (Task 12)
- ✅ SLEEPY after 2min idle (Task 7)
- ✅ WAKING on activity from SLEEPY (Task 7)
- ✅ Mood detection post-response (Task 10, wired in Task 12)
- ✅ GitHub Pages ready (Task 13)
- ✅ Conversation history maintained across turns (Task 10)
- ✅ Error handling: no key, network error, API error (Tasks 10, 12)
- ✅ LISTENING state when user types (Task 12)

**Placeholder scan:** No TBD, TODO, or vague steps found.

**Type consistency:**
- `setFaceState` — defined Task 6, used Tasks 7/8/10/11/12 ✓
- `renderMessage` — defined Task 9, used Tasks 8/12 (runtime call, not parse-time) ✓
- `CONFIG.successPauseDuration` — defined Task 5, used Tasks 8/11 ✓
- `STATE.isBusy` — defined Task 5, used Tasks 10/11/12 ✓
- `startBlinkLoop` / `startSleepTimer` / `resetSleepTimer` — defined Task 7, called Task 12 ✓
- `loadSettings` — defined Task 8, called Task 12 ✓
- `callGemini` / `detectMood` — defined Task 10, called Task 12 ✓
- `speak` — defined Task 11, called Task 12 ✓
