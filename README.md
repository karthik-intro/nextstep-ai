# NextStep AI — AI Career Compass

**Discover. Understand. Decide. Achieve.**

NextStep AI is an AI-powered career guidance, explainable career ranking and personal mentoring ecosystem. It helps students understand their interests and skills, clarify career paths, discover skill gaps, build learning roadmaps, use an AI mentor and track their progress.

> This repository is a working foundation, not a claim that every planned NextStep AI module is complete or publicly deployed. See [`docs/10_FEATURE_STATUS.md`](docs/10_FEATURE_STATUS.md) for the exact implementation boundary.

## Product identity

- Primary initial audience: college students aged approximately 18–22 in Tamil Nadu.
- Secondary audience: colleges and educational institutions.
- Product: public website + authenticated student workspace + future institution/admin experiences.
- Differentiation: explainable career fit ranking, career clarification, skill-gap-based learning plans and continuous profile/progress feedback.
- Core loop: **Understand → Clarify → Rank → Mentor → Guide → Track → Improve**.


## What is in this starter

- Public landing experience and account flows.
- Student profile and skill inventory.
- Reflective career discovery questionnaire (not a validated psychometric test).
- Career catalogue browser and career detail page.
- Versioned preliminary career fit ranking with missing-data handling and explanation.
- Learning roadmap creation and task completion tracking.
- AI Mentor integration point with persistent conversation history; requires a configured LLM provider.
- Opportunity listing and personal application tracker; opportunities must be added with source URLs and checked dates.
- Progress summary.
- FastAPI backend, SQLAlchemy data model, PostgreSQL migration and RLS policy migration.
- Documentation: product, architecture, AI/ranking, security, API, testing, deployment, skills and release status.

Planned modules such as career comparison, complete resource catalogue, project workspace, resume/interview tools, Skill Passport, institution dashboards, mentor workspace and full admin/knowledge-management UI remain clearly marked as planned.

## Architecture

| Layer | Technology |
|---|---|
| Web | Next.js 16, React 19, TypeScript |
| API | Python 3.12, FastAPI, Pydantic |
| ORM / migrations | SQLAlchemy 2, Alembic |
| Database | SQLite locally; PostgreSQL/Supabase in hosted deployments |
| Authentication | Argon2 password hashes + signed expiring API JWTs in this starter |
| AI mentor | Server-side OpenAI-compatible chat completion endpoint (provider-agnostic) |
| Deployment target | Vercel web + Render API + Supabase PostgreSQL |



## Start locally

### Requirements

- Node.js 22+ (Next.js 16 requires Node.js 20.9+; using current Node 22 LTS is suitable).
- Python 3.12+.
- npm.

### API

```bash
cd apps/api
python -m venv .venv
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

### Web

In a second terminal:

```bash
cd apps/web
npm install
# Commit the generated package-lock.json before a production release.
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3000`; API docs are at `http://localhost:8000/docs`.

### Docker Compose

```bash
cd infra
docker compose up --build
```

The sample Docker credentials and JWT secret are for local development only.

## Configure AI Mentor

Add these values to the API environment only:

```env
LLM_BASE_URL=https://your-provider.example/v1
LLM_API_KEY=your-secret-key
LLM_MODEL=your-chat-model
LLM_TIMEOUT_SECONDS=35
```

The endpoint must support the OpenAI-compatible `/chat/completions` contract. If these settings are absent, the mentor returns a configuration error rather than a fake response.

## Career ranking note

The first score weights are hypotheses from the founder's original proposal: interests 25%, skills 25%, aptitude 15%, education 10%, goals 10%, work/lifestyle 10%, and market relevance 5%. The code records an algorithm version, excludes missing factors rather than silently scoring them zero and discloses missing data. These weights are not calibrated or validated. Do not use the resulting number as a prediction of employability or as a reason to limit a student's choices.

Local demo careers are labelled `is_demo=true`. Replace them with reviewed, source-backed career records before a public pilot. No live opportunity feed is bundled.

## Deployment target

- Vercel: set web root directory `apps/web`, add `NEXT_PUBLIC_API_URL`.
- Render: deploy the API Docker service and set `DATABASE_URL`, `JWT_SECRET`, `CORS_ORIGINS` and optional LLM settings.
- Supabase: use managed PostgreSQL only through a dedicated restricted database role; apply migrations and test RLS with that role.

See [`docs/07_DEPLOYMENT.md`](docs/07_DEPLOYMENT.md) and [`infra/supabase/README.md`](infra/supabase/README.md).


## Tests and verification

API unit tests:

```bash
cd apps/api
pytest -q
```

Frontend typecheck/build:

```bash
cd apps/web
npm install
npm run typecheck
npm run build
```

Verification performed for this starter: Python compile checks passed; `pytest -q` reports 5 passing tests; TypeScript/TSX syntax transpilation reports 0 syntax diagnostics across 17 source files. npm dependency installation timed out in the delivery environment, so full `tsc`, ESLint and Next.js production build have not been run. Full PostgreSQL/Supabase RLS, browser E2E, accessibility, performance and hosted deployment tests remain release gates.

## GitHub publishing

A private GitHub repository has been created at `https://github.com/karthik-intro/nextstep-ai`. The repository is intentionally still empty; this source folder has not been pushed. Follow [`PUBLISH_TO_GITHUB.md`](PUBLISH_TO_GITHUB.md) to publish the source as the first commit.

## Project documentation

- [Product Requirements](docs/01_PRODUCT_REQUIREMENTS.md)
- [System Architecture](docs/02_SYSTEM_ARCHITECTURE.md)
- [AI & Career Intelligence](docs/03_AI_CAREER_INTELLIGENCE.md)
- [Data Governance & Security](docs/04_DATA_GOVERNANCE_SECURITY.md)
- [API Reference](docs/05_API_REFERENCE.md)
- [Testing & Release](docs/06_TESTING_RELEASE.md)
- [Deployment Runbook](docs/07_DEPLOYMENT.md)
- [Skills & Documentation](docs/08_SKILLS_AND_DOCUMENTATION.md)
- [Build Roadmap](docs/09_BUILD_ROADMAP.md)
- [Feature Status](docs/10_FEATURE_STATUS.md)

## Official technical references

- [Next.js support policy](https://nextjs.org/support-policy)
- [Next.js 16 upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16)
- [FastAPI SQL database tutorial](https://fastapi.tiangolo.com/tutorial/sql-databases/)
- [FastAPI JWT/password hashing guide](https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/)
- [Vercel Next.js deployment](https://vercel.com/docs/frameworks/full-stack/nextjs)
- [Render FastAPI deployment](https://render.com/docs/deploy-fastapi)
- [Supabase PostgreSQL RLS guide](https://supabase.com/docs/guides/database/postgres/row-level-security)

## Licence

No licence has been selected. Before making the repository public, choose and add an appropriate licence and review third-party assets/dependencies.
