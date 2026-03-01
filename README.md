<div align="center">

# ⚡ Mailora AI Agent

**An AI-powered productivity assistant that sends emails and schedules Google Meet meetings using natural language.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-black?style=for-the-badge&logo=vercel)](https://ai-assistant-frontend-ochre.vercel.app/)
[![Backend](https://img.shields.io/badge/Backend-Render-46E3B7?style=for-the-badge&logo=render)](https://ai-assistant-backend-2wvu.onrender.com/)
[![Made with Claude](https://img.shields.io/badge/AI-Claude%20Sonnet-orange?style=for-the-badge)](https://anthropic.com)

![Architecture](./architecture.svg)

</div>

---

## ✨ Features

- 🤖 **Natural Language Understanding** — Just describe what you want in plain English
- 📧 **Send Emails** — AI composes and sends Gmail emails instantly
- 📅 **Schedule Google Meet** — Creates calendar events with Meet links
- 👥 **Multi-User Support** — Multiple Google accounts can log in simultaneously
- 🔐 **Secure OAuth2 + PKCE** — Industry-standard Google authentication
- 💾 **Persistent Sessions** — User tokens stored securely in Supabase PostgreSQL
- ✏️ **Editable Drafts** — Review and edit before sending/scheduling
- ⚡ **Real-time Chat UI** — Typing indicators, draft cards, instant feedback

---

## 🏗️ Architecture

```
User (Browser)
    │
    ▼
Next.js Frontend  ──────────────────────────────────────▶  FastAPI Backend
(Vercel)                    REST API                        (Render)
                                                                │
                                    ┌───────────────────────────┤
                                    │                           │
                                    ▼                           ▼
                            Claude AI (Anthropic)       Supabase PostgreSQL
                            Intent Detection            User Token Storage
                            Tool Use API                (access_token,
                                                         refresh_token)
                                    │
                    ┌───────────────┴───────────────┐
                    ▼                               ▼
            Gmail API                      Google Calendar API
            Send Emails                    Schedule Meetings
                                           Generate Meet Links
```

---

## 🛠️ Tech Stack

### Frontend
| Tech | Purpose |
|------|---------|
| Next.js 15 | React framework |
| TypeScript | Type safety |
| Tailwind CSS | Styling |
| Vercel | Hosting |

### Backend
| Tech | Purpose |
|------|---------|
| FastAPI | REST API framework |
| Python 3.13 | Backend language |
| SQLAlchemy | Database ORM |
| Anthropic Claude API | AI brain (claude-sonnet-4) |
| Google Gmail API | Email sending |
| Google Calendar API | Meeting scheduling |
| Supabase (PostgreSQL) | Persistent user token storage |
| Render | Hosting |

---

## 🗄️ Database Schema (Supabase)

```sql
-- users table: stores Google OAuth tokens per user
CREATE TABLE users (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  email        text UNIQUE NOT NULL,
  google_id    text,
  name         text,
  picture      text,
  access_token  text,
  refresh_token text,
  token_expiry  timestamptz,
  created_at   timestamptz DEFAULT now()
);

-- messages table: chat history (optional logging)
CREATE TABLE messages (
  id          int8 PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  user_input  text,
  ai_reply    text,
  created_at  timestamptz DEFAULT now()
);
```

---

## 🚀 How It Works

1. **Login** — User authenticates with Google via OAuth2 + PKCE flow
2. **Token Storage** — Access & refresh tokens saved to Supabase
3. **Chat** — User types a natural language request
4. **AI Analysis** — Claude AI identifies intent (email / meeting / chat)
5. **Draft Card** — UI shows editable draft for user to review
6. **Execute** — On confirmation, Google APIs send the email or create the event
7. **Success** — User gets confirmation with Meet link or sent status

---

## 📁 Project Structure

```
mailora-ai-agent/
├── ai-assistant-backend/
│   ├── main.py                  # FastAPI routes
│   ├── Procfile                 # Render deployment
│   ├── requirements.txt
│   └── services/
│       ├── ai_service.py        # Claude AI + Tool Use
│       ├── gmail_service.py     # Google APIs + Supabase auth
│       └── supabase_client.py   # DB connection
│
├── ai-assistant-frontend/
│   ├── app/
│   │   └── page.tsx             # Full chat UI
│   ├── package.json
│   └── next.config.ts
│
├── architecture.svg             # System diagram
└── README.md
```

---

## ⚙️ Environment Variables

### Backend (Render)
```env
DATABASE_URL=              # Supabase PostgreSQL connection string
ANTHROPIC_API_KEY=         # Claude API key from console.anthropic.com
GOOGLE_CLIENT_SECRET_JSON= # Full contents of Google OAuth client_secret.json
REDIRECT_URI=              # https://your-backend.onrender.com/oauth2callback
FRONTEND_URL=              # https://your-frontend.vercel.app
```

### Frontend (Vercel)
```env
NEXT_PUBLIC_BACKEND_URL=   # https://your-backend.onrender.com
```

---

## 🔗 Live Deployments

| Service | URL |
|---------|-----|
| 🌐 Frontend | [ai-assistant-frontend.vercel.app](https://ai-assistant-frontend-ochre.vercel.app/) |
| ⚙️ Backend | [ai-assistant-backend-2wvu.onrender.com](https://ai-assistant-backend-2wvu.onrender.com/) |
| 🗄️ Database | Supabase (PostgreSQL) |

---

## 👤 Author

**Kunwar Ubaid**  
GitHub: [@KunwarUbaid](https://github.com/KunwarUbaid)

---

## 📄 License

MIT License — free to use as reference or starting point.
