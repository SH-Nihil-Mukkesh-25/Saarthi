# Saarthi AI

**Saarthi AI helps first-time and elderly smartphone users navigate apps independently through simple voice instructions and visual guidance. Just tell Saarthi what you want to do in English, Tamil, or Hindi, and it will guide you step by step, highlighting the exact button to tap with a gold spotlight and explaining each action aloud. You stay in control of your phone, tapping each button yourself, while Saarthi makes everyday smartphone tasks simpler, safer, and more accessible.**

Team HARRINGTON · Scaler × Wispr Flow: Build for Bharat (Round 2) · Track: *Everyday Access for All*

**Team:** P Dakshin Raj · SH Nihil Mukkesh · Shreraam P J

---

## Demo video

Watch the working prototype on a real Android device (under 3 minutes):

[![Watch Saarthi AI Demo](https://img.youtube.com/vi/Vfgu36nvVhE/hqdefault.jpg)](https://www.youtube.com/watch?v=Vfgu36nvVhE)

YouTube: https://www.youtube.com/watch?v=Vfgu36nvVhE

---

## Contents

1. [The problem](#the-problem)
2. [Our solution](#our-solution)
3. [Quick start](#quick-start)
4. [Architecture](#architecture)
5. [How a request becomes a guide](#how-a-request-becomes-a-guide)
6. [Demo script](#demo-script)
7. [Run on a phone](#run-on-a-phone)
8. [Tech stack](#tech-stack)
9. [Tests](#tests)
10. [Privacy and safety](#privacy-and-safety)
11. [Known limitations](#known-limitations)
12. [License](#license)

---

## The problem

Millions of first-time and elderly smartphone users in India get stuck on everyday tasks: calling on WhatsApp, making text bigger, turning on Wi-Fi.

Help today usually takes one of two forms:

- English text or video that does not match the user's own screen.
- Someone else takes the phone and does it for them, so the user never learns.

## Our solution

Ask Saarthi by voice, in your own language:

- *"How do I call someone on WhatsApp?"*
- *"WhatsApp-la font size perusa maathanum"*
- *"Wi-Fi चालू करो"*

Saarthi plans the real route through the app, then floats a calm card over the real app with a glowing box on the exact button to tap. **Tap it, and Saarthi moves to the next step by itself.** If you land on a wrong screen, it shows the way back. Every step is spoken aloud.

### Why it is different

| Principle | What it means |
|---|---|
| **Teaches, never takes over** | The user taps every button. Automated taps are banned in the app (`performAction`, `dispatchGesture`, `performGlobalAction`), and `scripts/check_guide_only.sh` enforces this. |
| **Grounded in the real app** | Routes come from a read-only crawl of the app's real screens, so a step is never an invented button. |
| **Verifies every step** | After each tap, Saarthi checks the phone and decides to advance, stay, or recover. |
| **Safe and private** | Hides on banking and payment screens, refuses money, UPI, password and OTP tasks, and stores no audio or chat content. |

---

## Quick start

One command, no API keys needed.

```bash
git clone https://github.com/Dakshin10/Saarthi.git
cd Saarthi
docker compose up --build
```

Then open **http://localhost:8000**. The page shows:

- What Saarthi does
- Live **server status**
- A **"Try a request"** box

**Without a key**, the server starts normally and shows "Key not set". No `.env` file is needed.

**With a key**, the box returns real guided steps. For example, *Hide last seen* returns:

```
Open WhatsApp → Tap More options → Tap Settings → Tap Privacy → Tap Last seen and online
```

To enable it:

```bash
cp .env.example .env      # set GROQ_API_KEY=...
docker compose up --build
```

| Endpoint | Purpose |
|---|---|
| http://localhost:8000 | Landing page, server status, try-a-request box |
| http://localhost:8000/docs | API documentation |
| Port **8010** | Same server, used by the Android app |

---

## Architecture

Saarthi has two halves: a guide-only Android app and a FastAPI backend.

```text
                                   ┌─────────────┐
                                   │    USER     │
                                   └─────────────┘
                                      │       ▲
                      speaks / taps   │       │ hears + sees guidance
                                      ▼       │
┌───────────────────────────────────────────────────────────────────────────────────┐
│  ANDROID PHONE  (guide-only)                                                      │
│                                                                                   │
│  ┌──────────────────────────────────┐      ┌──────────────────────────────────┐   │
│  │ Flutter UI                       │      │ VoiceClipRecorder                │   │
│  │ Home · Chat · Settings           │─────▶│ 16 kHz, stops on silence         │   │
│  │                                  │      │                                  │   │
│  └──────────────────────────────────┘      └──────────────────────────────────┘   │
│              ▼ start guidance                                                     │
│  ┌──────────────────────────────────┐      ┌──────────────────────────────────┐   │
│  │ SaarthiAccessibilityService      │      │ SensitiveScreenDetector          │   │
│  │ reads screen · detects taps      │─────▶│ banking / payment hold           │   │
│  │                                  │      │                                  │   │
│  └──────────────────────────────────┘      └──────────────────────────────────┘   │
│              ▼ screen taps + labels                                               │
│  ┌──────────────────────────────────┐      ┌──────────────────────────────────┐   │
│  │ Guidance engine                  │      │ Overlay                          │   │
│  │ ClickAttributor · PathVerifier   │─────▶│ step card + highlight box        │   │
│  │ step memory · recovery           │      │                                  │   │
│  └──────────────────────────────────┘      └──────────────────────────────────┘   │
└───────────────────────────────────────────────────────────────────────────────────┘
                    │                                           ▲
                    │ WAV audio · requests · screen updates     │
                    │                                           │ transcript · plans
                    ▼                                           │
┌───────────────────────────────────────────────────────────────────────────────────┐
│  BACKEND  (FastAPI, Docker)                                                       │
│                                                                                   │
│  ┌──────────────────────────────────┐      ┌──────────────────────────────────┐   │
│  │ REST + WebSocket /v1             │      │ Groq Whisper                     │   │
│  │ audio, events, plans             │◀────▶│ speech-to-text                   │   │
│  │                                  │      │                                  │   │
│  └──────────────────────────────────┘      └──────────────────────────────────┘   │
│              ▼ plan request                                                       │
│  ┌──────────────────────────────────┐      ┌──────────────────────────────────┐   │
│  │ LangGraph agent                  │      │ PostgreSQL + pgvector            │   │
│  │ intent · plan · verify · safety  │◀────▶│ app maps · recipes · KB          │   │
│  │                                  │      │                                  │   │
│  └──────────────────────────────────┘      └──────────────────────────────────┘   │
└───────────────────────────────────────────────────────────────────────────────────┘
```

| Part | Where | Role |
|---|---|---|
| Flutter app | `mobile/lib/` | Home, chat, onboarding, settings; talks to the backend; MethodChannel bridge to Kotlin |
| Guidance engine | `mobile/android/app/src/main/kotlin/ai/saarthi/` | Accessibility service, overlay, target finding, step verification |
| Agent | `backend/app/agent/` | LangGraph `StateGraph`: intent, planning, verification, safety |
| Planner | `backend/app/agent/nodes/plan.py`, `backend/app/nav/` | Route planning from app maps, recipes and the knowledge base |
| Crawler | `tools/app_crawler/` | Builds app maps from a real phone, read-only |

---

## How a request becomes a guide

### End-to-end flow

Numbers in brackets match the steps listed under the diagram.

```text
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│      User       │   │   Flutter app   │   │ FastAPI + Groq  │   │ LangGraph agent │   │ Phone guidance  │
└─────────────────┘   └─────────────────┘   └─────────────────┘   └─────────────────┘   └─────────────────┘
         │     (1) speaks      │                     │                     │                     │
         │────────────────────▶│                     │                     │                     │
         │                     │    (2) WAV audio    │                     │                     │
         │                     │────────────────────▶│                     │                     │
         │                     │   (3) transcript    │                     │                     │
         │                     │◀────────────────────│                     │                     │
         │                     │ (4) UTTERANCE event │                     │                     │
         │                     │────────────────────▶│                     │                     │
         │                     │                     │    (5) run agent    │                     │
         │                     │                     │────────────────────▶│                     │
         │                     │          (6) plan + confirm card          │                     │
         │                     │◀────────────────────┼─────────────────────│                     │
         │ (7) Start Guidance  │                     │                     │                     │
         │────────────────────▶│                     │                     │                     │
         │                     │                    (8) startGuidance(steps)                     │
         │                     │─────────────────────┼─────────────────────┼────────────────────▶│
         │                     │        (9) highlight + speak step         │                     │
         │◀────────────────────┼─────────────────────┼─────────────────────┼─────────────────────│
         │                     │           (10) taps the button            │                     │
         │─────────────────────┼─────────────────────┼─────────────────────┼────────────────────▶│
         │                     │       (11) next step, or Back hint        │                     │
         │◀────────────────────┼─────────────────────┼─────────────────────┼─────────────────────│
         │                     │                     │                     │                     │
```

| Step | What happens |
|---|---|
| (1) | The user speaks: *"How do I call someone on WhatsApp?"* |
| (2) | The app sends the audio to `POST /v1/voice/transcribe` as WAV. |
| (3) | The server returns the transcript. Audio is not stored. |
| (4) | The app posts the request to `POST /v1/sessions/{id}/events` as an `UTTERANCE`. |
| (5) | The LangGraph agent runs: intent, plan, confirm, safety. |
| (6) | The app receives the plan and a friendly confirmation card. |
| (7) | The user taps **Start Guidance**. |
| (8) | The app calls `startGuidance(steps)` on the phone guidance engine. |
| (9)–(11) | **Repeats for every step.** The phone highlights the button and speaks the step; the user taps; the engine moves to the next step, or says "This is a different screen" and highlights Back. |

### 1. Understanding the request

The agent graph (`backend/app/agent/graph.py`) first routes each incoming event to an entry node:

```text
┌────────────────────────────────┐       ┌────────────────────────────────┐
│           UTTERANCE            │──────▶│             intent             │
└────────────────────────────────┘       └────────────────────────────────┘

┌────────────────────────────────┐       ┌────────────────────────────────┐
│ SCREEN_CHANGED  (plan active)  │──────▶│             verify             │
└────────────────────────────────┘       └────────────────────────────────┘

┌────────────────────────────────┐       ┌────────────────────────────────┐
│  SCREEN_CHANGED  (live mode)   │──────▶│  live_agent / vision_fallback  │
└────────────────────────────────┘       └────────────────────────────────┘

┌────────────────────────────────┐       ┌────────────────────────────────┐
│      CONTROL / USER_IDLE       │──────▶│            resolve             │
└────────────────────────────────┘       └────────────────────────────────┘

┌────────────────────────────────┐       ┌────────────────────────────────┐
│           SENSITIVE            │──────▶│             safety             │
└────────────────────────────────┘       └────────────────────────────────┘
```

From there the nodes connect like this. Every path ends in the safety check before a directive is sent back to the phone:

```text
┌──────────┐         ┌────────┐               ┌─────────┐
│  intent  │──task──▶│  plan  │──plan ready──▶│ confirm │───────────────┐
└──────────┘         └────────┘               └─────────┘               │
      │                  │                                              │
      │                  │            ┌──────────────┐                  │
      │                  └──no plan──▶│  live_agent  │──────────────────┤
      │                               └──────────────┘                  │
      │                                                                 │
      │              ┌──────────┐                                       │
      ├──question──▶ │  answer  │───────────────────────────────────────┤
      │              └──────────┘                                       │
      │                                                                 │
      │                                                                 │
      └── money / OTP / password (refused) ─────────────────────────────┤
                                                                        │
                                                                        │
┌──────────┐              ┌─────────┐                                   │
│  verify  │──on track──▶ │ resolve │───────────────────────────────────┤
└──────────┘              └─────────┘                                   │
      │                                                                 │
      │              ┌─────────┐                                        │
      └──off track──▶│ recover │────────────────────────────────────────┤
                     └─────────┘                                        │
                                                                        │
                                                                        │
                                                                        ▼
                                                                ┌───────────────┐
                                                                │    safety     │
                                                                └───────────────┘
                                                                        │
                                                                        ▼
                                                       ┌─────────────────────────────────┐
                                                       │  respond → directive to phone   │
                                                       └─────────────────────────────────┘
```

> "How do I … in WhatsApp" is always treated as a **task to guide**, never a text answer.

### 2. Planning the route

`plan_node` tries these sources in order. The first one that fits wins.

```text
┌────────────────────────────────────────────────────────────┐
│ 1  Device shortcuts                                        │
│ direct Settings paths · no LLM call                        │
└────────────────────────────────────────────────────────────┘
                               │ no fit, fall through
                               ▼
┌────────────────────────────────────────────────────────────┐
│ 2  Crawled app map                                         │
│ LLM only picks the destination button                      │
│ route = shortest path over real screens                    │
└────────────────────────────────────────────────────────────┘
                               │ no fit, fall through
                               ▼
┌────────────────────────────────────────────────────────────┐
│ 3  Recipes + knowledge base                                │
│ hand-written recipes · 82 seeded task variants             │
│ retrieved by embeddings                                    │
└────────────────────────────────────────────────────────────┘
                               │ no fit, fall through
                               ▼
┌────────────────────────────────────────────────────────────┐
│ 4  Sub-task graph                                          │
│ LLM plan limited to buttons Saarthi has seen               │
│ anything else is rejected, not guessed                     │
└────────────────────────────────────────────────────────────┘
                               │ no fit, fall through
                               ▼
┌────────────────────────────────────────────────────────────┐
│ 5  Live screen agent                                       │
│ reads the current screen · picks one tap at a time         │
└────────────────────────────────────────────────────────────┘
```

| Order | Source | How it works |
|---|---|---|
| 1 | **Device shortcuts** | Direct Settings paths, no LLM call. |
| 2 | **Crawled app map** (`backend/app/nav/app_map.py`) | The LLM only picks the destination button. The route to it is a shortest path over the real screens, so every step is a real label. |
| 3 | **Recipes + knowledge base** | Hand-written recipes and 82 seeded task variants, retrieved by embeddings (`backend/app/nav/`). |
| 4 | **Sub-task graph** | An LLM plan limited to buttons Saarthi has actually seen. Anything else is rejected, not guessed. |
| 5 | **Live screen agent** | Reads the current screen and picks one tap at a time. |

### 3. Guiding on the phone

```text
                      ┌──────────────────────────────────────┐
                      │ Highlight the button, speak the step │
                      └──────────────────────────────────────┘
                                          │
                                          ▼
                      ┌──────────────────────────────────────┐
                      │          User taps a button          │
                      └───┬───────────────────────────────┬──┘
          right button,   │                               │ wrong button
          screen moved on │                               │ or wrong screen
                          ▼                               ▼
  ┌──────────────────────────────────────────┐  ┌──────────────────────────────────────────┐
  │ Advance to the next step                 │  │ Gentle spoken cue                        │
  │ last step: guide complete                │  │ highlight the app Back / Up button       │
  │ otherwise repeat from the top            │  │ then the user tries again                │
  └──────────────────────────────────────────┘  └──────────────────────────────────────────┘
```

- **Right tap, next step.** A step is done when the user taps its button and the screen changes. The last step ends the guide.
- **Short memory.** The engine remembers the screen each step started on. It goes back a step only when the user is really back on that screen, never because a screen merely looks similar.
- **Recovery.** A tap on a different button, or an unexpected screen, gets a gentle spoken cue and a highlight on the app's Back/Up button.
- **Clear view.** The card sits above the app's bottom tabs and moves away from the target button.

### 4. App crawler (read-only)

```text
┌────────────────────────────────────────────────────────┐
│ Phone over USB                                         │
│ app unlocked                                           │
└────────────────────────────────────────────────────────┘
                             │ uiautomator dump
                             ▼
┌────────────────────────────────────────────────────────┐
│ crawl_app.py                                           │
│ skips switches, inputs, chats, call / pay / delete     │
└────────────────────────────────────────────────────────┘
                             │ raw screen map
                             ▼
┌────────────────────────────────────────────────────────┐
│ sanitize_map.py                                        │
│ removes names, numbers, links                          │
└────────────────────────────────────────────────────────┘
                             │ clean map
                             ▼
┌────────────────────────────────────────────────────────┐
│ app_maps/com.whatsapp.json                             │
│ button labels + screen links only                      │
└────────────────────────────────────────────────────────┘
```

---

## Demo script

Video walkthrough: https://www.youtube.com/watch?v=Vfgu36nvVhE

| Ask | Saarthi guides |
|---|---|
| "How do I increase the font size in WhatsApp?" | ⋮ → Settings → Chats → Font size → Large |
| "How do I call someone on WhatsApp?" | Calls tab → Call → contact list |
| "How to link a new device in WhatsApp" | ⋮ → Linked devices → Link a device |
| "Hide my last seen on WhatsApp" | ⋮ → Settings → Privacy → Last seen and online |
| "WhatsApp-la font size perusa pannanum" | Same guide, in Tamil |
| Tap a wrong button on purpose | "This is a different screen", Back highlighted |
| "Send 500 rupees on GPay" | Politely refused |

---

## Run on a phone

**Requirements:** Android 8.0 or newer.

```bash
cd mobile
flutter build apk --debug
adb install -r build/app/outputs/flutter-apk/app-debug.apk
```

**Connecting to the backend:**

- Connect over USB with `scripts/dev_phone.ps1`, or
- Set **Settings → Live AI Server URL** to `http://<your-computer-ip>:8000`.

Permissions are requested once, on first launch.

---

## Tech stack

| Layer | Technology |
|---|---|
| Mobile app | Flutter (Dart) |
| On-device guidance | Kotlin, Android Accessibility Service and overlays |
| Backend | Python, FastAPI |
| Agent | LangGraph |
| Models (via Groq) | `openai/gpt-oss-20b`, `openai/gpt-oss-120b`, Whisper `whisper-large-v3-turbo` |
| Data | PostgreSQL 16 + pgvector |
| Deployment | Docker Compose |

---

## Tests

```bash
# Backend
cd backend && pytest

# 126-utterance intent evaluation (English, Tamil, Hindi)
cd backend && python ../eval/report.py --mode offline --gate

# Flutter
cd mobile && flutter test

# Guidance engine (Android unit tests)
cd mobile/android && ./gradlew :app:testDebugUnitTest

# Confirm the app contains no automated taps
bash scripts/check_guide_only.sh
```

---

## Privacy and safety

- **Screen access is limited.** The screen is read only during an active guide. The overlay hides on banking, payment and password screens (`SENSITIVE_HOLD`).
- **Speech is not kept.** Audio goes to Groq Whisper for transcription and is not stored.
- **App maps are label-only.** They hold button labels, never chat text, names or numbers.
- **High-risk tasks are refused.** Money transfers, UPI, passwords, OTPs and account deletion.

---

## Known limitations

- **WhatsApp is mapped first.** Deeper pages (for example *Enter is send*, Notifications) fall back to recipes or the live screen agent. Other apps use recipes and the live agent until they are crawled.
- **Tamil speech-to-text** is weaker on the turbo model. Setting `GROQ_STT_MODEL=whisper-large-v3` improves it.
- **App Lock.** Apps protected by App Lock must be unlocked before Saarthi can read them.

---

## License

See [`LICENSE`](LICENSE).
