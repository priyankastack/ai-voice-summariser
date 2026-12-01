# AI Voice Summariser

Upload an audio file or record your voice, and get an accurate transcript and a concise AI-generated summary. Supports multiple languages, secure login, and saved history.

**Live demo:** https://ai-voice-summariser.vercel.app

## Features

- **Upload audio** with drag and drop, file type validation and a 25MB size limit
- **Record voice (English)** directly from the microphone, preview it, and convert it to a script
- **Multi-language transcription:** Hindi, English, Punjabi and Urdu
- **Hindi lyrics in Devanagari:** Urdu-script output is automatically converted to Devanagari
- **AI summary** of speech, voice notes or song lyrics in bullet points
- **Instrumental detection:** shows a clear message when no speech or lyrics are found, and filters out false transcriptions
- **Copy and download** the transcript and summary (`.txt`)
- **Authentication:** signup with confirm password and password rules, email verification, login, logout, forgot and reset password
- **History:** logged-in users get their results saved automatically, and can view and delete them
- **Guest mode:** works without login, nothing is saved
- Responsive UI with a custom audio player, step indicator, loading states and inline error messages

## Tech Stack

**Frontend**
- Next.js, React, TypeScript
- Tailwind CSS, shadcn/ui (Radix UI), lucide-react
- Supabase (authentication and database)

**Backend**
- FastAPI (Python)
- Groq Whisper (`whisper-large-v3`) for speech to text
- Anthropic Claude for summaries and script conversion

**Hosting:** Vercel (frontend), Render (backend), Supabase (auth and database)

## How It Works

```
Browser (Next.js)
   |  1. Upload or record audio (+ language)
   v
FastAPI backend (/upload-audio)
   |  2. Groq Whisper: audio to transcript
   |  3. Claude: summary (and Urdu to Devanagari conversion for Hindi)
   v
Browser shows transcript and summary
   |  4. If logged in, result is saved to Supabase (history)
```

## Project Structure

```
app/
  page.tsx                 Main page (upload, record, results, auth, history)
components/
  Header.tsx
  UploadArea.tsx           Drag and drop upload with validation
  VoiceRecorder.tsx        Microphone recording
  AudioPlayerPreview.tsx   Custom audio player
  ResultsSection.tsx       Transcript and summary, copy and download
  AuthBar.tsx              Login, logout and history buttons
  AuthModal.tsx            Login, signup, forgot and reset password
  HistorySection.tsx       Saved summaries
  ui/                      shadcn/ui components
lib/
  supabase.ts              Supabase client
```

## Getting Started

### Prerequisites

- Node.js 20 or later
- pnpm
- A Supabase project
- A running backend (see the Backend section)

### 1. Clone and install

```bash
git clone https://github.com/priyankastack/ai-voice-summariser.git
cd ai-voice-summariser
pnpm install
```

### 2. Environment variables

Create a `.env` file in the project root:

```env
NEXT_PUBLIC_BACKEND_URL=http://127.0.0.1:8000
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Use only the Supabase **anon (public)** key. Never put the `service_role` key in the frontend. If the Supabase variables are missing, login and history are hidden and the app runs in guest mode.

### 3. Supabase setup

Run this in the Supabase SQL Editor:

```sql
create table public.summaries (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null default auth.uid() references auth.users(id) on delete cascade,
  filename text not null,
  language text,
  transcript text not null default '',
  summary jsonb not null default '[]'::jsonb,
  created_at timestamptz not null default now()
);

create index summaries_user_created_idx on public.summaries (user_id, created_at desc);

alter table public.summaries enable row level security;

create policy "Users can view own summaries"
  on public.summaries for select using (auth.uid() = user_id);

create policy "Users can insert own summaries"
  on public.summaries for insert with check (auth.uid() = user_id);

create policy "Users can delete own summaries"
  on public.summaries for delete using (auth.uid() = user_id);
```

Then in **Authentication**:
- **Providers, Email:** turn on Confirm email, set minimum password length to 8, and require lowercase, uppercase, digits and symbols
- **URL Configuration:** set the Site URL to your deployed URL, and add your deployed URL and `http://localhost:3000` to Redirect URLs (with `/**`)

### 4. Run the frontend

```bash
pnpm dev
```

Open http://localhost:3000

## Backend

The backend is a FastAPI service.

**Environment variables (`.env` in the backend folder):**

```env
GROQ_API_KEY=your_groq_key
ANTHROPIC_API_KEY=your_anthropic_key
```

**Run locally:**

```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Production start command (for example on Render):**

```bash
uvicorn app.main:app --host 0.0.0.0 --port $PORT
```

### API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/version` | Deployed version |
| POST | `/upload-audio` | Transcribe audio and generate a summary |

`POST /upload-audio` takes `multipart/form-data`:

| Field | Type | Description |
|---|---|---|
| `file` | file | Audio file (MP3, WAV, M4A, WebM, etc., up to 25MB) |
| `language` | string | `hi`, `en`, `pa` or `ur` (default `hi`) |

Response:

```json
{
  "message": "File uploaded successfully",
  "filename": "audio.mp3",
  "transcript": "...",
  "summary": ["point 1", "point 2"],
  "language_used": "hi"
}
```

## Deployment

**Frontend (Vercel)**
1. Import the repo into Vercel
2. Add the three environment variables from the Environment variables section
3. Deploy, and redeploy after any environment variable change (`NEXT_PUBLIC_*` values are set at build time)

**Backend (Render)**
1. Create a Web Service from the backend repo
2. Build command: `pip install -r requirements.txt`
3. Start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
4. Add `GROQ_API_KEY` and `ANTHROPIC_API_KEY` as environment variables

## Notes and Limitations

- Maximum audio size is 25MB (Groq limit). Voice recordings are capped at 10 minutes.
- On Render's free tier the backend sleeps when idle, so the first request can take 30 to 60 seconds.
- Very short recordings (such as a single "okay" or "thank you") may be filtered out as false transcriptions.
- Instrumental audio has no speech, so no transcript is produced.
- Only the transcript and summary are saved to history, not the audio file.
- Microphone recording needs HTTPS (or localhost) and microphone permission.

## Security

- Never commit `.env` files or API keys
- Row Level Security on Supabase ensures each user can only access their own history

## Author

**Priyanka** ([@priyankastack](https://github.com/priyankastack))
