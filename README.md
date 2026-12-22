# Career Track

**Intelligent Student Career Guidance and Progress Tracking System**

Career Track is a full-stack web platform that helps students discover suitable career paths, identify skill gaps, follow personalized learning roadmaps, track their progress, explore live job recommendations, and analyze real-time career-demand and industry trends—all in one place.

---

## Core Features

* **FR-1: Student Profile Management** — Secure account registration/login (JWT) with editable profiles covering education, technical/soft skills, interests, projects, certifications, target career, and location preferences.
* **FR-2: Career Exploration & Recommendation Engine** — Evaluates and scores student profiles against career requirements, allowing side-by-side career comparison.
* **FR-3: Skill Gap Analysis** — Compares current student skills against target career requirements to highlight strengths and missing skills.
* **FR-4: Personalized Roadmap Generator** — Turns skill gaps into a structured learning plan with recommended skills, projects, certifications, and milestones.
* **FR-5: Progress Tracking & Reporting** — Interactive readiness charts (Chart.js / Recharts) with milestone tracking and PDF report export.
* **FR-6: What-If Career Simulator** — Lets students test hypothetical learning choices (e.g., adding a skill or targeting a role) and preview estimated readiness changes without modifying their live profile.
* **FR-7: AI Career Assistant** — Conversational guidance powered by an LLM API and a RAG-based knowledge system.
* **FR-8: Live Job & Internship Recommendations** — Fetches live listings from external job aggregator APIs (Adzuna / JSearch) via the backend, caches results in MongoDB for 12–24 hours, and ranks them by match score via FastAPI.
* **FR-9: Career-Demand & Industry Trend Analysis** — Aggregates cached job listings into daily `market_trends` snapshots to display top in-demand skills, salary ranges (min/avg/max), and hiring location trends.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React.js, HTML5, CSS3, JavaScript, Tailwind CSS (or Bootstrap) |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB (Mongoose ODM) |
| **AI / ML Service** | Python, FastAPI, scikit-learn (TF-IDF & cosine similarity) |
| **AI Assistant** | LLM API + RAG-based knowledge system |
| **External Job APIs** | Adzuna API / JSearch API (cached in MongoDB) |
| **Authentication** | JWT / secure session-based authentication |
| **Charts & Reports** | Chart.js / Recharts, PDF report generation |
| **Tools** | Git, GitHub, VS Code, Postman |

---

## Project Structure

```text
career-track/
├── AGENTS.md                 # Workspace instructions for AI coding tools
├── docs/
│   └── SRS.md                # Software Requirements Specification (v1.2)
├── server/                   # Node.js + Express REST API
│   ├── package.json
│   ├── .env                  # Backend environment variables (gitignored)
│   ├── server.js
│   ├── models/
│   │   └── Schemas.js        # User, Profile, Job, MarketTrend models
│   └── routes/
│       └── jobs.js           # FR-8 live jobs & FR-9 trend aggregation
├── ai-service/               # Python + FastAPI microservice
│   ├── requirements.txt
│   └── main.py               # /match-jobs and /what-if endpoints
└── client/                   # React.js frontend
    └── src/
        └── App.jsx