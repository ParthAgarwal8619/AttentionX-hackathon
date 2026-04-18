# ⚡ AttentionX — AI-Powered Content Repurposing Engine

> **AttentionX Hackathon Submission — UnsaidTalks Education**

[![Live Demo](https://img.shields.io/badge/🔴%20Live%20Demo-Click%20Here-FF4D6D?style=for-the-badge)](https://relaxed-kashata-419aac.netlify.app/)
[![Demo Video](https://img.shields.io/badge/🎬%20Demo%20Video-Google%20Drive-7C3AED?style=for-the-badge)](YOUR_GOOGLE_DRIVE_VIDEO_LINK_HERE)

---

## 🎯 Problem It Solves

Mentors, educators, and creators produce hours of high-value content — but modern audiences only watch **60-second clips**. AttentionX solves this by automatically:

- 🎭 **Finding "Emotional Peaks"** — AI detects the most passionate, high-energy moments
- 📱 **Smart-Cropping to Vertical (9:16)** — Face-tracking keeps speakers centered for TikTok/Reels
- 💬 **Generating Dynamic Captions** — Karaoke-style overlays with viral hook headlines

**One 60-minute lecture → 5–10 viral short-form clips in minutes.**

---

## 🚀 Live Demo

**👉 [Try AttentionX Live](https://relaxed-kashata-419aac.netlify.app/)**

1. Upload a video file OR paste a YouTube URL OR paste a transcript
2. Configure clip settings (duration, platform, number of clips)
3. Click **"Generate Viral Clips with AI"**
4. Get AI-analyzed clips with viral scores, hooks, and captions!

---

## 🎬 Demo Video

**📹 [Watch Demo on Google Drive](YOUR_GOOGLE_DRIVE_VIDEO_LINK_HERE)**

---

## 🏗️ Tech Architecture

```
Video Upload → Whisper AI (Transcription) → Librosa (Audio Analysis)
     ↓
Claude AI (Multimodal Analysis & Hook Generation)
     ↓
MediaPipe (Face Detection) → OpenCV (Smart Crop 9:16)
     ↓
FastAPI Backend → AttentionX Frontend → Viral Clips!
```

### Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **AI Core** | Claude Sonnet / Google Gemini | Clip identification, hook generation |
| **Transcription** | OpenAI Whisper | Speech-to-text with timestamps |
| **Audio Analysis** | Librosa | Energy spikes, emotional peak detection |
| **Face Tracking** | MediaPipe | Speaker face detection for smart crop |
| **Video Processing** | MoviePy + OpenCV | Cutting, cropping, exporting clips |
| **Backend** | FastAPI (Python) | API server, processing pipeline |
| **Frontend** | HTML/CSS/JS | Clean, modern UI with dark theme |

---

## ✨ Key Features

### 1. Emotional Peak Detection
- Analyzes audio loudness/energy using Librosa
- Sentiment analysis on transcript to find high-impact statements
- Ranks moments by viral potential score (0-100)

### 2. Smart Crop to Vertical (9:16)
- MediaPipe face mesh tracks speaker in real-time
- Automatic horizontal→vertical conversion
- Speaker stays centered in frame throughout the clip

### 3. Dynamic Caption Generation
- Whisper timestamps enable word-level karaoke sync
- AI generates scroll-stopping hook headlines
- Platform-specific optimization (TikTok, Reels, Shorts, LinkedIn)

### 4. Multi-Platform Support
- TikTok / Instagram Reels (9:16, Gen Z tone)
- YouTube Shorts (educational, value-forward)
- LinkedIn (professional, business-focused)
- Twitter/X (witty, debate-sparking)

---

## 📁 Project Structure

```
attentionx/
├── frontend/
│   ├── index.html          # Main UI
│   ├── style.css           # Dark theme styling
│   └── app.js              # Frontend logic & API calls
├── backend/
│   ├── main.py             # FastAPI server
│   ├── transcriber.py      # Whisper integration
│   ├── peak_detector.py    # Librosa audio analysis
│   ├── ai_analyzer.py      # Claude/Gemini clip selection
│   ├── face_tracker.py     # MediaPipe face detection
│   └── video_processor.py  # MoviePy clip generation
├── requirements.txt
└── README.md
```

---

## 🛠️ Setup & Installation

### Prerequisites
- Python 3.9+
- Node.js 16+ (for frontend dev server)
- FFmpeg installed on system

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/attentionx.git
cd attentionx
```

### 2. Install Python dependencies
```bash
pip install -r requirements.txt
```

### 3. Set environment variables
```bash
cp .env.example .env
# Add your API keys:
# ANTHROPIC_API_KEY=your_key_here
# OPENAI_API_KEY=your_key_here (for Whisper)
```

### 4. Run the backend
```bash
uvicorn backend.main:app --reload --port 8000
```

### 5. Open the frontend
```bash
# Simply open frontend/index.html in browser, or:
python -m http.server 3000
# Visit http://localhost:3000
```

---

## 📦 requirements.txt

```
fastapi==0.104.1
uvicorn==0.24.0
moviepy==1.0.3
librosa==0.10.1
mediapipe==0.10.7
opencv-python==4.8.1.78
openai==1.3.7
anthropic==0.7.8
python-multipart==0.0.6
numpy==1.24.3
scipy==1.11.3
```

---

## 📊 Evaluation Criteria Coverage

| Criteria | Implementation |
|----------|---------------|
| **Impact (20%)** | Turns 1 hr video → 5-10 viral clips automatically; real measurable output |
| **Innovation (20%)** | Multimodal AI + audio energy + face tracking combined for first time |
| **Technical Execution (20%)** | FastAPI backend, modular code, clean architecture, full README |
| **User Experience (25%)** | Dark UI, drag-drop upload, real-time processing steps, platform-specific outputs |
| **Presentation (15%)** | Demo video linked above with full walkthrough |

---

## 👨‍💻 Team

Built for the **AttentionX Hackathon** organized by [UnsaidTalks Education](https://www.unsaidtalks.com)

---

## 📄 License

MIT License — feel free to build on this!
