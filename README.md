# J.A.R.V.I.S. — Voice AI Assistant in the Browser

A voice assistant you talk to like the AI butler from the films. You speak, it understands, thinks with a free AI model and talks back. It can also open websites, search, play YouTube, set timers and remember facts about you.

It costs nothing to run: the AI brain uses a **free Groq API key** and the voice uses the browser's built-in speech. An ElevenLabs voice is optional.

![Jarvis screenshot](screenshot.png)

---

## Features

| | |
|---|---|
| 🎙️ **Voice input** | Click the mic, press **Space**, or turn on **Wake word** and just say *"Jarvis, …"* |
| 🧠 **AI brain** | Groq (free). If one model hits its free limit, Jarvis switches to the next one automatically (5 models) |
| 🔊 **Voice output** | Free browser voice (picks the best British voice it can find) or ElevenLabs |
| 🖐️ **Actions** | Opens websites, Google searches, YouTube, timers, all by voice. The AI can trigger these too |
| 💾 **Memory** | *"Remember that my exam is on Monday"* — saved and used in every future answer |
| ⚡ **Instant commands** | Time, date, timers, "open YouTube" etc. are answered without using the AI, which saves your free quota |
| 🖥️ **Orbital Command HUD** | Sci-fi dashboard (design concept made with ChatGPT, layout rebuilt to fit any laptop screen). Almost every panel shows live data: AI response time graph, which of the 5 AI models are online, words spoken, frame rate, browser memory, network speed, battery, time zone, day cycle, timers, memory and an activity trace of when Jarvis listened / thought / spoke. Satellites orbit the radar with live labels |

---

## Setup (about 5 minutes)

### 1. Get a free Groq API key
1. Go to **https://console.groq.com/keys** and sign up (Google sign-in works, no card needed).
2. Click **Create API Key**, give it a name, and copy the key (it starts with `gsk_`).

### 2. Run Jarvis with Live Server
The microphone works best when the page is served from `http://127.0.0.1`, not opened as a file.

1. Put `index.html`, `style.css` and `script.js` in one folder (for example `jarvis`).
2. Open that folder in **VS Code**.
3. Install the **Live Server** extension (by Ritwick Dey) from the Extensions tab.
4. Right-click `index.html` → **Open with Live Server**. It opens in your browser.

> No VS Code? In a terminal inside the folder, run `python -m http.server 8000` and open http://127.0.0.1:8000

### 3. Activate
1. Use **Chrome** or **Edge** (Firefox and Brave don't support the speech recognition it uses).
2. Click **Activate**, then paste your Groq key into **Settings** and press **Save**.
3. Click the mic (or press **Space**), allow microphone access, and say *"Hello Jarvis"*.

### 4. (Optional) a more human voice with ElevenLabs
1. Sign up at **https://elevenlabs.io** → profile → **API Keys** → create a key.
2. Paste it into **Settings → ElevenLabs API key**. The default voice ID is a British voice; you can paste any voice ID from the ElevenLabs Voice Library.
3. The free plan gives **10,000 credits a month (roughly 10–20 minutes of speech)**, for non-commercial use only. When it runs out, Jarvis automatically falls back to the free browser voice.

> 💡 **Free upgrade:** in **Microsoft Edge**, Settings → Browser voice lists *"Microsoft Ryan Online (Natural)"* and other natural voices. They sound far better than the default and cost nothing.

---

## Things to say

| Say | What happens |
|---|---|
| "What time is it?" / "What's the date?" | Instant answer |
| "Open YouTube" / "Open github.com" | Opens it in a new tab |
| "Play lo-fi study music on YouTube" | YouTube search for it |
| "Search for the speed of light" | Google search |
| "Set a timer for 25 minutes" / "Remind me in 10 minutes to drink water" | Countdown + alarm + spoken alert |
| "Remember that my maths exam is on 15 January" | Saved to long-term memory |
| "What do you remember?" | Lists saved facts |
| "Clear the chat" / "Forget everything" | Resets conversation / memory |
| "Mute" / "Unmute" | Text-only replies on/off |
| "Stop" (or **Esc**) | Interrupts Jarvis |
| Anything else | Answered by the AI ("Explain photosynthesis simply", "Tell me a joke", "Quiz me on the periodic table") |

**Wake word mode:** click **Wake word**, then say *"Jarvis, open YouTube"* without touching anything. Say just *"Jarvis"*, wait for the beep, then give the command.

**Pop-ups:** the first time Jarvis opens a site by voice, Chrome may block it. Click the blocked-pop-up icon in the address bar → **Always allow**. Jarvis also puts a clickable link in the log.

---

## How it works

```
 You speak
    │
    ▼
 Web Speech API (browser) ──► text
    │
    ▼
 Built-in command?  ── yes ──► do it instantly (time, timer, open site…)
    │ no
    ▼
 Groq API  (llama-3.3-70b → gpt-oss-120b → gpt-oss-20b → qwen3.8-27b → llama-3.1-8b)
    │        ▲ if a model returns "429 rate limit", it is paused and the next one is tried
    ▼
 Reply + optional action tags like  [[OPEN: https://…]]  [[TIMER: 300 | pasta]]
    │
    ├──► actions run (open tab, start timer, save memory)
    ▼
 ElevenLabs or browser voice ──► you hear the answer
```

The AI is given a **system prompt** with Jarvis's personality, the current date and time, your saved memories, and a list of **action tags** it may use. The app reads those tags out of the reply and carries them out. That is what makes it an *agent* rather than just a chatbot.

### Files
| File | What's in it |
|---|---|
| `index.html` | Page layout: HUD, panels, controls, settings |
| `style.css` | The sci-fi look and the animations for each state |
| `script.js` | Everything else: speech in/out, Groq calls with model fallback, commands, timers, memory |

To change the personality, edit `systemPrompt()` in `script.js`. To add quick-open sites, add to `SITES`. To add a new spoken command, add a pattern to `localCommand()`.

---

## Free limits (checked December 2026)

- **Groq:** the free tier is limited per model. Groq is reported to be cutting it on **14 December 2026** to about **100 requests a day and 10 a minute per model**. Because Jarvis rotates across 5 models, that is still roughly 500 AI replies a day, and the instant commands use none. Your exact limits are at https://console.groq.com/settings/limits
- **ElevenLabs:** 10,000 credits a month on the free plan, non-commercial, attribution required if you publish audio.
- **Browser voice and speech recognition:** free.

If you hit a limit, Jarvis tells you when it can think again; the "AI calls today" counter on the left shows your usage.

---

## Privacy and GitHub

- Your API keys are stored **only in your browser's local storage**, not in the code, so you can push this folder to GitHub safely. Never paste a key directly into `script.js`.
- Your conversation is sent to Groq to generate answers. In Chrome and Edge, speech recognition sends your audio to the browser maker's speech service to turn it into text.
- Memory and chat history stay in your browser. Use **Settings → Data** to clear them.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "Microphone access is blocked" | Click the 🔒/🎙️ icon left of the address bar → allow microphone → reload. Use Live Server, not double-click |
| Mic button does nothing / "network" error | Use Chrome or Edge with internet on. Brave and Firefox don't support it |
| "Groq API key was rejected" | Re-copy the key from console.groq.com/keys into Settings |
| "All my free AI models are at their limit" | Wait until the time Jarvis says; instant commands still work |
| Robotic voice | Settings → Browser voice → try others (Edge's "Online (Natural)" voices are best) |
| Jarvis hears itself in wake-word mode | Use headphones, or turn the volume down |
| Sites don't open | Allow pop-ups for 127.0.0.1 (see above) |

---

## Ideas to extend it

- **Study mode:** "Quiz me on O Level Physics" with scoring saved to memory
- **Weather:** call the free Open-Meteo API for "What's the weather in Sukkur?"
- **Pomodoro:** "Start a study session" → 25 min focus / 5 min break cycles
- **Desktop control:** a Python version (with `speech_recognition` + `pyttsx3`) that can open apps on your PC
- **Install as an app:** add a `manifest.json` so it installs like a desktop app (PWA)
