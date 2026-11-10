# KrushiVoice AI 🌾🎙️

Welcome to the official repository of **KrushiVoice AI**, a production-ready, Full-Stack Marathi Voice Assistant built for Indian farmers. This project was developed as a team entry for **The Great Indian AI Internship Challenge by Gnani AI**.

## 🌐 Live Demonstration
* **Live Frontend Web App:** https://netlify.app
* **Live Backend API Documentation:** https://onrender.com

---

## 🚀 Project Overview & Vision
In India, many farmers face barriers when interacting with textual web interfaces or navigating complex applications due to language constraints. **KrushiVoice AI** bridges this gap by offering a fully voice-driven interface operating natively in the **Marathi language**. Farmers can seamlessly touch a single button, ask their agricultural queries aloud, and receive real-time voice and text guidance on crops, weather, pest control, and soil management.

---

## 🛠️ The Tech Stack
Our architecture balances lightning-fast frontend interactivity with scalable automated backend reasoning:

### 💻 Frontend Architecture
- **Framework:** React.js (bundled with Vite for high-performance builds)
- **Styling:** Tailwind CSS (Modern, fully responsive dark-mode layout)
- **State Management & Audio Capture:** HTML5 MediaRecorder API capturing raw audio streams natively
- **API Client:** Axios for multi-part form data uploads and audio stream binary handling

### ⚙️ Backend Architecture (Built by Pranav)
- **Framework:** FastAPI / Python
- **AI Audio Pipeline:** Integrated with Gnani AI API infrastructure
  - **Speech-to-Text (STT):** Processing audio blobs into precise Marathi text transcripts
  - **Reasoning Model:** Processing agricultural prompt queries
  - **Text-to-Speech (TTS):** Generating high-quality Marathi audio playback arrays

---

## 🔄 Core Workflow Pipeline
1. **Voice Input:** The farmer clicks the central mic button, trigger-activating audio recording.
2. **Transcription:** The raw audio chunk is transmitted securely via HTTP FormData to `/api/voice/transcribe`.
3. **AI Inference:** The resulting text transcript is piped into the reasoning endpoint `/api/advice` to fetch tailored agricultural solutions.
4. **Voice Output:** The Marathi response text is instantly processed through `/api/voice/speak`, returning a binary stream that auto-plays audio directly to the farmer.
5. **Interactive Feedback:** Farmers can save or rate their experience via the integrated star-rating module pushing to `/api/feedback`.

---

## 👥 The Team
- **Frontend Developer:** Pranjal Gurav (React.js, Tailwind CSS, Media Storage)
- **Backend Engineer:** Pranav Kashid (API Design, Pipeline Orchestration)

Developed with passion to empower rural ecosystems using cutting-edge Voice AI tech! 🚜✨


