# ChapterClipper

A prototype tool pairing a Flask + `yt-dlp` + `ffmpeg` backend for extracting and clipping video chapters with a Next.js 14 frontend scaffold.

## What It Is

The repository contains a working Flask API (`server/main.py`) that fetches chapter metadata from video URLs and downloads/splits individual chapters into MP4 clips, alongside an unmodified `create-next-app` frontend intended as the web UI.

## Current Status

Prototype / Dormant. Created and last updated on **2024-09-09** (2 commits, latest `71358b1`).

## Key Features

- **Backend API (`server/main.py`):**
  - `POST /get_chapters` — Accepts `{ "url": "<video_url>" }`, inspects metadata via `yt-dlp` (`skip_download=True`), and returns chapter titles, start/end times, thumbnail, and video title.
  - `POST /download_chapter` — Accepts `{ "url", "start_time", "end_time", "chapter_title" }`, downloads the video via `yt-dlp`, trims the chapter with `ffmpeg -c copy`, and returns the clip as an attachment.
- **Frontend (`app/`):** Default Next.js 14.2.8 scaffold (custom UI not yet built).

## Tech Stack

- **Backend:** Python, Flask, `flask-cors`, `yt-dlp`, `ffmpeg` (system binary)
- **Frontend:** Next.js 14.2.8 (App Router), React 18, TypeScript, Tailwind CSS 3.4, ESLint 8

## Project Structure

```text
├── app/                       # Default Next.js 14 App Router scaffold
├── server/
│   └── main.py                # Flask API using yt-dlp and ffmpeg
├── next.config.mjs
├── package.json
└── tailwind.config.ts
```

## Getting Started

### Backend

Ensure `ffmpeg` is installed on your system, then install the Python dependencies (`flask`, `flask-cors`, `yt-dlp`) and run:

```bash
python server/main.py
```

By default, Flask starts in debug mode on `http://127.0.0.1:5000`.

### Frontend

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the Next.js app.

## Known Gaps / Next Steps

- No `requirements.txt` or `pyproject.toml` is provided for `server/main.py`.
- The Next.js frontend is still the default `create-next-app` template and is not yet wired to `/get_chapters` or `/download_chapter`.
- `chapter_title` is used directly in the output filename and downloaded video files are not cleaned up after sending.
