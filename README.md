# BolGujju (બોલગુજ્જુ) — Offline Gujarati to English & Hindi AI Tutor

![BolGujju Feature Graphic](./feature-graphic-1024x500.png)

**BolGujju (બોલગુજ્જુ)** is a privacy-first, offline-capable mobile language learning app published by **dgneura** (`com.bolgujju.app`) that helps Gujarati speakers master **Spoken English & Hindi** step-by-step from Level 1 basics to confident real-world conversations.

- **Privacy Policy (Live HTTPS for Google Play Console):** https://dgneura.github.io/bolgujju/privacy-policy.html
- **Project Website:** https://dgneura.github.io/bolgujju/
- **On-Device AI Tutor Model (Hugging Face):** https://huggingface.co/dgneura/bolgujju-gemma3-tutor-gguf

---

## Key Features

### 1. Offline AI Guru (ઇન્ટરનેટ વગર AI ગુરુ)
- Runs directly on-device via **`llama.rn`** (`v0.9.7`) using our fine-tuned trilingual **`google/gemma-3-1b-it`** quantized **`Q4_K_M`** model (`bolgujju-gemma3-q4_k_m.gguf`, `768.7 MB`).
- Uses Gemma-3's SentencePiece tokenizer (`3.2x` denser Gujarati script representation) for accurate Unicode Gujarati explanations, phonetic English pronunciation in Gujarati script, English sentence grammar correction, and clean Devanagari Hindi translations.
- Chat history stays saved offline in local device storage (`AsyncStorage`).

### 2. Duolingo-Style Animated Video Call Practice
- Face-to-face simulated English roleplay calls (**Shopkeeper / દુકાનદાર**, **Home Tour**, **Doctor**, **Office Interview**, **Bank & UPI**, **Travel**).
- Features animated lip-syncing avatar, audio waveform bars, live Gujarati `CC` subtitle toggle, phonetic pronunciation hints, and automatic progression to new AI-generated calls.

### 3. Progressive Non-Repeating Curriculum
- Multi-stage learning path covering greetings, family & hospitality, shopping & UPI, travel & hospital dialogues, tenses, modals, prepositions (`since` vs. `for`, `between` vs. `among`), homonyms, and spelling challenges.
- Built-in adaptive AI assessments evaluate weak topics and unlock personalized practice tests (`+40 XP`).

### 4. Speak Practice (બોલો) & Trilingual Lessons
- Dedicated speaking practice screen with slow/normal speech playback and microphone exercises.
- Interactive word-ordering sentence builders and bilingual English + Hindi cards for every lesson.

---

## Screenshots

| Home & Offline AI Ready | Learning Path + Video Call | Offline AI Guru Chat | Live Animated Video Call |
|---|---|---|---|
| ![Home](./screenshots/01-home-ai-ready.png) | ![Path](./screenshots/02-learning-path.png) | ![AI Guru](./screenshots/03-ai-guru-chat.png) | ![Video Call](./screenshots/04-video-call-live.png) |

| Speak Practice (`બોલો`) | Trilingual Lesson | Profile & Badges |
|---|---|---|
| ![Speak](./screenshots/05-speak-practice.png) | ![Lesson](./screenshots/06-trilingual-lesson.png) | ![Profile](./screenshots/07-profile-badges.png) |

---

## Privacy Summary
BolGujju requires **no account login**, displays **no ads**, and stores all user progress, XP, streaks, and AI Guru chats locally on your device. See the full [Privacy Policy](https://dgneura.github.io/bolgujju/privacy-policy.html).

---

**Publisher:** `dgneura` • **Package ID:** `com.bolgujju.app` • **Version:** `2.2.1`
