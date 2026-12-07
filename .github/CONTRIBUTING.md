# Contributing to TruthGuard

Thanks for helping. This guide explains the project, how tickets work, and the exact steps to take one ticket from start to finish. It is written for people who are new to Git and to open source, so it spells everything out. If something here is unclear, that is a bug in this guide: open an issue.

By contributing you agree that your contribution is licensed under the [MIT License](../LICENSE), like the rest of the project, and that you follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## 1. What we are building

TruthGuard answers questions from a set of documents and shows its evidence. If two documents disagree, it says so. If a document is outdated, it says so. If it cannot find the answer, it says "I don't know" instead of guessing.

The system has four parts that run in order:

```text
Question -> Retriever -> Synthesizer -> Critic -> Resolver -> Answer + evidence
            (find       (draft an      (look for  (decide who
             passages)   answer with    conflicts) wins, if anyone)
                         citations)
```

Read these two documents once (30 minutes) so the ticket names make sense:
- [Initial roadmap](../DOCS/truthguard_intital_roadmap.md)
- [Expansion roadmap](../DOCS/truthguard_expansion_roadmap.md)

## 2. The repo map

| Folder | What lives there |
|---|---|
| `AGENT/` | The "brain": data models (`schemas/`), retriever, synthesizer, critic, resolver, test datasets (`datasets/`) |
| `BACKEND/` | The web API (FastAPI) that the frontend calls, and the database |
| `FRONTEND/` | The website (React) |
| `OPS/` | Docker, database setup, GitHub scripts |
| `DOCS/` | Documentation |

Do not put new files at the top level of the repo. If you are not sure where something goes, ask on the issue.

## 3. Tickets and the board

All planned work is a GitHub issue titled `T<nn>: ...` (a "ticket"). The full list, with waves and dependencies, is in [DOCS/backlog.md](../DOCS/backlog.md). Every ticket belongs to a **role**, which is an area of the code (backend, retrieval, verification, frontend, data and evaluation), **not a person**. Each role has a doc in [DOCS/roles/](../DOCS/roles/) with step-by-step instructions for each of its tickets.

The project board (GitHub -> `cyborgwastaken` -> Projects -> **Virtusa TruthGuard**) shows where every ticket is. A card moves left to right, and **nobody needs to drag cards**: automation moves them.

| Column | Meaning | What moves it |
|---|---|---|
| **Backlog** | Not ready yet; it waits for other tickets | its "Depends on" list |
| **Ready** | Anyone can start it now | everything it depends on was merged (a comment on the issue says so) |
| **In progress** | Someone is working on it | a draft PR that says `Closes #N` (or, for people with write access, pushing a branch named `tNN-...`) |
| **In review** | A PR is open and waiting for review | opening the PR (or marking a draft as ready) |
| **Done** | Reviewed, merged, finished | the maintainer merging the PR |

Each ticket's issue has a **Depends on** line and a **Done when** line. "Done when" is the acceptance test for your PR. If a ticket is still in Backlog, do not start it: the things it needs are not built yet.

## 4. Picking a ticket

**Any Ready ticket is open to anyone.** There are no fixed owners. To avoid two people building the same thing:

1. **Check it is free.** Open the issue. It is taken if it has an assignee, a recent "I'm working on this" comment, or a linked pull request.
2. **Claim it.** Comment on the issue: "I'm working on this." That is all you need to start. The maintainer will assign the issue to you so the board shows it is taken, but you do not have to wait for that.
3. **Show progress.** Open a draft PR early (step 8 below). A claim with no visible progress (no commit, draft PR or comment) for **7 days** lapses: someone else may then take the ticket after asking on the issue. If you have to stop, say so on the issue so someone else can pick it up.
4. **One ticket at a time**, please, until your PR is open.

Tickets labelled `post-hackathon` (T29 to T31) are bigger features without a step-by-step plan yet. Discuss your approach on the issue before writing code. Have an idea or found a bug that is not a ticket? Open an issue first, so we can agree it is wanted before you spend time on it.

## 5. One-time setup

1. Install **Git**, **Python 3.12 or newer**, **Docker Desktop**, and **Node.js 20.19 or newer** (for the frontend). Details in [DOCS/setup.md](../DOCS/setup.md).
2. Tell Git who you are:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your-github-email@example.com"
   ```
3. **Fork** the repo: on https://github.com/cyborgwastaken/truthguard click **Fork**. You now have your own copy, `https://github.com/<you>/truthguard`, which you can push to.
4. Clone your fork and connect it to the original ("upstream"):
   ```bash
   git clone https://github.com/<you>/truthguard.git
   cd truthguard
   git remote add upstream https://github.com/cyborgwastaken/truthguard.git
   ```
5. Set up Python and the database by following [DOCS/setup.md](../DOCS/setup.md), steps 3 to 6. If the tests pass, your setup works.

People with write access to the main repo can skip the fork and push branches to it directly; everything else is the same.

## 6. The ticket loop (do this for every ticket)

Pretend you are working on ticket **T13** (issue #14). Replace names as needed.

**Step 1: Read the ticket.** Description, Depends on, Done when, and the ticket's section in its role doc in [DOCS/roles/](../DOCS/roles/). If anything is unclear, ask on the issue before you start.

**Step 2: Claim it** (section 4).

**Step 3: Get the latest code and make a branch.**
```bash
git checkout main
git pull upstream main
git checkout -b t13-orchestrator
```
Branch name = ticket id + a few words, lowercase, dashes. One branch per ticket. **Never work directly on `main`.**

**Step 4: Do the work.** The role doc says what to build and where the files go. Work in small pieces.

**Step 5: Test it.** New logic comes with tests. Run all of them:
```bash
(cd AGENT && python -m pytest) && (cd BACKEND && python -m pytest)
cd FRONTEND && npm run build   # frontend changes only
```
Do not open a PR with failing tests.

**Step 6: Commit often, with clear messages.**
```bash
git status                       # see what changed
git add path/to/your/files       # add only your files
git commit -m "T13: run the critic after the synthesizer"
```
Start every message with the ticket id. Commit after each meaningful piece, not once at the end. Do not add `Co-Authored-By` or other AI attribution lines.

**Step 7: Push your branch to your fork.**
```bash
git push -u origin t13-orchestrator
```

**Step 8: Open a pull request (PR).** GitHub shows a "Compare & pull request" button after your push. The PR goes from your fork's branch into `cyborgwastaken/truthguard`, branch `main`.
- **Title:** `T13: Orchestrator` (the ticket title).
- **Description:** the form is pre-filled from a template. Keep the first line `Closes #14` (your ticket's issue number): it links the PR to the ticket and moves the card. Fill in what you did, how to check it, and open questions, and tick the checklist.
- **Open it as a draft early** (the arrow next to the button -> *Create draft pull request*). This shows everyone the ticket is in progress. Click **Ready for review** when you are done; the card then moves to In review.
- UI changes need a screenshot.

**Step 9: Handle review comments.** The maintainer will ask for changes. This is normal and not a criticism. Fix the code on the same branch, commit, and `git push`. The PR updates itself. Reply to each comment ("done" or your reasoning).

**Step 10: Merge.** Once approved, the maintainer merges the PR. The card moves to Done by itself, and tickets that were waiting for yours move to Ready. Then update your copy:
```bash
git checkout main
git pull upstream main
git push origin main             # keep your fork's main up to date too
```
Pick your next ticket from section 4.

## 7. Rules that keep us out of trouble

1. **Never push to `main`.** It is protected: every change goes through a PR approved by the maintainer. PRs are merged with "squash", so `main` gets one commit per ticket.
2. **One ticket = one branch = one PR.** Small PRs get reviewed faster.
3. **Pull before you branch** (`git pull upstream main`).
4. **Do not commit secrets.** API keys, passwords, `.env` files never go in git.
5. **Do not commit generated stuff:** `.venv/`, `node_modules/`, `__pycache__/`. The `.gitignore` already covers them.
6. **Do not invent facts in the data.** If a document has no date, leave the date empty rather than making one up. The system relies on this.
7. **Stay inside the ticket.** If you find a bug elsewhere, open an issue rather than fixing it inside your PR.
8. **Shared data models** in `AGENT/truthguard_agent/schemas/` are used by everyone. Propose changes to them on the issue before making them.
9. **Stuck for more than 30 minutes? Ask.** Comment on the issue with what you tried and the exact error text. Asking early is expected.

The full engineering rules (failures must be visible, retrieved text is untrusted, no overclaiming, tests use fake model clients) are in [DOCS/instructions.md](../DOCS/instructions.md). They apply to humans too.

## 8. Common problems

| Problem | Fix |
|---|---|
| `git push` is rejected | Your branch changed elsewhere. Run `git pull`, fix any conflict, push again. Ask if unsure. |
| Merge conflict | Git marks `<<<<<<<` sections in the file. Keep the right lines, delete the markers, `git add` the file, `git commit`. Ask for help the first time. |
| My PR says "This branch is out of date" | `git checkout main && git pull upstream main && git checkout <branch> && git merge main`, then `git push`. |
| `ModuleNotFoundError: truthguard_agent` | Your venv is not active, or `pip install -r requirements.txt` was run from the wrong folder. See [DOCS/setup.md](../DOCS/setup.md). |
| Committed to `main` by mistake | Do not push. Make a branch from where you are (`git checkout -b t13-...`), then reset your `main` to upstream: `git checkout main && git reset --hard upstream/main`. Ask if unsure. |
| Tests pass for you but fail on review | Merge the latest `main` into your branch (row 3) and run them again. |
| The card did not move | Check the PR description contains `Closes #<issue number>`. The board repairs itself hourly. |

## 9. Review: what to expect

The maintainer (@cyborgwastaken) reviews every PR. The checks are:
- Does it meet the ticket's **Done when** line?
- Do the tests pass, and are there tests for the new logic?
- Does it use the shared data models in `AGENT/truthguard_agent/schemas/`?
- Is anything invented, hard-coded, or secret?

Reviewing is also a good way to learn. Read other people's PRs and leave comments; everyone is welcome to.

## 10. Role docs

Step-by-step instructions per ticket, grouped by area:
- [Role 1: Backend and Database](../DOCS/roles/role-1-backend-database.md)
- [Role 2: Retrieval and AI Pipeline](../DOCS/roles/role-2-retrieval-ai.md)
- [Role 3: Verification](../DOCS/roles/role-3-verification.md)
- [Role 4: Frontend](../DOCS/roles/role-4-frontend.md)
- [Role 5: Data, Evaluation and Demo](../DOCS/roles/role-5-data-eval-demo.md)

Using an AI coding agent? Point it at [DOCS/instructions.md](../DOCS/instructions.md) first.
