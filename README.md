# StackMatch

[![Visual Guide](https://img.shields.io/badge/Codebase-Visual_Blueprint-38bdf8?style=for-the-badge)](https://repomap-khaki.vercel.app/guide/abhipxx-stackmatch)

**StackMatch** is a full-stack developer collaboration platform that helps builders discover projects, match with teammates based on tech stack compatibility, and get AI-powered project guidance via Google Gemini.

> **Interactive Architecture Walkthrough:** Click the **Codebase Visual Blueprint** badge above to explore the live system diagram, Engineer/PM summaries, and module-by-module execution flow on RepoMap.

---

## Key Features

- **Project Discovery & Creation:** Browse active developer projects (`Projects`), publish new ideas (`Create-project`), and manage your builds from a centralized `Dashboard`.
- **Developer & Project Matching:** Connect with collaborators and projects aligned with your skills and stack (`Match`).
- **Built-in Gemini AI Assistant:** Brainstorm project ideas, refine technical specs, and get coding assistance directly inside the app (`AIAssistant`).
- **End-to-End Authentication:** Secure registration, login, session persistence via React Context (`AuthContext`), protected frontend routes (`ProtectedRoute`), and token-verified backend endpoints (`authMiddleware`).

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React (JSX), Vite, React Router, Context API, ESLint |
| **Backend** | Node.js, Express REST API |
| **Database** | MongoDB, Mongoose |
| **AI & Auth** | Google Gemini API (`geminiService.js`), Token-based Auth Middleware |

---

## Project Architecture

StackMatch is structured as a two-package JavaScript monorepo (`client/` and `server/`):

```text
stackmatch/
├── client/                     # React + Vite Single Page Application
│   ├── index.html              # Browser HTML entry
│   └── src/
│       ├── main.jsx            # React root mount
│       ├── App.jsx             # Route table & layout wrapper
│       ├── components/         # Shared UI (Navbar, ProtectedRoute)
│       ├── context/            # Global session state (AuthContext)
│       ├── pages/              # Home, Login, Register, Dashboard, Projects, Create-project, Match, AIAssistant
│       └── services/           # Centralized HTTP client (api.js)
│
└── server/                     # Node.js + Express REST API
    ├── server.js               # Express entry point & route mounting
    ├── routes/                 # authRoutes, projectRoutes, matchRoutes, aiRoutes
    ├── controllers/            # authController, projectController, matchController, aiController
    ├── middleware/             # authMiddleware (token verification)
    ├── models/                 # Mongoose schemas (User, Project)
    └── services/               # Google Gemini API wrapper (geminiService)
