# Repository Guidelines

## Project Structure & Module Organization
This repository is organized by episode branches instead of a single trunk codebase. The `main` branch currently contains series documentation in `README.md`; implementation assets live in episode branches such as `ep2-persistent-agent`, `ep3-rag-pipeline`, and `ep4-production`.

In episode branches, expect this pattern:
- `workflows/*.json`: n8n workflow exports to import in the UI.
- `docker/`: local self-hosting stack (for example `docker compose` files and `.env.example`).
- Optional setup scripts and integration notes (for example Qdrant setup in Episode 3).

## Build, Test, and Development Commands
Run commands from the active episode branch, not `main`.

- `git checkout ep2-persistent-agent`: switch to an implementation branch.
- `cd docker && cp .env.example .env`: create local environment config.
- `docker compose up -d`: start n8n and dependencies in background.
- `docker compose logs -f n8n`: stream n8n logs during debugging.
- `docker compose down`: stop local stack.

After startup, open `http://localhost:5678` and import workflows from `workflows/*.json`.

## Coding Style & Naming Conventions
Use clear, stable names matching n8n behavior:
- Workflow files: kebab-case and purpose-first (example: `agent-router.json`).
- Environment variables: UPPER_SNAKE_CASE (example: `OPENAI_API_KEY`).
- Keep JSON exports deterministic: remove unused nodes/credentials before commit.

For docs, prefer concise Markdown with short sections and command examples.

## Testing Guidelines
There is no centralized automated test suite on `main`. Validate changes by:
- Starting the target Docker stack successfully.
- Importing modified workflows into n8n without schema errors.
- Running one end-to-end execution per changed workflow path.

If you add scripts, include a runnable verification command in the branch README.

## Commit & Pull Request Guidelines
Current history uses short, descriptive, sentence-style commits (example: `Initial commit: series README and repo structure`). Follow this pattern:
- `<scope>: <what changed>` or concise sentence-style summary.
- Keep subject lines specific to one logical change.

PRs should include:
- Branch/episode scope (for example `ep4-production`).
- What changed and why.
- Manual validation steps (commands run, workflow import/execution result).
- Screenshots only when UI behavior or node wiring changed.

## Security & Configuration Tips
Never commit `.env` or real API keys. Use `.env.example` placeholders only. Rotate exposed keys immediately and update related branch docs if configuration requirements change.
