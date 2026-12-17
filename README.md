# AI-Powered Talent Intelligence Platform

A full-stack GitHub profile analysis prototype. Users submit a GitHub profile URL and receive a scorecard based on public repository metadata, including repository count, stars, repository descriptions/wiki availability, and programming-language diversity.

> **Important:** This project currently uses a deterministic, rule-based scoring formula. It does not call an AI/LLM model. The recruiter labels and confidence wording are heuristic UI outputs, not validated hiring recommendations or calibrated AI confidence scores. Treat results as an exploratory portfolio summary—not as a hiring decision.

## Features

### Candidate view
- Submit a GitHub profile URL for analysis.
- View a score out of 80 and a profile rank label.
- See repository, star, follower, and language metrics.
- Read rule-generated portfolio improvement suggestions.
- View a sample 30-day growth plan.
- Export the displayed report as a PDF.

### Recruiter view
- View a rule-based hiring status label.
- See the four-part score breakdown.
- View a heuristic profile indicator and GitHub statistics chart.

These labels are illustrative and should not be used to make employment decisions. Public GitHub activity is an incomplete proxy for engineering ability.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, Axios |
| UI and animation | CSS, Framer Motion |
| Charts | Chart.js, react-chartjs-2 |
| PDF export | html2canvas, jsPDF |
| Backend | Node.js, Express 5 |
| External data | GitHub REST API |
| Configuration | dotenv |

## Architecture

```text
Browser (React + Vite)
        |
        | POST /api/analyze
        v
Express API (Node.js)
        |
        | GitHub REST API requests
        v
GitHub public user and repository data
        |
        v
Rule-based scoring and suggestions
        |
        v
JSON response -> dashboard and PDF report
```

## Scoring model

The backend calculates a maximum score of 80 points:

| Metric | Maximum | Current implementation |
|---|---:|---|
| Documentation | 20 | Counts repositories with a description or wiki enabled |
| Activity | 20 | Uses the public repository count |
| Impact | 20 | Uses total stars across fetched repositories |
| Technical depth | 20 | Uses the number of distinct repository languages |

The score is a simple prototype heuristic. It does not measure code quality, security, maintainability, contribution ownership, or real-world engineering performance. The repository list is fetched using the GitHub API's default pagination behavior, so the metrics may not represent every repository on large accounts.

## Run locally

You need Node.js and npm installed.

### 1. Clone the repository

```bash
git clone https://github.com/pshravani1276/ai-talent-intelligence-platform.git
cd ai-talent-intelligence-platform
```

### 2. Start the backend

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:

```env
PORT=5000
GITHUB_TOKEN=your_github_personal_access_token
```

A GitHub token can improve API rate limits. Use a least-privilege token suitable for reading public data; do not commit the token or share it in screenshots.

Start the API:

```bash
npm start
```

The server listens on port 5000 by default.

### 3. Start the frontend

Open another terminal:

```bash
cd ai-talent-intelligence-platform/frontend
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

The frontend currently sends requests to `http://localhost:5000/api/analyze`. If you deploy the application, configure the API base URL for the deployed backend rather than relying on localhost.

## Repository structure

```text
.
├── backend/
│   ├── routes/
│   │   └── analyze.js       # GitHub data retrieval and scoring endpoint
│   ├── server.js            # Express server setup
│   └── package.json
└── frontend/
    ├── src/
    │   ├── App.jsx          # Dashboard, role views and PDF export
    │   ├── App.css
    │   ├── index.css
    │   └── main.jsx
    ├── index.html
    └── package.json
```

## API

### `POST /api/analyze`

Request body:

```json
{
  "githubUrl": "https://github.com/octocat"
}
```

On success, the API returns profile details, repository statistics, four score components, the final score, and improvement suggestions.

The current endpoint expects a GitHub profile URL. Input validation and robust handling of malformed URLs, empty repository lists, API rate limits, and upstream errors should be strengthened before production use.

## Known limitations and next improvements

- Add strict GitHub URL/username validation and handle empty repository lists safely.
- Add pagination to analyze all public repositories, and define whether forks and archived repositories count.
- Add request validation, rate limiting, safer error responses, and configurable CORS origins.
- Move the frontend API URL into environment-based configuration.
- Add automated backend tests and frontend tests.
- Improve the scoring model with transparent, documented criteria and user testing.
- Avoid presenting heuristic scores as AI confidence or objective hiring judgments.
- Remove the committed `backend/node_modules` directory from version control and rely on package manifests/lockfiles for reproducible installs.

## Responsible use

A public GitHub profile reflects only a portion of someone's skills and work. It can disadvantage candidates who keep work private, contribute in organizations, or have limited time for public projects. Do not use this prototype as an automated hiring filter. Any real recruitment workflow would require validation, accessibility review, bias evaluation, explainability, human oversight, and appropriate privacy safeguards.

## Demo

[Project demo video](https://drive.google.com/drive/folders/1nw_AKX-p6h4h-hdbVWwrOkoos2e2FGDa)

---

**Project type:** Full-stack portfolio-analysis prototype  
**Status:** Hackathon / learning project
