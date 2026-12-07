# JobPilot

**An AI job search agent that finds postings, scores how well each one fits you, researches the employer and writes a tailored résumé.**

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?logo=anthropic&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![PostHog](https://img.shields.io/badge/PostHog-000000?logo=posthog&logoColor=white)

---

## Contents

- [Why](#why)
- [Features](#features)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Design decisions](#design-decisions)
- [Roadmap](#roadmap)
- [Author](#author)

## Why

Job boards return hundreds of loosely matching postings. Deciding which ones deserve an application, learning enough about each company to write a strong one, and rewriting a résumé every time takes hours. JobPilot does the reading for you, and every claim it makes comes from your own profile or the company's own pages.

## Features

- **Résumé import.** Upload a PDF résumé; Claude extracts it into a structured profile you can review and edit.
- **Job discovery.** Searches the [Adzuna](https://developer.adzuna.com/) jobs API from a title and a free-text location ("Remote, UK", "Berlin"), parsed into country, region and remote preference.
- **Fit scoring.** Each posting gets a 0–100 match score, a short reason addressed to you, and the skills you have and are missing. Scores come back as Zod-validated structured output.
- **Company research.** Finds the employer's real website (skipping job boards and applicant tracking systems), reads the homepage and the most relevant sub-pages, and writes a briefing on how to pitch yourself for that role.
- **Tailored résumé.** Generates a one-page PDF résumé whose summary and bullets are rewritten for the role, using only facts from your profile.
- **Dashboard.** Searches, average match score, companies researched and recent activity, with charts.
- **Agent run log.** Every search and research run writes its steps to a log you can read back.

## How it works

```mermaid
flowchart LR
    U[User] -->|title + location| F[/api/agent/find/]
    F --> A[Adzuna API]
    A -->|up to 10 postings| M[Matcher<br/>Claude, structured output]
    M --> DB[(Postgres<br/>jobs, runs, logs)]
    U -->|research a job| R[/api/agent/research/]
    R --> S[Company site finder]
    S -->|homepage + 3 sub-pages| B[Browserbase Fetch API]
    B -->|clean markdown| D[Dossier writer<br/>Claude]
    D --> DB
    U -->|generate résumé| G[/api/resume/generate/]
    G --> C[Claude: summary + bullets]
    C --> P[React PDF] --> ST[(Storage)]
```

1. **Find.** The route validates the request, parses the location, queries Adzuna and scores up to ten postings in parallel against the saved profile. Results above the match threshold are flagged as worth applying to.
2. **Research.** The agent resolves the employer's homepage, ranks its internal links (about, engineering, product, blog), fetches up to three as markdown, trims each to a fixed size and asks Claude for a briefing grounded in that text.
3. **Generate.** Claude writes only the prose (summary and bullets). Names, dates, companies and skills are printed straight from the profile, so the model cannot alter them.

## Tech stack

| Layer | Technology |
| --- | --- |
| App | Next.js (App Router), React, TypeScript, Tailwind CSS v4 |
| AI | Claude API (`claude-haiku-4-5`) with Zod structured outputs |
| Web data | Adzuna jobs API, Browserbase Fetch API |
| Backend | InsForge: Postgres with row-level security, auth (Google and GitHub OAuth), file storage |
| Documents | `@react-pdf/renderer` |
| Observability | PostHog (product analytics and server logs via OpenTelemetry) |
| Charts | Recharts |

## Getting started

### Prerequisites

- Node.js 20 or later
- An [InsForge](https://insforge.dev) project, and API keys for Anthropic, Adzuna, Browserbase and PostHog

### Install and run

```bash
git clone https://github.com/mc2068/jobpilot.git
cd jobpilot
npm install
cp .env.example .env.local   # then fill in the values
npm run dev                  # http://localhost:3000
```

Apply the SQL files in [`migrations/`](migrations/) to your database, in order.

### Environment variables

All variables are listed and explained in [`.env.example`](.env.example). Only `NEXT_PUBLIC_*` values reach the browser; every API key is read on the server only.

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_INSFORGE_URL`, `NEXT_PUBLIC_INSFORGE_ANON_KEY` | Backend URL and public key |
| `NEXT_PUBLIC_APP_URL` | Base URL for the OAuth callback |
| `ANTHROPIC_API_KEY` | Claude calls |
| `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | Job search |
| `BROWSERBASE_API_KEY` | Reading company websites |
| `NEXT_PUBLIC_POSTHOG_PROJECT_TOKEN`, `NEXT_PUBLIC_POSTHOG_HOST` | Analytics |
| `POSTHOG_PERSONAL_API_KEY`, `POSTHOG_PROJECT_ID` | Reading events back for dashboard charts |

### Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | ESLint |

## Project structure

```
agent/        The agent: Adzuna search, matching, company-site discovery, research, dossier, run logs
app/          Pages (dashboard, find-jobs, profile, login) and API routes
  api/agent/    find and research endpoints
  api/resume/   upload, extract and generate endpoints
components/   UI components by feature
lib/          Clients (Anthropic, Browserbase, InsForge, PostHog) and domain logic
migrations/   SQL schema, row-level security policies and database functions
types/        Shared TypeScript types
```

## Design decisions

- **Grounded output only.** Prompts forbid inventing employers, metrics, technologies or company facts. When a company's site is thin, the briefing says its points are inferred from the posting.
- **The model writes prose, never facts.** Résumé structure is rendered from the profile; Claude fills only the summary and bullets, within fixed length limits so the result fits one A4 page.
- **Validated model output.** Every Claude call returns JSON checked against a Zod schema, then normalised into the ranges the database accepts.
- **Bounded cost and time.** At most ten scoring calls per search, a fixed character budget per researched page, and request timeouts with no silent retries inside the 60-second route limit.
- **Per-user isolation.** Row-level security restricts every table and the résumé bucket to the owner; there are no shared rows.
- **Failure tolerance.** A company site that is down or blocks the request is skipped and logged; the run continues with the pages it could read.

## Roadmap

- [ ] Automated tests (unit tests for the agent and end-to-end tests for the main flows)
- [ ] More job sources beyond Adzuna
- [ ] Cover-letter generation from the same research briefing

## Author

**Mohamed Chakroun**, AI engineering student at INSAT, Tunis
[GitHub](https://github.com/mc2068) · [LinkedIn](https://www.linkedin.com/in/mohamed-chakroun-250786429/)
