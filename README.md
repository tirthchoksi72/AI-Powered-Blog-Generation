# BlogGenie – AI-Powered Blog Generation

> 📦 **Migrated from [@Tirthchoksi22](https://github.com/Tirthchoksi22/AI-Powered-Blog-Generation)**: this is my own project, moved here from my original GitHub account. I lost access to that account after losing its security credentials (2FA/recovery), so I've moved all my repositories to this new account, [@tirthchoksi72](https://github.com/tirthchoksi72). The full commit history is preserved, and you can compare it with the original repo.


BlogGenie is a full-stack web app that writes complete blog posts with AI. You sign up, enter a title, pick a tone and length, and optionally add keywords. The backend asks a Groq-hosted LLM for a structured Markdown article and saves it to your history.

## Features

- **AI blog writing.** The prompt asks for an introduction, `##` sections and a conclusion, with your tone, approximate word count and keywords.
- **Model fallback.** It tries `openai/gpt-oss-120b`, then `llama-3.3-70b-versatile`, then `llama-3.1-8b-instant` on Groq, until one succeeds.
- **Accounts.** Register and log in with JWT-based auth. Input is validated with Zod.
- **History.** Every generated post is stored in MongoDB. You can view, delete one, or clear all.
- **Modern UI.** React, TypeScript, Tailwind, and shadcn/ui on Radix, with dashboard, history and about pages.

## Tech stack

| Layer | Tech |
|---|---|
| Frontend | React 18, Vite, TypeScript, Tailwind CSS, shadcn/ui (Radix), TanStack Query, Axios, React Router |
| Backend | Node.js, Express, Mongoose, Groq SDK, jsonwebtoken, Zod, CORS |
| Database | MongoDB (Atlas) |
| Deployment | Vercel (frontend) |

## Project structure

```
AI-Powered-Blog-Generation/
├── backend/
│   └── src/
│       ├── config/        # Groq client, MongoDB connection
│       ├── controllers/   # BlogGen.js, UserAuth.js
│       ├── middlewares/   # JWT auth
│       ├── models/        # User and Blog schemas
│       └── routes/        # /user and /blog routes
├── frontend/
│   └── src/
│       ├── components/    # auth, blog, layout, ui
│       ├── pages/         # Home, Login, Signup, Dashboard, History, About
│       └── lib/api.ts     # API client
└── package.json           # scripts to run both apps
```

## Getting started

### Prerequisites

- Node.js 18+
- A MongoDB connection string (for example MongoDB Atlas)
- A [Groq API key](https://console.groq.com/)

### Install

```bash
git clone https://github.com/tirthchoksi72/AI-Powered-Blog-Generation.git
cd AI-Powered-Blog-Generation
npm run install:all
```

### Environment variables

`backend/.env`:

```env
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net
GROQ_API_KEY=your_groq_api_key
JWT_KEY=your_jwt_secret
PORT=3000
```

`frontend/.env`:

```env
VITE_API_URL=http://localhost:3000
```

### Run

```bash
npm run dev        # backend and frontend together
npm run backend    # backend only (nodemon)
npm run frontend   # frontend only (Vite)
```

If your frontend runs on a URL that isn't already allowed, add it to the CORS origin list in `backend/src/app.js`.

## API

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/user/register` | – | Create an account |
| POST | `/user/login` | – | Log in and receive a JWT |
| POST | `/blog/generateblog` | Bearer | Generate a blog. Body: `{ title, length?, tone?, keywords? }` |
| GET | `/blog/history` | Bearer | List your saved blogs |
| DELETE | `/blog/history/:id` | Bearer | Delete one blog |
| DELETE | `/blog/history` | Bearer | Clear all history |

## Author

Tirth Choksi

## License

ISC
