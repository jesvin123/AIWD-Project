# EngageIQ — AI-Driven Student Engagement Analysis System

A full-stack, real-time multimodal student engagement platform that goes far beyond emotion detection. It tracks **attention, gaze, head pose, behavior, and facial emotion** simultaneously, fusing them into a live engagement score for every student, with a teacher dashboard, alert system, and AI-generated session insights.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│  Frontend (React + Vite + Tailwind)                     │
│  Teacher: Dashboard · Sessions · Analytics · Students   │
│  Student: Live Monitor · Progress · AI Chat             │
└────────────────────┬────────────────────────────────────┘
                     │ HTTP REST + WebSocket
┌────────────────────▼────────────────────────────────────┐
│  Backend (FastAPI + Python)                             │
│  Auth (JWT) · Sessions · Live · Analytics · Chat        │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│  ML / Perception Layer                                  │
│  MediaPipe Face Mesh → Gaze + Head Pose + Blink         │
│  CNN → Face Emotion  │  DNN → Speech Emotion            │
│  Engagement Fusion Engine (weighted, temporally smooth) │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│  Data Layer                                             │
│  PostgreSQL (sessions, records, alerts) · Redis         │
└─────────────────────────────────────────────────────────┘
```

---

## Quick Start

### Prerequisites
- Python 3.11+
- Node.js 20+
- Docker Desktop (for PostgreSQL + Redis)

---

### Step 1 — Start databases

```bash
docker compose up -d
```

This starts PostgreSQL on port 5432 and Redis on 6379.

---

### Step 2 — Backend setup

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env and add your GOOGLE_API_KEY (optional — fallback responses work without it)

# Initialize database + create demo accounts
python setup_db.py

# Start server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Backend available at: http://localhost:8000  
API docs at: http://localhost:8000/docs

---

### Step 3 — Frontend setup

```bash
cd frontend
npm install
npm run dev
```

Frontend available at: http://localhost:5173

---

### Step 4 — Demo accounts

| Role    | Email              | Password    |
|---------|--------------------|-------------|
| Teacher | teacher@demo.com   | password123 |
| Student | alice@demo.com     | password123 |
| Student | bob@demo.com       | password123 |
| Student | charlie@demo.com   | password123 |

---

### Step 5 — Add your ML models (optional)

Place your existing model files in `backend/ml_models/`:

```
backend/ml_models/
├── face_emotion_model.h5      ← your CNN model (48x48 grayscale input, 7 outputs)
├── speech_emotion_model.h5    ← your speech DNN (216 MFCC features)
└── label_map.json             ← speech emotion labels
```

If no models are found, the system runs with fallback predictions and still demonstrates all architecture features fully.

---

## Feature Walkthrough

### Teacher Flow
1. Log in as teacher → **Teacher Dashboard**
2. Click **New Session** → give it a name and subject → Start
3. Share the **Session ID** with students
4. Watch the **live heatmap** update as students connect
5. Receive **automatic alerts** when engagement drops below threshold
6. End session → visit **Analytics** for the full report with AI insights

### Student Flow
1. Log in as student → **Live Monitor**
2. Enter the Session ID from your teacher → **Join**
3. Allow camera access → monitoring begins automatically
4. See your **live engagement score** with behavior label and trend
5. Visit **My Progress** to see historical engagement charts
6. Use **AI Chat** for emotion-aware learning support

---

## System Components

### Perception Service (`services/perception_service.py`)
Replaces the Haar cascade with **MediaPipe Face Mesh** (468 landmarks + iris refinement).

Computes:
- **Gaze direction** from iris center offset within eye corners → `gaze_on_screen`, `gaze_score`
- **Blink rate** from Eye Aspect Ratio (EAR) → proxy for alertness/fatigue
- **Head pose** via `cv2.solvePnP` → yaw, pitch, roll angles
- **Behavior classification** rule-based from combined signals → focused / distracted / drowsy / phone_use / looking_away / yawning

### Engagement Fusion Engine (`services/engagement_service.py`)
Weighted late-fusion combining 5 modalities:

| Signal        | Weight |
|---------------|--------|
| Gaze          | 30%    |
| Head pose     | 25%    |
| Behavior      | 20%    |
| Face emotion  | 15%    |
| Audio         | 10%    |

Applies exponential-weighted moving average (recent frames count more) for temporal smoothing. Detects `rising` / `falling` / `stable` trend. Fires alerts with 60-second cooldown.

### WebSocket Pipeline (`routes/engagement_ws.py`)
- Student sends base64 JPEG frames every 2 seconds
- Server runs perception → face emotion → audio → fusion
- Persists to PostgreSQL
- Broadcasts engagement update to all connected teachers watching that session
- Sends score + feedback back to the student

### Analytics Service (`services/analytics_service.py`)
Builds end-of-session reports including per-student summaries, engagement timeline, low-engagement windows, and Gemini-generated natural language insights.

---

## API Reference

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login/json` | Login → JWT token |
| POST | `/api/sessions` | Create session (teacher) |
| POST | `/api/sessions/{id}/join` | Student joins session |
| POST | `/api/sessions/{id}/end` | End session (teacher) |
| POST | `/api/live/face` | Analyze single frame (REST) |
| POST | `/api/live/audio` | Analyze audio clip (REST) |
| GET  | `/api/analytics/session/{id}/report` | Full session report |
| GET  | `/api/analytics/session/{id}/timeline` | Raw engagement timeline |
| GET  | `/api/analytics/student/{id}/history` | Student history |
| POST | `/api/chat` | AI chat with engagement context |
| WS   | `/ws/teacher/{session_id}` | Teacher live feed |
| WS   | `/ws/student/{session_id}/{student_id}` | Student frame upload |

---

## Upgrade Path

### Replace CNN with AffectNet ViT
In `services/face_service.py`, swap `tf.keras.models.load_model` with a HuggingFace ViT:
```python
from transformers import pipeline
self.model = pipeline("image-classification", model="trpakov/vit-face-expression")
```

### Add wav2vec2 for Speech
In `services/speech_service.py`:
```python
from transformers import pipeline
self.model = pipeline("audio-classification", model="ehcalabres/wav2vec2-lg-xlsr-en-speech-emotion-recognition")
```

### Scale to Production
- Swap SQLite → PostgreSQL ✅ (already done)
- Add Redis session caching ✅ (configured)
- Add Celery for async report generation
- Deploy with Gunicorn + Nginx
- Add rate limiting (slowapi)
- Enable HTTPS

---

## Project Structure

```
student-engagement-system/
├── backend/
│   ├── app/
│   │   ├── core/          # config, database, security
│   │   ├── models/        # SQLAlchemy models + Pydantic schemas
│   │   ├── routes/        # auth, sessions, live, ws, analytics, chat
│   │   └── services/      # perception, engagement, face, speech, session, analytics, ws
│   ├── ml_models/         # place your .h5 model files here
│   ├── setup_db.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   └── src/
│       ├── pages/
│       │   ├── teacher/   # Dashboard, Analytics, Sessions, Students
│       │   └── student/   # Monitor, Progress, Chat
│       ├── components/    # Layout, Sidebar, EngagementRing
│       ├── context/       # AuthContext
│       ├── hooks/         # useEngagementWS
│       └── services/      # api.js
├── docker-compose.yml
└── README.md
```
#   A I W D - P r o j e c t  
 