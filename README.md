# Academic & Career Roadmap Platform

[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Express](https://img.shields.io/badge/Express-4-000000?style=flat&logo=express&logoColor=white)](https://expressjs.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Firestore_%26_Auth-FFCA28?style=flat&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=flat)](./LICENSE)

A full-stack university student advising web application built as a group project. Students can plan semester-by-semester academic roadmaps, track skill gaps against target engineering roles, and explore structured career pathways with Firebase Authentication and Firestore persistence.

---

## Core Features

- **Academic Roadmap Planner:** Organize university courses and credits across semesters to stay on track for graduation requirements.
- **Career Pathway Recommendations:** Generates structured career tracks tailored to a student's major, interests, and academic performance.
- **Skill Gap Analysis:** Compares a student's current technical skills against target industry roles and highlights priority topics to learn next.
- **Interactive Advising Assistant:** Server-side Express API (`/api/recommendations/generate` and `/api/chat`) keeps API credentials secure on the backend rather than exposing them in the browser.
- **Authenticated Cloud Persistence:** Uses Firebase Authentication with Firestore security rules (`firestore.rules`) so each student's roadmap and profile remain private.

---

## Tech Stack

- **Frontend:** React 19, TypeScript, React Router, Tailwind CSS v4, Recharts, Lucide Icons
- **Backend API:** Node.js, Express 4, `@google/genai` server-side SDK
- **Database & Auth:** Firebase Authentication, Cloud Firestore (`firestore.rules`)
- **Build & Deployment:** Vite 6, esbuild, Vercel / Render

---

## Project Structure

```text
├── api/                    # Serverless API entry point (Vercel)
├── src/
│   ├── components/         # Shared dashboard layout, protected routes & UI primitives
│   ├── contexts/           # AuthContext and ThemeContext providers
│   ├── lib/                # Firebase client setup & Firestore helpers
│   └── pages/              # Landing, StudentDashboard, AcademicRoadmap, CareerRoadmap, SkillGapAnalysis
├── firestore.rules         # Firestore access-control rules
├── server.ts               # Express API server & Vite dev middleware
├── .env.example            # Required environment variables template
└── package.json
```

---

## Running Locally

### Prerequisites
- Node.js 18+ and npm
- A Firebase project with Authentication and Firestore enabled

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/DanMadinah/AI-Agentic-Roadmap.git
cd AI-Agentic-Roadmap

# 2. Install dependencies
npm install

# 3. Configure environment variables
cp .env.example .env
# Add your GEMINI_API_KEY and Firebase configuration values to .env

# 4. Run typecheck
npm run lint

# 5. Start the local development server
npm run dev
```

### Production Build

```bash
npm run build
npm start
```

---

## License

Licensed under the MIT License - see [LICENSE](./LICENSE) for details.
