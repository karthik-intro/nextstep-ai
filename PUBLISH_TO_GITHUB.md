# Publish NextStep AI to its private GitHub repository

The private repository has been created:

- Repository: `karthik-intro/nextstep-ai`
- URL: https://github.com/karthik-intro/nextstep-ai
- Visibility: Private
- Initial state: empty

The source archive is separate from GitHub; this guide publishes the extracted folder as the first commit. No existing repository is changed.

## 1. Extract the archive

Extract `nextstep-ai-fullstack-starter.zip` to a folder named `nextstep-ai`. Open a terminal in that folder.

## 2. Confirm Git is installed and initialise the repository

```powershell
git --version
git init
git branch -M main
git remote add origin https://github.com/karthik-intro/nextstep-ai.git
```

If `origin` already exists, use:

```powershell
git remote set-url origin https://github.com/karthik-intro/nextstep-ai.git
```

## 3. Review files and publish

```powershell
git status
git add .
git commit -m "Initial NextStep AI full-stack foundation"
git push -u origin main
```

Complete GitHub authentication in the browser when Git prompts you. Never paste a GitHub password, personal access token or SSH private key into chat or commit it to this repository.

## 4. Verify the initial push

Open https://github.com/karthik-intro/nextstep-ai and confirm that `README.md`, `apps/`, `docs/`, `infra/`, `scripts/` and `.github/` appear. Keep the repository private until the data, security and licence review is complete.

## 5. Before the first hosted deploy

1. Run `npm install` under `apps/web` and commit the generated `package-lock.json`.
2. Run API tests and frontend typecheck/lint/build locally.
3. Provision the Supabase PostgreSQL project and a dedicated restricted runtime database role.
4. Apply Alembic migrations and run RLS allow/deny tests with that runtime role.
5. Deploy the API to Render and the web app to Vercel using `docs/07_DEPLOYMENT.md`.
6. Keep demo career data disabled in production until the career catalogue has reviewed source records.
7. Configure an LLM provider only after reviewing its privacy and data-processing terms.

A Git push does not itself deploy or verify the product.
