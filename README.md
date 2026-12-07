# TruthGuard

Multi-agent document verification: sourced answers, contradiction and staleness detection, honest abstention.

TruthGuard is open source under the [MIT License](LICENSE). Contributions are welcome: any open ticket can be taken by anyone.

> **Want to contribute?** Start with [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md): how to pick a ticket, set up, and open a pull request.
>
> **AI coding agents: stop and read [DOCS/instructions.md](DOCS/instructions.md) before doing anything else.**
> It tells you to ask the human which ticket they are working on, which docs to read first, and the rules for this repo.

## Documentation index

| Doc | What it is |
|---|---|
| [DOCS/setup.md](DOCS/setup.md) | Install and run everything on your computer |
| [DOCS/instructions.md](DOCS/instructions.md) | Entry point and rules for AI coding agents |
| [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) | How to contribute: claiming tickets, forks, branches, pull requests, the board |
| [DOCS/roles/](DOCS/roles/) | One doc per area of the code, with step-by-step instructions for each of its tickets |
| [DOCS/maintainer-guide.md](DOCS/maintainer-guide.md) | For the maintainer: reviewing and merging PRs, branch protection, board upkeep |
| [DOCS/progress.md](DOCS/progress.md) | What is done, in flight and blocked right now; decisions and reasons |
| [DOCS/backlog.md](DOCS/backlog.md) | All tickets, waves, dependencies |
| [DOCS/truthguard_intital_roadmap.md](DOCS/truthguard_intital_roadmap.md) | MVP plan: architecture, data contracts, demo scenarios |
| [DOCS/truthguard_expansion_roadmap.md](DOCS/truthguard_expansion_roadmap.md) | Evidence graph, trust reports, benchmark lab, later features |

Project board: GitHub -> cyborgwastaken -> Projects -> Virtusa TruthGuard. Open tickets: [issues](https://github.com/cyborgwastaken/truthguard/issues).

| Folder | Purpose |
|---|---|
| `FRONTEND/` | React UI (chat, evidence graph, trust report, benchmark dashboard) |
| `BACKEND/` | FastAPI service: ingestion, question and evaluation APIs, persistence |
| `AGENT/` | Domain schemas, retriever, synthesizer, critic, resolver, orchestrator, datasets |
| `OPS/` | Docker Compose, database setup, deployment |
| `DOCS/` | Roadmaps, architecture, evaluation methodology |

## Dev setup

Full step-by-step guide: [DOCS/setup.md](DOCS/setup.md). The short version:

```bash
python3.12 -m venv .venv && source .venv/bin/activate && pip install --upgrade pip   # Python 3.12+ (see DOCS/setup.md)
(cd BACKEND && pip install -r requirements.txt)          # also installs ../AGENT in editable mode
docker compose -f OPS/docker-compose.yml up -d           # Postgres on port 5433
(cd BACKEND && alembic upgrade head && python -m pytest)
(cd BACKEND && uvicorn app.main:app --reload)
```

## License

[MIT](LICENSE). By contributing, you agree that your contribution is licensed under the same terms. Please follow the [Code of Conduct](.github/CODE_OF_CONDUCT.md).
