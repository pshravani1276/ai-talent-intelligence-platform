# Frontend

React dashboard for the AI-Powered Talent Intelligence Platform. The interface accepts a GitHub profile URL, calls the Express API, displays profile metrics and rule-based scores, and exports the visible report as a PDF.

## Stack

- React 19
- Vite 7
- Axios
- Framer Motion
- Chart.js and react-chartjs-2
- html2canvas and jsPDF

## Setup

From this directory:

```bash
npm install
npm run dev
```

Open the local URL shown by Vite (usually `http://localhost:5173`).

The backend must also be running at `http://localhost:5000`. The API request is currently configured directly in `src/App.jsx` at `/api/analyze`; update this configuration before deploying the frontend to a different environment.

## Available scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Main files

- `src/App.jsx` — dashboard, candidate/recruiter views, API request, chart and PDF export.
- `src/App.css` — dashboard styling.
- `src/index.css` — global styling.
- `src/main.jsx` — React application entry point.

For full-stack setup, backend configuration, API details, scoring methodology and project limitations, see the [root README](../README.md).

> The displayed scoring and recommendation labels are rule-based prototype outputs, not validated AI predictions or hiring advice.
