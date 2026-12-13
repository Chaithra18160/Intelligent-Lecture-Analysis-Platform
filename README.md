# ILALP Platform — Setup Guide

## Tech Stack
- **Backend**: Python + Flask
- **Frontend**: HTML, CSS, JavaScript
- **Database**: MySQL
- **Transcription**: OpenAI Whisper (local, free)
- **NLP**: spaCy + NLTK
- **Video Processing**: FFmpeg

---

## Prerequisites

Make sure you have these installed:
- Python 3.8+ (you have 3.12.2 ✅)
- MySQL Server
- FFmpeg (you have it ✅)
- Node.js (optional, not needed for this project)

---

## Step 1 — Set Up MySQL Database

1. Open MySQL command prompt or MySQL Workbench
2. Run the schema file:
   ```
   mysql -u root -p < backend/schema.sql
   ```
   This creates the `ilalp_db` database and all tables.

---

## Step 2 — Configure Environment Variables

1. Open `backend/.env`
2. Fill in your MySQL password:
   ```
   MYSQL_PASSWORD=your_actual_mysql_password
   ```
3. Change the SECRET_KEY to any random string:
   ```
   SECRET_KEY=mysecretrandomstring123
   ```

---

## Step 3 — Install Python Dependencies

Open terminal in the `backend/` folder:

```bash
cd backend
pip install -r requirements.txt
```

This installs Flask, Whisper, spaCy, NLTK, etc.

---

## Step 4 — Download spaCy English Model

```bash
python -m spacy download en_core_web_sm
```

---

## Step 5 — Run the Backend

```bash
cd backend
python app.py
```

You should see:
```
* Running on http://127.0.0.1:5000
```

Test it: Open browser → http://localhost:5000/api/health
You should see: `{"status": "ok", "message": "ILALP Backend Running"}`

---

## Step 6 — Open the Frontend

Open `frontend/index.html` in your browser.

**Demo accounts (already in database):**
- Teacher: teacher@ilalp.com / teacher123
- Student: student@ilalp.com / teacher123

---

## Folder Structure

```
ILALP_Platform/
├── backend/
│   ├── app.py              ← Flask entry point
│   ├── requirements.txt    ← Python dependencies
│   ├── schema.sql          ← MySQL database setup
│   ├── .env                ← Your config (fill this in)
│   └── routes/
│       ├── auth.py         ← Login/Register/Logout
│       ├── transcribe.py   ← Whisper transcription
│       ├── analyze.py      ← spaCy + NLTK analysis
│       ├── lectures.py     ← Lecture CRUD
│       ├── scores.py       ← Quiz scores
│       └── analytics.py    ← Analytics data
├── frontend/
│   ├── index.html              ← Login page
│   ├── teacher-dashboard.html  ← Teacher home
│   ├── upload.html             ← Upload + transcribe
│   ├── teacher-library.html    ← All lectures (teacher)
│   ├── student-dashboard.html  ← Student home
│   ├── student-library.html    ← Browse lectures
│   ├── lecture.html            ← View lecture + quiz
│   ├── students.html           ← Student performance
│   ├── analytics.html          ← Analytics
│   ├── css/platform.css        ← Shared styles
│   └── js/platform.js          ← Shared JS
└── uploads/                ← Auto-created for temp files
```

---

## How It Works — Flow

1. **Teacher logs in** → uploads lecture video/audio
2. **Whisper** transcribes the audio to text (locally, no API key needed)
3. **spaCy + NLTK** analyzes the transcript → generates summary, key concepts, quiz
4. Teacher reviews and **publishes** the lecture
5. **Students log in** → browse lectures → read summary → take quiz
6. Scores are saved to MySQL → Teacher sees analytics

---

## Troubleshooting

**"ModuleNotFoundError: No module named 'flask'"**
→ Run: `pip install -r requirements.txt`

**"OSError: [E050] Can't find model 'en_core_web_sm'"**
→ Run: `python -m spacy download en_core_web_sm`

**"Access denied for user 'root'@'localhost'"**
→ Check your MYSQL_PASSWORD in `.env`

**Whisper takes too long?**
→ In `transcribe.py`, change `"base"` to `"tiny"` for faster (less accurate) transcription

**CORS errors in browser?**
→ Make sure Flask is running on port 5000 and you're opening HTML files from the `frontend/` folder
