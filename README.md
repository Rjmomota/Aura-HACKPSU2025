# 🌟 Aura: AI Public Speaking Coach

**HackPSU 2025 Submission – by The HackStreet Boys**

Aura is an **AI-powered public speaking coach** that helps users build confidence, improve delivery, and master stage presence.  
It gives **real-time feedback** on posture, gestures, voice clarity, and eye contact — using your **camera, microphone, and AI models** — all in your browser.

---

## 🚀 Features

### 🎤 Voice & Speech Analysis
- Detects **filler words**, **pace**, and **clarity**
- Gives **voice confidence scores** and speaking advice
- Calculates **topic adherence** with keyword-based evaluation

### 🧍‍♀️ Body Language Detection
- Uses **MediaPipe Pose & FaceMesh** to track:
  - Posture (slouching, leaning)
  - Eye contact (facing vs looking away)
  - Hand gestures and fidgeting
  - Smile / facial warmth

### 🧠 AI-Powered Coaching
- Uses **Gemini API** (`VITE_GEMINI_API_KEY`) for summary analysis
- Generates a **comprehensive feedback report**:
  - Confidence / Presence score  
  - Strengths and areas for improvement  
  - Timestamped highlights (“slouched at 0:25”, “great gesture at 1:12”)

### 📊 Visual Reports
- Session summary dashboard with:
  - Confidence graph over time
  - Topic adherence
  - Voice metrics (pace, filler words, clarity)
- Exportable session data and detailed highlights

---

## 🏗️ Tech Stack

| Layer | Tools |
|-------|-------|
| Frontend | React + TypeScript + Vite + Tailwind CSS |
| Vision AI | MediaPipe (Pose & FaceMesh) |
| Audio Analysis | Web Speech API + Gemini summarization |
| Backend (optional) | FastAPI (Python) for server-side video analysis |
| Hosting | Vercel / Custom .tech domain |
| APIs | Gemini API (`VITE_GEMINI_API_KEY`) |

---

## ⚙️ Installation (Local Setup)

### 1. Clone the Repository
```bash
git clone https://github.com/Rjmomota/Aura-HACKPSU2025.git
cd Aura-HACKPSU2025
