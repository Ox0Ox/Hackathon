# Vigil AI — Multimodal Misinformation Detection Engine

A full-stack hackathon application that analyzes YouTube links, short-form social videos (Instagram, X/Twitter, Facebook, TikTok), and web articles for factual accuracy using a **Triage & Escalate** multimodal pipeline powered by **Google Gemini**, **SerpAPI**, **`yt-dlp`**, and **OpenCV**.

🔗 **Companion Browser Extension:** [`../vigil-extension`](../vigil-extension) (Chrome/Edge Manifest V3 in-page fact-check button connecting directly to `POST /analyze`)

---

## Pipeline Architecture

```text
[React + Tailwind Frontend (Vite)  OR  vigil-extension (Chrome MV3)]
                      │  POST /analyze { video_url }
                      ▼
[FastAPI Backend: backend/main.py]
   ├── URL Router (detect_url_type):
   │     ├── YouTube URL       -> Direct Gemini FileData multimodal ingestion
   │     ├── Video Platforms   -> yt-dlp download + OpenCV keyframe/metadata extraction (video_processor.py)
   │     └── Standard Webpages -> Article text extraction & claim parsing
   │
   ├── External Grounding (backend/fact_checker.py):
   │     └── Two-step SerpAPI Google News + AI Overview search for recent source corroboration
   │
   └── Structured Verdict -> Trust score, verified/disputed claims, and source citations
```

---

## Repository Layout

| Path | Description |
| :--- | :--- |
| `backend/main.py` | FastAPI server (`GET /`, `POST /analyze`), CORS config, URL routing, and temporary media cleanup. |
| `backend/video_processor.py` | `yt-dlp` media acquisition, metadata extraction, session logging, and OpenCV video frame processing. |
| `backend/fact_checker.py` | Google Gemini verification prompts + two-step SerpAPI Google News & AI Overview evidence retrieval. |
| `frontend/` | React + Vite + Tailwind CSS web dashboard for submitting URLs and inspecting verification reports. |

---

## Quick Start

1. **Backend (FastAPI):**
   ```bash
   cd backend
   pip install -r requirements.txt
   ```
   Create `backend/.env`:
   ```env
   GOOGLE_API_KEY=your_gemini_api_key
   SERPAPI_KEY=your_serpapi_key
   ```
   Run the server:
   ```bash
   uvicorn main:app --reload --port 8000
   ```
2. **Frontend (React + Vite):**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
