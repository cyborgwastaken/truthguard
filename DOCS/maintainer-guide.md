# Maintainer Guide (for the project lead)

This is your playbook for running the repo: reviewing and merging pull requests (PRs), keeping the board accurate, and handling problems. It is written for cyborgwastaken.

## 1. How the repo is protected

| Setting | Value | What it means |
|---|---|---|
| Branch `main` | protected | Changes must come through a pull request |
| Required approvals | 1, **from a code owner** | `.github/CODEOWNERS` makes you the owner of everything, so only your approval counts. Another contributor's approval does not unlock the merge |
| Stale approvals | dismissed on new commits | If someone pushes after you approved, approve again |
| Conversations | must be resolved | Open review comments block the merge |
| Force pushes, branch deletion | blocked | History of `main` cannot be rewritten |
| Merge method | **squash only** | Each PR becomes one commit on `main`, titled with the PR title (`T03: ...`) |
| Merged branches | deleted automatically | No branch clutter |
| Admin enforcement | **off** | You (an admin) can bypass the rules. Nobody else can |

Because admin enforcement is off, **GitHub will let you push straight to `main`**. Do not. Use a PR for your own work as well. The bypass exists for one reason: you cannot approve your own PR, so for your own tickets you merge with the admin override (section 4).

To view the settings: GitHub -> repo -> Settings -> Branches, or `gh api repos/cyborgwastaken/truthguard/branches/main/protection`.

## 2. Branches: `main` only (and a frozen `dev`)

All work branches from `main` and merges back into `main` through a reviewed PR. There is no integration branch: every ticket would merge twice, conflicts would appear twice, and the second review adds nothing.

`dev` holds a separate end-to-end implementation made in a deadline push (2026-10-23, outside the ticket flow). It is **frozen**: not merged, not maintained, and nobody branches from it. The project continues from `main`, ticket by ticket. `dev` can still be read as a reference for how a ticket could be solved.

Tag known-good versions instead (section 7). **Recommended next step:** a GitHub Actions workflow that runs both test suites on every PR, as a required check, so "tests pass" is enforced rather than trusted. With outside contributors this matters more than before.

## 3. Reviewing a pull request, step by step

You get an email or notification when a PR is opened; CODEOWNERS requests your review automatically. PRs from forks work the same way.

**Step 1: Understand what it should do.** Open the linked issue (the PR says `Closes #N`). Read "Done when". That is your acceptance checklist.

**Step 2: Read the PR page.** Check the title (`T03: <ticket title>`), the description, and the **Files changed** tab. Look at the size. A PR touching unrelated files, or hundreds of lines for a small ticket, should be split.

**Step 3: Run it yourself.** In your terminal:
```bash
gh pr checkout 33                       # replace with the PR number
source .venv/bin/activate
(cd BACKEND && pip install -r requirements.txt && alembic upgrade head)
(cd AGENT && python -m pytest) && (cd BACKEND && python -m pytest)
```
Run anything else the PR says to check (the "How to check it" section). When you are done: `git checkout main`.

**Step 4: Review checklist**
- [ ] Every "Done when" item is met. Can you point to the file or test that proves it?
- [ ] Tests exist for new logic, and they pass.
- [ ] Shared models in `AGENT/truthguard_agent/schemas/` are used, not re-invented. Changing them needs a note on the issue first because other roles depend on them.
- [ ] Nothing is invented: missing metadata stays `None`/`null`/"unknown".
- [ ] Failures are visible (explicit status, no silent success).
- [ ] Retrieved document text is treated as untrusted data.
- [ ] No secrets, `.env`, `.venv`, `node_modules`, or unrelated files.
- [ ] Works on Python 3.12 or newer (the `requires-python` in `AGENT/pyproject.toml`).
- [ ] The change stays inside the ticket.
- [ ] No overclaiming (no trust score, no "better than baseline" without measurements).
- [ ] Commit messages start with the ticket id and have no AI co-author line.

**Step 5: Leave your review.** On the PR: **Files changed -> Review changes**. Comment on specific lines. Be specific and kind: say what to change and why, and mark each as "must fix" or "optional". Then choose:
- **Approve**: ready to merge.
- **Request changes**: must be fixed first.
- **Comment**: questions only.

From the terminal: `gh pr review 33 --approve -b "Looks good, tests pass."` or `gh pr review 33 --request-changes -b "See comments."`

**Step 6: Re-review.** The author fixes and pushes to the same branch; the PR updates itself and your old approval is dismissed. Look at the new commits only, then approve again. Ask the author to click "Resolve conversation" on comments they have addressed (or resolve them yourself once you have checked).

## 4. Merging

When the checklist passes:

1. **Approve** the PR (not for your own PRs, see below).
2. Make sure the PR title is `T<nn>: <ticket title>`. Squash merge uses it as the commit message.
3. Click **Squash and merge** (the only option), or:
   ```bash
   gh pr merge 33 --squash
   ```
4. The branch is deleted automatically and the issue closes because of `Closes #N`.
5. **The board updates itself** (see "Board automation" below): the card moves to **Done** and every ticket whose dependencies are now all Done moves to **Ready**, with a comment tagging its owner. Check that it happened; if not, look at the latest run in the repo's **Actions** tab, and as a fallback:
   ```bash
   OPS/github/move_card.sh 4 done      # issue number, then: backlog | ready | in-progress | in-review | done
   ```
6. **Refresh the progress page** (after the card is in Done):
   ```bash
   python3 OPS/github/update_progress.py
   ```
   It rewrites the status section of `DOCS/progress.md` from the board and lists any ticket that is unblocked but still in Backlog. Add a line to the "Decisions and notes" section if you decided something worth remembering. Commit the file in a small PR (`chore: update progress`).
7. **Unblocking** is automatic (step 5). The progress page lists anything unblocked that is still in Backlog, which means the automation missed it; run the repair pass from the Actions tab (**Board automation -> Run workflow**).
8. **Tell the author** it is merged and what to do next: `git checkout main && git pull`, then start the next ticket.
9. Pull on your machine too: `git checkout main && git pull`.

### Your own PRs

You cannot approve your own PR. Open the PR as usual, run the checks on it, and when satisfied use the admin override: on the PR page click **Merge without waiting for requirements to be met (administrators only)**, or `gh pr merge 33 --squash --admin`. If you would rather have a second pair of eyes on important changes, ask a contributor to read it and comment first. Their approval will not satisfy the rule but their comments are useful.

## 5. When things go wrong

| Situation | What to do |
|---|---|
| Tests fail on the PR | Request changes; paste the failing command and output in the comment |
| Merge conflict ("This branch has conflicts") | The author runs `git checkout main && git pull && git checkout <branch> && git merge main`, fixes the conflict markers, commits, pushes. Walk them through it the first time |
| PR is huge or mixes tickets | Ask the author to split it. One ticket = one PR |
| Author pushed after your approval | The approval was dismissed on purpose. Review the new commits and approve again |
| Wrong things merged | Use GitHub's **Revert** button on the merged PR. It opens a new PR that undoes it; review and merge that. Do not force-push `main` |
| A secret (API key) was committed | Assume it is leaked. **Rotate the key first**, then remove it from the code with a new PR. Rewriting history is a second step and not a substitute for rotating |
| Someone is stuck for a long time | Look at their issue/PR, ask what they tried, and offer help or ask on the issue whether anyone else knows that area |
| Two people need to change the same file | Ask them to coordinate on the issue; the one finishing first merges, the other merges `main` into their branch |
| A ticket's interface needs to change after others started | Discuss on the issue, update the issue text and the role doc in `DOCS/roles/`, and tell everyone affected |

## 6. Keeping the board accurate

The board is the project's shared memory. Each week, or at each wave change:

- Every ticket being worked on is **In progress**, every open PR is **In review**, every merged ticket is **Done**. The automation does this; an hourly repair pass fixes anything it missed. Dragging a card by hand is for exceptions only: the repair pass moves a card to In review only if an open PR closes it, and back to In progress if no open PR does.
- When all tickets of a wave are Done, move the next wave's tickets that are unblocked to **Ready**.
- Bring up tickets that have sat in **In progress** for more than two days without a commit or comment.
- Tickets have no fixed owners (see `.github/CONTRIBUTING.md`, section 4). When someone comments "I'm working on this" on a free ticket, assign the issue to them (`gh issue edit 14 --add-assignee <login>`; GitHub allows assigning anyone who has commented on the issue). The assignee is only a "taken" marker.
- If two people claim the same ticket, the first claim wins; suggest another Ready ticket to the second.
- A claim lapses after **7 days** with no commit, draft PR or comment. Ask on the issue first; if there is no answer within two days, remove the assignee (`gh issue edit 14 --remove-assignee <login>`) and comment that the ticket is free again.
- Label small, well-described tickets `good first issue` so newcomers can find them.
- If the ticket text changes, edit the `T` table in `OPS/github/create_backlog.py` and run `python3 OPS/github/create_backlog.py --reassign` (rewrites the bodies and role labels of open tickets; closed tickets and assignees are left alone).

## 7. Milestones and releases

- Tag known-good versions: `git tag demo-1 && git push origin demo-1`.
- Before the demo: freeze merging (only fixes), run the full setup from [setup.md](setup.md) on a clean clone, run the demo script three times, and tag the result.

## 8. Board automation

`.github/workflows/board-automation.yml` runs `OPS/github/board_sync.py` and keeps the board in step with Git. Nobody has to drag cards.

| Event | Board effect |
|---|---|
| A branch named `tNN-...` is created in this repo (first push; people with write access only) | ticket NN -> **In progress** |
| PR opened, reopened or marked ready, description has `Closes #N` | ticket N -> **In review** |
| PR opened as a draft | ticket N stays/goes **In progress** until it is marked ready |
| PR closed without merging | ticket N -> **In progress** |
| PR merged | ticket N -> **Done**; each Backlog ticket whose dependencies are all Done -> **Ready**, with a comment saying anyone can take it |
| Every hour, or **Run workflow** by hand | repair pass: closed issue -> Done, card state matches open PRs, unblocked -> Ready |

Details worth knowing:
- Only `Closes`, `Fixes` and `Resolves` link a PR to a ticket. **`Refs #N` deliberately moves nothing**, so a follow-up PR for a finished ticket leaves it Done.
- Cards never move backwards by accident: a Done ticket stays Done, and a ticket in review is not dragged back by a new branch.
- Tickets without dependencies (the post-hackathon T29 to T31) are never started automatically.
- **Forks:** a branch pushed to a fork does not reach this repo, so for most contributors the card moves to In progress when they open a **draft PR** (CONTRIBUTING asks them to). PR events from forks do reach the workflow.
- **Security with forks:** the workflow uses `pull_request_target`, which runs with the repo's secrets even for PRs from forks. It is safe because it checks out `main` and only reads the PR description; it never runs code from the PR. Keep it that way: never add a step that checks out or executes the PR's branch in this workflow.
- `DOCS/progress.md` is **not** regenerated automatically (a bot would have to push to the protected `main`). Run `python3 OPS/github/update_progress.py` after merges as before.

### One-time setup (needs you)

A user-owned GitHub Project can only be edited with a personal access token, not with the built-in Actions token.

1. GitHub -> your avatar -> **Settings -> Developer settings -> Personal access tokens -> Tokens (classic) -> Generate new token (classic)**.
2. Name it `truthguard-board`, choose an expiry that covers the project (for example 60 days), and tick **only** the `project` scope. Nothing else.
3. Store it as a repository secret (paste the token when asked; it is not shown again):
   ```bash
   gh secret set PROJECT_TOKEN -R cyborgwastaken/truthguard
   ```
4. Open the board -> **...** (top right) -> **Workflows**. Open **Pull request linked to issue**: either turn it **off** or set its status to **In review**, so it does not fight the automation. Leave **Item closed**, **Pull request merged** and **Item added to project** on.
5. Merge the PR that added the workflow, then run **Actions -> Board automation -> Run workflow** once. A green run means it works.

Who can see the token: any collaborator with write access (not fork contributors) can in principle read repository secrets by writing a workflow. That is why the token has the `project` scope only: the worst case is someone editing the board. Rotate it if you ever remove a collaborator, and replace it before it expires (an expired token makes the runs fail with "PROJECT_TOKEN").

### When it misbehaves

| Symptom | Cause and fix |
|---|---|
| Runs fail with "PROJECT_TOKEN is not set" | The secret is missing; step 3 |
| Runs fail with a permission or 401 error from `gh project` | Token expired or lacks the `project` scope; create a new one and set the secret again |
| Runs fail with "unknown owner type" | `gh` cannot look the project owner up with a `project`-only token. The script uses `--owner @me` to avoid this. If it still happens, edit the token on the tokens page and also tick `read:org` (read-only) |
| Card moved to In review and then back | Another automation: check the board's **Workflows** page (step 4) |
| A card did not move | Open the run in the **Actions** tab (the step summary lists every change). The hourly repair pass will usually fix it; or **Run workflow** now |
| The PR has no `Closes #N` | Edit the PR description; the next hourly pass moves the card, or run it by hand |

Preview what would change without changing anything: `python3 OPS/github/board_sync.py --dry-run --reconcile`. Tests for the rules: `python -m pytest OPS/tests`.

## 9. Quick command reference

```bash
gh pr list                              # open PRs
gh pr view 33 --web                     # open a PR in the browser
gh pr checkout 33                       # get a PR's code locally
gh pr diff 33                           # see the changes in the terminal
gh pr review 33 --approve               # or --request-changes -b "why"
gh pr merge 33 --squash                 # merge (add --admin for your own PRs)
OPS/github/move_card.sh 4 done          # move a card on the board
gh issue list --state open              # remaining tickets
git checkout main && git pull           # always before starting something new
```
