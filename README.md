<div align="center">

```
╔══════════════════════════════════════════════════════════════════════╗
║                                                                      ║
║    ██████╗ ██╗████████╗    ███╗   ███╗ █████╗ ███████╗████████╗     ║
║   ██╔════╝ ██║╚══██╔══╝    ████╗ ████║██╔══██╗██╔════╝╚══██╔══╝     ║
║   ██║  ███╗██║   ██║       ██╔████╔██║███████║███████╗   ██║         ║
║   ██║   ██║██║   ██║       ██║╚██╔╝██║██╔══██║╚════██║   ██║         ║
║   ╚██████╔╝██║   ██║       ██║ ╚═╝ ██║██║  ██║███████║   ██║         ║
║    ╚═════╝ ╚═╝   ╚═╝       ╚═╝     ╚═╝╚═╝  ╚═╝╚══════╝   ╚═╝         ║
║                                                                      ║
║              ✦  Ultimate DevOps Edition  ✦                           ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
```

# 🔥 Ultimate Git Cheat Sheet — DevOps Edition

[![Git](https://img.shields.io/badge/Git-2.x-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com)
[![DevOps](https://img.shields.io/badge/DevOps-Ready-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white)](https://github.com)
[![CI/CD](https://img.shields.io/badge/CI%2FCD-Compatible-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Author](https://img.shields.io/badge/Author-Krishna%20Yada-blueviolet?style=for-the-badge&logo=github)](https://github.com)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-ff6b6b?style=for-the-badge)](CONTRIBUTING.md)
[![Maintained](https://img.shields.io/badge/Maintained-Yes-22c55e?style=for-the-badge)](https://github.com)

> **Crafted by [Krishna Yada](https://github.com) — Senior Linux Administrator & DevOps Engineer**
> 
> A battle-tested Git reference for SysAdmins, DevOps Engineers & SREs.  
> Every command includes a **real-world example** — no guessing, just shipping.

</div>

---

## 📑 Table of Contents

| # | Section | Description |
|---|---------|-------------|
| 01 | [⚙️ Configuration](#️-01--configuration) | Identity, aliases, GPG signing |
| 02 | [📦 Repository Setup](#-02--repository-setup) | Init, clone, sparse checkout |
| 03 | [📂 Staging & Working Tree](#-03--staging--working-tree) | Add, remove, move, diff |
| 04 | [💾 Committing](#-04--committing) | Commit, amend, sign, fixup |
| 05 | [🌿 Branching](#-05--branching) | Create, list, rename, delete |
| 06 | [🔀 Merging & Rebasing](#-06--merging--rebasing) | Merge, rebase, squash |
| 07 | [🍒 Cherry-Pick](#-07--cherry-pick) | Apply specific commits |
| 08 | [🌐 Remotes](#-08--remotes) | Origin, upstream, multi-remote |
| 09 | [⬆️ Push & Pull](#️-09--push--pull) | Sync, force-push safely |
| 10 | [🏷️ Tags & Releases](#️-10--tags--releases) | Lightweight, annotated, signed |
| 11 | [📦 Stashing](#-11--stashing) | Save, restore, manage stashes |
| 12 | [🔍 Logging & Inspection](#-12--logging--inspection) | Log, blame, bisect, show |
| 13 | [↩️ Undoing & Recovery](#️-13--undoing--recovery) | Reset, revert, reflog rescue |
| 14 | [🔧 Submodules](#-14--submodules) | Add, update, remove |
| 15 | [📁 Worktrees](#-15--worktrees) | Multiple checkouts |
| 16 | [🧹 Maintenance & Hygiene](#-16--maintenance--hygiene) | GC, clean, prune |
| 17 | [🔐 Security & Signing](#-17--security--signing) | GPG, SSH signing, hooks |
| 18 | [🚀 DevOps & CI/CD Patterns](#-18--devops--cicd-patterns) | Git Flow, release strategy |
| 19 | [⚡ Power Aliases](#-19--power-aliases) | Productivity boosters |
| 20 | [📋 Best Practices](#-20--best-practices) | Standards & conventions |

---

## ⚙️ 01 · Configuration

> Set up your identity and preferences — Git uses this for every commit you make.

```bash
# ── Identity ──────────────────────────────────────────────────────────────────
git config --global user.name  "Krishna Yada"
# Example: Your name appears in git log as author
git config --global user.email "krishna@company.com"
# Example: Email tied to GitHub account for contribution graph

# ── Editor & Diff Tool ────────────────────────────────────────────────────────
git config --global core.editor "vim"
# Example: Opens vim when you run `git commit` without -m
git config --global core.editor "code --wait"
# Example: Opens VS Code for commit messages (recommended for beginners)
git config --global diff.tool vimdiff
git config --global merge.tool vimdiff
# Example: `git mergetool` opens vimdiff for conflict resolution

# ── Default Branch ────────────────────────────────────────────────────────────
git config --global init.defaultBranch main
# Example: `git init` now creates 'main' instead of 'master'

# ── Line Endings (cross-platform teams) ──────────────────────────────────────
git config --global core.autocrlf input       # macOS / Linux
git config --global core.autocrlf true        # Windows
# Example: Prevents "no-diff" noise when Linux devs open Windows files

# ── Credential Caching ────────────────────────────────────────────────────────
git config --global credential.helper cache
# Example: Cache creds for 15 min — no re-typing password on every push
git config --global credential.helper 'cache --timeout=3600'
# Example: Cache for 1 hour (CI/CD session length)

# ── Push Behavior ─────────────────────────────────────────────────────────────
git config --global push.default current
# Example: `git push` only pushes YOUR current branch, not all branches
git config --global pull.rebase true
# Example: `git pull` replays your commits on top of remote — cleaner history

# ── Color Output ──────────────────────────────────────────────────────────────
git config --global color.ui auto
# Example: git status shows red/green colors in terminal

# ── View & Edit Config ────────────────────────────────────────────────────────
git config --list
# Example output: user.name=Krishna Yada, user.email=krishna@company.com ...
git config --list --show-origin
# Example: Shows WHICH config file (global/local/system) each setting came from
git config --global --edit
# Example: Opens ~/.gitconfig in your editor for bulk changes

# ── Repo-Level Override ───────────────────────────────────────────────────────
git config user.email "krishna@client-project.com"
# Example: Work laptop uses company email, but this repo uses client email
```

---

## 📦 02 · Repository Setup

> Initialize a new repo or clone an existing one — the very first thing you do.

```bash
# ── Initialize ────────────────────────────────────────────────────────────────
git init
# Example: Inside ~/projects/my-app — turns the folder into a Git repo

git init my-project
# Example: Creates ~/projects/my-project/ folder AND initializes Git in it

git init --bare /srv/git/myrepo.git
# Example: Server-side bare repo — no working tree, used as a push target
#          ssh krishna@gitserver "git init --bare /srv/git/infra.git"

# ── Clone ─────────────────────────────────────────────────────────────────────
git clone https://github.com/krishnaYada/infra.git
# Example: Downloads the full repo into ./infra/

git clone git@github.com:krishnaYada/infra.git
# Example: SSH clone — no password prompts if SSH key is set up

git clone --depth 1 https://github.com/org/repo.git
# Example: CI pipeline — only fetch the latest snapshot, skips full history
#          Cuts clone time from 3 min → 10 sec on large repos

git clone --branch develop https://github.com/org/repo.git
# Example: Clone only the `develop` branch for a dev environment build

git clone --recurse-submodules https://github.com/org/repo.git
# Example: Repo uses submodules (e.g., shared-lib) — this clones them too

git clone --filter=blob:none https://github.com/org/repo.git
# Example: Blobless clone — downloads history but not file blobs until needed
#          Great for large monorepos (saves 80% clone time)

git clone --mirror https://github.com/org/repo.git
# Example: Full mirror for backup: git clone --mirror https://github.com/org/repo.git /backup/repo.git

# ── Sparse Checkout (large monorepos) ─────────────────────────────────────────
git clone --no-checkout https://github.com/org/monorepo.git
cd monorepo
git sparse-checkout init --cone
git sparse-checkout set services/api infra/terraform
git checkout main
# Example: You only need the `services/api` and `infra/terraform` directories
#          from a 50-service monorepo — don't download the other 48 services
```

---

## 📂 03 · Staging & Working Tree

> Control exactly what goes into each commit — the heart of clean Git history.

```bash
# ── Status & Diff ─────────────────────────────────────────────────────────────
git status
# Example output: modified: src/auth.go, untracked: config/new.yaml

git status -s
# Example output: M  src/auth.go   ?? config/new.yaml  (compact view)

git diff
# Example: Shows line-by-line changes NOT yet staged — what `git add` will capture

git diff --staged
# Example: Shows what's already staged — confirms what's going INTO the commit

git diff HEAD
# Example: All changes (staged + unstaged) vs last commit — full picture

git diff main..feature/login
# Example: See everything your feature branch changed vs main before raising a PR

git diff --stat
# Example output:  src/auth.go | 12 +++---   1 file changed, 6 insertions(+), 6 deletions(-)

git diff --word-diff
# Example: For prose/config files — highlights exact words changed, not whole lines

# ── Add & Stage ───────────────────────────────────────────────────────────────
git add src/auth.go
# Example: Stage only the auth file — leave other changes out of this commit

git add .
# Example: Stage ALL changes in current directory — quick for solo work

git add -p
# Example: Interactive mode — Git shows each hunk, you press y/n to stage it
#          Lets you split one file's changes into two separate commits

git add -u
# Example: Stage ALL tracked file changes + deletions but NOT new untracked files

git rm config/old-secrets.env
# Example: Delete the file AND stage the deletion in one command

git rm --cached .env
# Example: Stop tracking .env (you forgot to .gitignore it) without deleting locally

git mv src/login.go src/auth/login.go
# Example: Rename/move file — Git tracks as rename, not delete+create

# ── .gitignore ────────────────────────────────────────────────────────────────
echo "*.log" >> .gitignore
echo ".env" >> .gitignore
echo "node_modules/" >> .gitignore
# Example: Prevent logs, secrets, and vendor dirs from ever being committed

git rm -r --cached .
git add .
git commit -m "chore: fix .gitignore — untrack previously committed files"
# Example: You added .gitignore AFTER committing node_modules — this fixes it

git check-ignore -v dist/bundle.js
# Example output: .gitignore:5:dist/   dist/bundle.js
#                 Shows WHICH .gitignore rule is blocking the file
```

---

## 💾 04 · Committing

> Write commits that tell a story — your teammates (and future you) will thank you.

```bash
# ── Basic Commit ──────────────────────────────────────────────────────────────
git commit -m "feat(auth): add JWT token refresh endpoint"
# Example: Creates a commit with this message — follows Conventional Commits

git commit -a -m "fix(db): increase connection pool timeout to 30s"
# Example: Skips `git add` for already-tracked files — stages + commits in one

git commit --allow-empty -m "ci: retrigger GitHub Actions pipeline"
# Example: Pipeline got stuck? Force a re-run without changing any code

# ── Amend (rewrite last commit) ───────────────────────────────────────────────
git commit --amend -m "feat(auth): add JWT refresh + revocation endpoint"
# Example: You forgot to mention revocation in the message — rewrite it
# ⚠️  Only amend commits NOT yet pushed to shared branches

git add src/auth.go
git commit --amend --no-edit
# Example: You forgot to add a file to your last commit — add it silently

git commit --amend --author="Krishna Yada <krishna@company.com>"
# Example: Committed with wrong email — fix the author before pushing

# ── Fixup & Autosquash (clean PR history) ─────────────────────────────────────
git commit --fixup abc1234
# Example: Creates a "fixup! feat(auth): add JWT" commit linked to abc1234
#          Use before interactive rebase to clean up messy WIP commits

git rebase -i --autosquash main
# Example: All fixup! commits automatically collapse into their targets
#          Your 8-commit PR history becomes 2 clean commits

# ── Signed Commits (enterprise / open source) ─────────────────────────────────
git commit -S -m "feat: signed release commit"
# Example: GPG signature proves this commit is genuinely from Krishna Yada
git config --global commit.gpgsign true
# Example: Never forget -S again — every commit auto-signed going forward
```

> 💡 **Conventional Commits by Krishna Yada** — Prefix every commit:
> `feat:` `fix:` `docs:` `chore:` `ci:` `refactor:` `perf:` `test:` `build:` `revert:`

---

## 🌿 05 · Branching

> Branches are free in Git — use them liberally. One branch per feature/fix.

```bash
# ── Create & Switch ───────────────────────────────────────────────────────────
git branch feature/JIRA-101-user-login
# Example: Creates branch but stays on current branch

git checkout feature/JIRA-101-user-login
# Example: Switch to the branch you just created

git checkout -b feature/JIRA-101-user-login
# Example: Create AND switch in one command (classic, universally supported)

git switch -c feature/JIRA-101-user-login
# Example: Modern equivalent of checkout -b (Git ≥ 2.23, cleaner UX)

git switch main
# Example: Go back to main — `switch` won't accidentally detach HEAD

git checkout -
# Example: Switch back to the PREVIOUS branch (like `cd -` in bash)
#          Useful when bouncing between main and a feature branch

# ── List ──────────────────────────────────────────────────────────────────────
git branch
# Example output:  * feature/login    main    develop

git branch -r
# Example output:  origin/main  origin/develop  origin/feature/login

git branch -a
# Example: Shows ALL local + remote branches in one view

git branch -v
# Example output:  * feature/login  a1b2c3d feat: add login form

git branch --merged main
# Example: Shows branches already merged into main — safe to delete these

git branch --no-merged main
# Example: Shows branches NOT yet merged — don't delete these!

# ── Rename ────────────────────────────────────────────────────────────────────
git branch -m old-feature new-feature
# Example: Rename a local branch (you're currently on it or specify both names)

git push origin --delete old-feature
git push origin new-feature
# Example: Update the remote after renaming locally

# ── Delete ────────────────────────────────────────────────────────────────────
git branch -d feature/JIRA-101-user-login
# Example: Safe delete — Git refuses if branch has unmerged commits

git branch -D hotfix/temp-debug
# Example: Force delete — you're sure the work is either merged or throwaway

git push origin --delete feature/JIRA-101-user-login
# Example: Delete the remote branch after your PR is merged

# ── Track Remote Branch ───────────────────────────────────────────────────────
git checkout --track origin/feature/payment
# Example: Checkout remote branch AND set up tracking so git pull/push work

git branch --set-upstream-to=origin/main main
# Example: Link local main to origin/main — fixes "no tracking" warnings
```

---

## 🔀 06 · Merging & Rebasing

> Merge for preserving history; rebase for a clean, linear history before PRs.

```bash
# ── Merge ─────────────────────────────────────────────────────────────────────
git checkout main
git merge feature/login
# Example: Merges feature/login into main (fast-forward if no divergence)

git merge --no-ff feature/JIRA-101-login
# Example: Forces a merge COMMIT even if fast-forward is possible
#          Preserves the fact that a feature branch existed — good for audit trails

git merge --squash feature/login
git commit -m "feat(auth): add user login (squashed)"
# Example: Collapses all 12 WIP commits from feature/login into ONE clean commit
#          Keeps main history clean while allowing messy WIP on feature branch

git merge --abort
# Example: Conflict is too complex — bail out and go back to pre-merge state

git mergetool
# Example: Opens your configured merge tool (vimdiff/VS Code) for each conflict

# ── Rebase ────────────────────────────────────────────────────────────────────
git checkout feature/payment
git rebase main
# Example: Replays your feature commits on TOP of latest main
#          Before: main: A-B-C  feature: A-B-D-E
#          After:  main: A-B-C  feature: A-B-C-D'-E'

git rebase -i HEAD~4
# Example: Interactive rebase on your last 4 commits
#          Clean up before opening a PR: squash, reword, reorder commits

git rebase -i main
# Example: Interactive rebase of everything your branch added vs main

git rebase --onto main old-base feature
# Example: Transplant feature branch — it was branched from old-base,
#          re-root it onto main instead

git rebase --continue
# Example: After resolving a conflict mid-rebase, continue replaying commits

git rebase --skip
# Example: The conflicting commit is already in main — skip it

git rebase --abort
# Example: Rebase gone wrong — return to pre-rebase state completely

# ── Interactive Rebase Cheatsheet ──────────────────────────────────────────────
# pick    p → keep commit as-is
# reword  r → keep commit, edit message only
# edit    e → pause rebase to amend the commit
# squash  s → meld into previous commit, combine messages
# fixup   f → meld into previous commit, DISCARD this message
# drop    d → delete this commit entirely
```

---

## 🍒 07 · Cherry-Pick

> Surgically copy specific commits between branches — essential for hotfixes.

```bash
# ── Single Commit ─────────────────────────────────────────────────────────────
git cherry-pick a1b2c3d
# Example: Apply commit a1b2c3d from feature/payment onto your current branch
#          Scenario: Security fix committed on develop needs to go to production NOW

# ── Range of Commits ──────────────────────────────────────────────────────────
git cherry-pick A..B
# Example: Pick commits AFTER A up to B (A excluded)
git cherry-pick A^..B
# Example: Pick commits from A through B (A INCLUDED)
#          e.g., git cherry-pick abc123^..def456

# ── Useful Options ────────────────────────────────────────────────────────────
git cherry-pick -n a1b2c3d
# Example: Stage the changes but DON'T commit — lets you inspect before committing

git cherry-pick -x a1b2c3d
# Example: Appends "(cherry picked from commit a1b2c3d)" to the commit message
#          Great for traceability — you can trace where hotfixes came from

git cherry-pick --signoff a1b2c3d
# Example: Adds "Signed-off-by: Krishna Yada <krishna@company.com>" line

git cherry-pick --abort
# Example: Conflict you can't resolve — back out of the cherry-pick

git cherry-pick --continue
# Example: After resolving conflict — continue applying the commit

# ── Real-World DevOps Hotfix Scenario ─────────────────────────────────────────
# A critical auth bug was fixed on feature/auth — needs to go to main AND release/1.x

git log --oneline feature/auth
# Output: f3a9b2c fix(auth): patch session token expiry bypass  ← this one!
#         d1c4e5a feat(auth): add refresh token rotation

git checkout main
git cherry-pick f3a9b2c -x
# Applies the security fix to main with traceability note

git checkout release/1.x
git cherry-pick f3a9b2c -x
# Applies same fix to the stable release branch

git tag -a v1.4.1 -m "Security: patch session token bypass (CVE-2025-001)"
git push origin main release/1.x --tags
# Done — hotfix deployed to all necessary branches
```

---

## 🌐 08 · Remotes

> Remotes are references to other copies of your repo — origin, upstream, mirror.

```bash
# ── Add & Manage ──────────────────────────────────────────────────────────────
git remote add origin git@github.com:krishnaYada/infra.git
# Example: Link your local repo to GitHub for the first time after git init

git remote add upstream https://github.com/original-org/repo.git
# Example: Fork workflow — upstream = the original repo you forked from

git remote -v
# Example output:
#   origin    git@github.com:krishnaYada/infra.git (fetch)
#   origin    git@github.com:krishnaYada/infra.git (push)
#   upstream  https://github.com/original-org/repo.git (fetch)

git remote show origin
# Example: Detailed info — tracked branches, fetch/push URLs, stale branches

git remote rename origin backup
# Example: Rename before pointing origin to a new server

git remote remove upstream
# Example: No longer contributing back to upstream — clean up the reference

git remote set-url origin git@github.com:krishnaYada/new-repo.git
# Example: Repo was renamed/moved on GitHub — update the URL locally

# ── Fetch & Sync ──────────────────────────────────────────────────────────────
git fetch origin
# Example: Download all new branches/commits from origin — no merge yet

git fetch --all
# Example: Fetch from ALL remotes (origin + upstream + any other)

git fetch --prune
# Example: Fetch + delete local refs to remote branches that no longer exist
#          Run weekly to keep `git branch -r` clean

git fetch upstream main
git checkout main
git merge upstream/main
# Example: Sync your fork with the upstream project to get latest changes

git remote update
# Example: Update ALL remotes at once — same as `git fetch --all`
```

---

## ⬆️ 09 · Push & Pull

> Stay in sync with your team — pull early, push often, force-push carefully.

```bash
# ── Pull ──────────────────────────────────────────────────────────────────────
git pull
# Example: Fetch + merge remote changes into current branch (default behavior)

git pull --rebase
# Example: Fetch + REBASE instead of merge — keeps history linear
#          Your commits appear on top: no ugly "Merge remote-tracking branch" commits
#          Set as default: git config --global pull.rebase true

git pull origin main
# Example: Explicitly pull from origin's main branch

git pull upstream main
# Example: Pull latest from upstream (fork workflow) to stay up to date

# ── Push ──────────────────────────────────────────────────────────────────────
git push origin main
# Example: Push local main to origin

git push -u origin feature/JIRA-101-login
# Example: First push of a new branch — sets tracking so future `git push` works

git push --all origin
# Example: Push ALL local branches to origin (use carefully in team repos)

git push origin --tags
# Example: Push all local tags to origin (annotated tags for releases)

git push origin --follow-tags
# Example: Push commits AND only annotated tags that point to pushed commits

# ── Force Push (safe vs dangerous) ────────────────────────────────────────────
git push --force-with-lease origin feature/login
# ✅ SAFE: Fails if someone else pushed to the branch since your last fetch
#    Example: You rebased locally — push the rewritten history safely

git push --force origin feature/login
# ⚠️  DANGEROUS: Overwrites remote without checking for new commits
#    Example: Only acceptable if you're the ONLY dev on that branch
#    NEVER use on main, develop, release/* branches

# ── Delete Remote Branch / Tag ────────────────────────────────────────────────
git push origin --delete feature/JIRA-101-login
# Example: PR merged — delete the remote feature branch as part of cleanup

git push origin --delete v1.0.0-beta
# Example: Remove a tag that was pushed by mistake
```

> ⚠️ **Krishna's Rule**: Always `--force-with-lease`. If `--force` feels necessary, think twice.

---

## 🏷️ 10 · Tags & Releases

> Tags mark release points — every production deployment should have one.

```bash
# ── Create Tags ───────────────────────────────────────────────────────────────
git tag v1.0.0
# Example: Lightweight tag — just a pointer to current commit, no extra metadata

git tag -a v1.0.0 -m "Release v1.0.0 — General Availability"
# Example: Annotated tag — stores tagger name, date, message
#          Use annotated tags for ALL production releases

git tag -s v2.0.0 -m "Signed release v2.0.0"
# Example: GPG-signed tag — proves release was authorized by Krishna Yada
#          Required in high-security/compliance environments

git tag -a v1.0.0 abc1234 -m "Retroactive tag for v1.0.0"
# Example: Tag a PAST commit — you forgot to tag the release commit at the time

# ── List & Inspect ────────────────────────────────────────────────────────────
git tag
# Example output: v0.9.0  v1.0.0  v1.1.0  v2.0.0

git tag -l "v1.*"
# Example output: v1.0.0  v1.1.0  v1.2.3  — filter by pattern

git show v1.0.0
# Example: Shows tag message, tagger, date, and the tagged commit diff

git describe --tags
# Example output: v1.0.0-14-gabc1234 — version + 14 commits since tag + hash
#                 Perfect for auto-versioning in CI/CD pipelines

git describe --tags --abbrev=0
# Example output: v1.0.0 — just the latest tag name, no extras

# ── Push & Delete ─────────────────────────────────────────────────────────────
git push origin v1.0.0
# Example: Push a single tag to origin

git push origin --tags
# Example: Push ALL tags — run after creating release tags

git push origin --follow-tags
# Example: Push commits + only annotated tags (best practice for releases)

git tag -d v1.0.0-beta
# Example: Delete local tag (e.g., pre-release tag after final tag created)

git push origin --delete v1.0.0-beta
# Example: Remove beta tag from remote after GA release is tagged
```

---

## 📦 11 · Stashing

> Stash is your emergency drawer — save half-done work, context-switch, come back.

```bash
# ── Save Stash ────────────────────────────────────────────────────────────────
git stash
# Example: Your manager wants you on an urgent bug NOW
#          Stash your in-progress OAuth work to switch branches cleanly

git stash push -m "WIP: OAuth2 PKCE implementation"
# Example: Named stash — when you have multiple stashes, names save sanity

git stash push -u -m "WIP: includes new config files"
# Example: -u includes UNTRACKED files — new files you haven't `git add`-ed yet

git stash push -p
# Example: Interactive — choose which HUNKS to stash, not the entire file
#          Stash just the debug lines, keep the feature changes

# ── Restore Stash ─────────────────────────────────────────────────────────────
git stash pop
# Example: Apply most recent stash AND remove it from the stash list
#          Use when you want the stash back and won't need it again

git stash apply stash@{2}
# Example: Apply a SPECIFIC stash but KEEP it in the list
#          Useful when applying the same stash to multiple branches

git stash drop stash@{0}
# Example: Delete a specific stash you no longer need

git stash clear
# Example: Nuclear — wipe ALL stashes (confirm before running!)

# ── Inspect Stashes ───────────────────────────────────────────────────────────
git stash list
# Example output:
#   stash@{0}: WIP: OAuth2 PKCE implementation
#   stash@{1}: WIP: DB migration scripts

git stash show
# Example: Quick summary of files changed in the latest stash

git stash show -p stash@{1}
# Example: Full diff of stash@{1} — review before applying

# ── Branch from Stash ─────────────────────────────────────────────────────────
git stash branch feature/oauth-pkce stash@{0}
# Example: Your stash grew into a real feature — create a branch from it
#          Creates the branch, applies the stash, drops the stash — one command
```

---

## 🔍 12 · Logging & Inspection

> Know your history. Find bugs, blame authors, bisect regressions in seconds.

```bash
# ── Log Views ─────────────────────────────────────────────────────────────────
git log
# Example: Full history with author, date, full message

git log --oneline
# Example output:  a1b2c3d feat(auth): add JWT refresh
#                  d4e5f6g fix(db): connection pool timeout

git log --oneline --graph --all --decorate
# Example: Visual ASCII branch graph — see all branches and merges at a glance
#          Krishna's most-used log command in daily work

git log -n 10
# Example: Last 10 commits — quick recent history check

git log --since="3 days ago"
git log --since="2025-01-01" --until="2025-06-01"
# Example: Date-filtered log — what happened during the incident window?

git log --author="Krishna"
# Example: Filter commits by author name (partial match works)

git log --grep="hotfix"
# Example: Search commit messages — find all hotfix commits

git log -S "connectTimeout"
# Example: Pickaxe search — find commits where "connectTimeout" was added/removed
#          Great for: "when did this function disappear from the codebase?"

git log -G "func.*Auth.*"
# Example: Regex pickaxe — find commits where code matching the pattern changed

git log --diff-filter=A -- "*.tf"
# Example: Show commits that ADDED Terraform files (A=Added, D=Deleted, M=Modified)

git log main..feature/login --oneline
# Example: Show commits in feature/login that are NOT in main
#          Use before raising a PR to review exactly what you're merging

git log --format="%h | %an | %ar | %s"
# Example output: a1b2c3d | Krishna Yada | 2 hours ago | feat: add healthcheck

# ── Blame & Code Archaeology ──────────────────────────────────────────────────
git blame src/auth.go
# Example: See who wrote every line — column format: hash | author | date | line

git blame -L 40,60 src/auth.go
# Example: Blame only lines 40-60 — focus on the suspicious function

git grep "TODO" -- "*.go"
# Example: Find all TODO comments in Go files (faster than grep in large repos)

git grep -n "connectTimeout" $(git rev-parse HEAD)
# Example: Search working tree at HEAD — shows file:line numbers

# ── Bisect — Binary Search for Regressions ────────────────────────────────────
git bisect start
git bisect bad                          # current commit is broken
git bisect good v2.1.0                  # last known good release
# Git checks out the midpoint — run your test, then mark it:
git bisect good                         # this commit is fine → bisect goes newer
git bisect bad                          # this commit is broken → bisect goes older
# Repeat until Git identifies the exact breaking commit
git bisect reset                        # return to HEAD when done

git bisect run ./scripts/test.sh
# Example: Fully automated bisect — script returns 0=good, 1=bad
#          Git finds the culprit commit without you lifting a finger

# ── Show & Inspect Objects ────────────────────────────────────────────────────
git show a1b2c3d
# Example: Full diff + metadata for commit a1b2c3d

git show HEAD:src/auth.go
# Example: Show the content of auth.go AS IT WAS in the last commit
#          Useful: "what did this file look like before my edits?"

git show HEAD~3:docker-compose.yml
# Example: Show docker-compose.yml from 3 commits ago — no checkout needed

git ls-tree -r HEAD --name-only
# Example: List ALL files tracked by Git at HEAD — great for auditing
```

---

## ↩️ 13 · Undoing & Recovery

> Git almost never loses data permanently. Know these commands before you panic.

```bash
# ── Discard Working Directory Changes ────────────────────────────────────────
git restore src/auth.go
# Example: You messed up auth.go and want the last committed version back
#          ⚠️  Irreversible — discards unsaved local edits

git restore --staged src/auth.go
# Example: You `git add`-ed a file by mistake — unstage it (changes kept in WD)

git restore --staged --worktree src/auth.go
# Example: Unstage AND discard changes — back to HEAD state completely

git restore --source=HEAD~2 src/config.yaml
# Example: Restore config.yaml to how it looked 2 commits ago
#          Great for: "revert just this one file to an older state"

# ── Reset ─────────────────────────────────────────────────────────────────────
git reset --soft HEAD~1
# Example: Undo last commit but KEEP changes staged
#          Use when: commit message was wrong, want to re-commit differently

git reset --mixed HEAD~1
# Example: Undo last commit, keep changes in working dir (unstaged)
#          Use when: want to re-stage selectively with `git add -p`
#          This is the DEFAULT: `git reset HEAD~1` is the same

git reset --hard HEAD~1
# Example: Undo last commit and DELETE all changes ⚠️
#          Use when: last commit was completely wrong and you want a clean slate

git reset --hard origin/main
# Example: Nuclear reset — wipe ALL local changes to match remote exactly ⚠️
#          Use when: local branch is hopelessly diverged

# ── Revert — Safe for Shared Branches ────────────────────────────────────────
git revert a1b2c3d
# Example: Creates a NEW commit that undoes a1b2c3d
#          Safe for main/develop — doesn't rewrite history

git revert HEAD~3..HEAD
# Example: Revert the last 3 commits (one revert commit each)

git revert --no-commit HEAD~3..HEAD
git commit -m "revert: roll back broken release v2.3.0"
# Example: Stage all reverts then create ONE combined revert commit

git revert -m 1 abc1234
# Example: Revert a MERGE COMMIT — -m 1 means keep parent 1 (main branch side)
#          Used when a bad feature branch was merged into main

# ── Reflog — The Ultimate Safety Net 🚑 ──────────────────────────────────────
git reflog
# Example: Shows EVERY HEAD movement — even after reset --hard and branch deletes
# Output:  abc123 HEAD@{0}: reset: moving to HEAD~1
#          def456 HEAD@{1}: commit: feat: add payment gateway  ← still accessible!

git reflog show feature/login
# Example: Reflog for a specific branch

git checkout HEAD@{3}
# Example: Go back to exactly how HEAD looked 3 actions ago

git branch recovery-branch HEAD@{2}
# Example: A teammate deleted a branch by mistake — you recover it from reflog! 🚑

git reset --hard HEAD@{1}
# Example: You did `git reset --hard` and regret it — undo the undo

# ── Recover a Deleted File ────────────────────────────────────────────────────
git log --diff-filter=D --oneline -- src/legacy.go
# Example output: f1a2b3c chore: remove legacy auth module  ← found it

git checkout f1a2b3c^ -- src/legacy.go
# Example: Restore legacy.go from the commit just BEFORE it was deleted
git add src/legacy.go && git commit -m "restore: recover legacy.go"
```

---

## 🔧 14 · Submodules

> Submodules pin external repos at a specific commit inside your repo.

```bash
# ── Add Submodule ─────────────────────────────────────────────────────────────
git submodule add https://github.com/krishnaYada/shared-lib.git libs/shared
# Example: Add shared-lib as a submodule in libs/shared/
#          Creates .gitmodules file tracking the mapping

git submodule add -b main https://github.com/org/config-schemas.git schemas
# Example: Pin submodule to the `main` branch (tracks it going forward)

# ── Clone Repo WITH Submodules ────────────────────────────────────────────────
git clone --recurse-submodules https://github.com/krishnaYada/infra.git
# Example: Clone infra repo AND all its submodules in one go
#          Without this flag, submodule directories are empty after clone

# ── Initialize After a Plain Clone ───────────────────────────────────────────
git submodule init
git submodule update
# Example: Forgot --recurse-submodules when cloning? Run these to populate them

git submodule update --init --recursive
# Example: Init AND update all submodules including NESTED ones (submodules of submodules)

# ── Update Submodules to Latest ───────────────────────────────────────────────
git submodule update --remote
# Example: Pull latest commit from each submodule's tracked branch

git submodule update --remote --merge
# Example: Pull latest + merge into local submodule branch

git submodule foreach git pull origin main
# Example: Run `git pull origin main` inside EVERY submodule simultaneously
#          Useful: bulk-update all submodules in a monorepo

# ── Remove a Submodule ────────────────────────────────────────────────────────
git submodule deinit -f libs/shared
rm -rf .git/modules/libs/shared
git rm -f libs/shared
git commit -m "chore: remove shared-lib submodule"
# Example: Full 4-step removal (Git makes submodule removal unnecessarily manual)
```

---

## 📁 15 · Worktrees

> Check out multiple branches simultaneously in different directories — no stashing needed.

```bash
git worktree add ../hotfix-prod release/2.x
# Example: You're deep in feature work on main.
#          Create a SEPARATE directory checked out to release/2.x for a hotfix
#          Both directories share the same .git — no double cloning

git worktree add -b hotfix/CVE-2025-9999 ../security-fix main
# Example: Create new branch hotfix/CVE-2025-9999 based on main
#          Check it out in ../security-fix — fix the CVE without disturbing your work

git worktree list
# Example output:
#   /home/krishna/infra          abc123 [main]
#   /home/krishna/hotfix-prod    def456 [release/2.x]
#   /home/krishna/security-fix   ghi789 [hotfix/CVE-2025-9999]

git worktree remove ../hotfix-prod
# Example: Hotfix is merged — remove the worktree directory and registration

git worktree prune
# Example: Clean up stale worktree registrations (e.g., dir was deleted manually)
```

> 💡 **When to use worktrees**: Reviewing a PR while working on a feature. Fixing a prod hotfix while in the middle of a long refactor. Way faster than `git stash` + checkout.

---

## 🧹 16 · Maintenance & Hygiene

> Keep your repo fast and lean — especially important for large, long-lived projects.

```bash
# ── Clean Untracked Files ─────────────────────────────────────────────────────
git clean -n
# Example: DRY RUN — shows what WOULD be deleted without actually deleting
#          Always run this first before git clean -f

git clean -f
# Example: Remove untracked files (logs, temp files, build artifacts left behind)

git clean -fd
# Example: Remove untracked files AND untracked directories (e.g., node_modules after .gitignore change)

git clean -fdx
# Example: Remove untracked + gitignored files — complete working dir reset
#          Use before a fresh build to ensure clean state (like a CI environment)

# ── Garbage Collection & Optimization ────────────────────────────────────────
git gc
# Example: Compress loose objects, pack refs — speeds up Git operations
#          Git auto-runs this, but run manually after heavy rebasing/force-pushes

git gc --aggressive --prune=now
# Example: Deep compression — takes longer but maximizes space savings
#          Run quarterly on large long-running repos

git prune
# Example: Delete objects no longer referenced — run after rebase/reset workflows

git remote prune origin
# Example: Remove local refs to origin branches that were deleted on the remote
#          After many merged PRs, `git branch -r` gets cluttered without this

git fetch --prune
# Example: Fetch new changes + prune stale remote refs in ONE command
#          Add to your daily morning routine

# ── Repository Stats ──────────────────────────────────────────────────────────
git count-objects -vH
# Example output:  count: 45, size: 2.50 MiB, in-pack: 8203, size-pack: 12.34 MiB
#                  Tells you if repo is growing unusually fast

git shortlog -sn
# Example output:  247 Krishna Yada     83 Jane Smith    21 Bob Lee
#                  Commit count per author — quick team activity snapshot

git rev-list --count HEAD
# Example output: 1847 — total commits in repo history

du -sh .git
# Example output: 156M .git — if this is huge, run git gc --aggressive

# ── Verify & Repair ───────────────────────────────────────────────────────────
git fsck
# Example: Check Git object store integrity — run after disk issues or corruption

git fsck --unreachable
# Example: Find dangling blobs/commits (leftovers from resets/rebases)
#          These are candidates for git prune to clean up
```

---

## 🔐 17 · Security & Signing

> Prove commits are authentically yours. Keep secrets OUT of the repo permanently.

```bash
# ── GPG Commit Signing ────────────────────────────────────────────────────────
gpg --list-secret-keys --keyid-format LONG
# Example output:  sec  rsa4096/3AA5C34371567BD2  2025-01-01
#                  Krishna Yada <krishna@company.com>

git config --global user.signingkey 3AA5C34371567BD2
git config --global commit.gpgsign true
git config --global tag.gpgsign true
# Example: Every commit and tag is now auto-signed — no need for -S flag

git log --show-signature -1
# Example: Verify the signature on the latest commit
# Output includes: "Good signature from Krishna Yada <krishna@company.com>"

# ── SSH Commit Signing (Git ≥ 2.34) ──────────────────────────────────────────
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
# Example: Use SSH key instead of GPG — simpler setup, GitHub supports it
#          No GPG keyring needed — just your existing SSH key

# ── Remove Secrets from History ───────────────────────────────────────────────
# SCENARIO: You accidentally committed AWS keys in config.env

pip install git-filter-repo

git filter-repo --path config.env --invert-paths
# Example: Completely remove config.env from ENTIRE repo history
#          Then rotate your AWS keys immediately — assume they were compromised

git filter-repo --replace-text <(echo 'AKIAIOSFODNN7EXAMPLE==>REDACTED_KEY')
# Example: Scrub a specific secret string from ALL commits and ALL files

# After filter-repo, force push ALL branches:
git push origin --force --all
git push origin --force --tags
# Example: Rewrite remote history — warn teammates to re-clone

# ── Git Hooks (Automate Quality Gates) ────────────────────────────────────────
ls .git/hooks/
# Example: Shows pre-commit.sample, commit-msg.sample etc. — rename to activate

# Pre-commit hook: Block commits with secrets
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/sh
# Krishna Yada — block AWS keys in commits
if git diff --cached | grep -qE 'AKIA[0-9A-Z]{16}'; then
  echo "❌ ERROR: AWS Access Key detected in staged changes. Remove it first."
  exit 1
fi
# Run linting
npm run lint || exit 1
echo "✅ Pre-commit checks passed"
EOF
chmod +x .git/hooks/pre-commit

# Commit-msg hook: Enforce Conventional Commits format
cat > .git/hooks/commit-msg << 'EOF'
#!/bin/sh
MSG=$(cat "$1")
PATTERN="^(feat|fix|docs|chore|ci|refactor|perf|test|build|revert)(\(.+\))?: .{1,72}"
echo "$MSG" | grep -qE "$PATTERN" || {
  echo "❌ Commit message must follow Conventional Commits format"
  echo "   Example: feat(auth): add OAuth2 login"
  exit 1
}
EOF
chmod +x .git/hooks/commit-msg
# Example: Every commit message is now validated automatically
```

---

## 🚀 18 · DevOps & CI/CD Patterns

> Real workflows used in production environments — not textbook theory.

### Git Flow (Enterprise Release Strategy)

```bash
# ── Feature Development ───────────────────────────────────────────────────────
git checkout develop
git checkout -b feature/JIRA-456-rate-limiting
# Work, commit frequently with conventional commits...
git push -u origin feature/JIRA-456-rate-limiting
# Open PR → code review → merge into develop

# ── Release Branch ────────────────────────────────────────────────────────────
git checkout develop
git checkout -b release/2.5.0
# Update version files, CHANGELOG.md
sed -i 's/version = "2.4.0"/version = "2.5.0"/' version.go
git commit -am "chore: bump version to 2.5.0"
# Merge to main (production)
git checkout main
git merge --no-ff release/2.5.0
git tag -a v2.5.0 -m "Release v2.5.0 — Rate limiting & performance improvements"
# Back-merge to develop (keep it in sync)
git checkout develop
git merge --no-ff release/2.5.0
git branch -d release/2.5.0
git push origin main develop --follow-tags

# ── Production Hotfix (Emergency Response) ───────────────────────────────────
git checkout main
git checkout -b hotfix/CVE-2025-1234-auth-bypass
# Apply minimal targeted fix...
git commit -am "fix(auth): patch session token validation bypass [CVE-2025-1234]"
git checkout main
git merge --no-ff hotfix/CVE-2025-1234-auth-bypass
git tag -a v2.4.1 -m "Security: CVE-2025-1234 auth bypass patch"
git checkout develop
git merge --no-ff hotfix/CVE-2025-1234-auth-bypass
git branch -d hotfix/CVE-2025-1234-auth-bypass
git push origin main develop --follow-tags
```

### Trunk-Based Development (Modern High-Velocity Teams)

```bash
# Short-lived branches (< 2 days) merged directly to main
git switch -c feat/TICK-789-add-healthcheck
# Small, focused change...
git commit -m "feat(ops): add /healthz liveness probe endpoint"
git push -u origin feat/TICK-789-add-healthcheck
# PR → 1 reviewer → squash-merge to main → delete branch
git push origin --delete feat/TICK-789-add-healthcheck
```

### Pipeline-Friendly Commands

```bash
# ── CI: Shallow clone for speed ───────────────────────────────────────────────
git clone --depth 1 --branch "$CI_BRANCH" https://github.com/org/repo.git
# Example: GitHub Actions / Jenkins — clone in 5s instead of 90s

# ── Auto-version from tags (Semantic Versioning) ──────────────────────────────
VERSION=$(git describe --tags --always --dirty)
echo "Building image: myapp:${VERSION}"
docker build -t "myapp:${VERSION}" .
# Example output: Building image: myapp:v2.4.0-3-gabc1234
# Dirty working dir: myapp:v2.4.0-3-gabc1234-dirty (caught in CI)

# ── CI gate: only deploy from main ────────────────────────────────────────────
BRANCH=$(git rev-parse --abbrev-ref HEAD)
if [ "$BRANCH" != "main" ]; then
  echo "Not on main — skipping deployment"
  exit 0
fi

# ── Retrigger stuck pipeline ──────────────────────────────────────────────────
git commit --allow-empty -m "ci: retrigger pipeline — runner was flaky"
git push origin main

# ── Monorepo: detect which services changed ───────────────────────────────────
CHANGED=$(git diff --name-only HEAD~1 HEAD | grep "^services/" | cut -d/ -f2 | sort -u)
for SERVICE in $CHANGED; do
  echo "Building and testing: $SERVICE"
  # trigger per-service pipeline
done
# Example: Only rebuild the 2 services that changed — not all 40
```

---

## ⚡ 19 · Power Aliases

Add to `~/.gitconfig` — curated by Krishna Yada:

```ini
[alias]
  # ── Beautiful Log ─────────────────────────────────────────────────────────
  lg     = log --oneline --graph --decorate --all
  # git lg → visual branch graph in terminal

  ll     = log --oneline --stat -10
  # git ll → last 10 commits with changed files

  who    = shortlog -sn --no-merges
  # git who → ranked commit count per author

  # ── Daily Workflow ────────────────────────────────────────────────────────
  co     = checkout
  sw     = switch
  br     = branch -vv
  # git br → branches with tracking info and last commit

  st     = status -sb
  # git st → compact status (M=modified, ??=untracked, A=added)

  ci     = commit
  ca     = commit --amend --no-edit
  # git ca → add staged to last commit without changing message

  unstage = restore --staged .
  # git unstage → undo all git add commands

  discard = restore .
  # git discard → ⚠️  discard ALL working dir changes

  # ── Branch Cleanup ────────────────────────────────────────────────────────
  bclean = "!git branch --merged main | grep -v 'main\\|\\*' | xargs git branch -d"
  # git bclean → delete ALL local branches already merged to main

  gone   = "!git fetch -p && git branch -vv | grep ': gone]' | awk '{print $1}' | xargs git branch -D"
  # git gone → delete local branches whose REMOTE has been deleted
  # Essential after many merged PRs — cleans up automatically

  # ── Diff ──────────────────────────────────────────────────────────────────
  df     = diff --stat
  # git df → file-level diff summary (no line content)

  dc     = diff --cached
  # git dc → diff of staged changes (what's going into next commit)

  # ── Stash ─────────────────────────────────────────────────────────────────
  sl     = stash list
  ss     = stash push -u -m
  # git ss "WIP: oauth work" → named stash with untracked files

  # ── Safe Undo ─────────────────────────────────────────────────────────────
  undo   = reset --soft HEAD~1
  # git undo → undo last commit, keep changes staged

  nuke   = reset --hard HEAD
  # git nuke → ⚠️  discard ALL uncommitted changes

  # ── Remote & Sync ─────────────────────────────────────────────────────────
  pf     = push --force-with-lease
  # git pf → safe force push (the ONLY way to force push)

  sync   = "!git fetch --prune && git rebase origin/main"
  # git sync → fetch latest + rebase current branch onto origin/main

  # ── DevOps Utilities ──────────────────────────────────────────────────────
  retrigger = commit --allow-empty -m "ci: retrigger pipeline"
  # git retrigger → force CI pipeline re-run

  version   = describe --tags --always --dirty
  # git version → current version string for artifact tagging

  root      = rev-parse --show-toplevel
  # git root → print absolute path to repo root (great for scripts)

  aliases   = config --get-regexp alias
  # git aliases → list all your aliases
```

---

## 📋 20 · Best Practices

### Commit Message Standards

| Rule | ✅ Do | ❌ Don't |
|------|-------|----------|
| **Format** | `feat(auth): add OAuth2 PKCE flow` | `fix stuff`, `WIP`, `asdf` |
| **Scope** | `fix(db): increase pool timeout to 30s` | `fixed the thing` |
| **Atomic** | One logical change per commit | 10 unrelated changes in 1 commit |
| **Length** | Subject ≤ 72 chars, body explains WHY | 3-word message, no context |
| **Tense** | Imperative: "add", "fix", "remove" | Past: "added", "fixed" |
| **Branch names** | `feature/JIRA-123-login-page` | `test`, `krishna-branch`, `temp` |
| **Force push** | `--force-with-lease` on own branches only | `--force` on shared branches |
| **Secrets** | `.gitignore` + pre-commit secret scan | Commit `.env`, keys, passwords |

### Branch Protection Rules (GitHub / GitLab / Bitbucket)

```
☑  Require at least 1 PR review before merging
☑  Require CI status checks to pass before merging
☑  Require branches to be up to date with base branch
☑  Require signed commits (GPG/SSH)
☑  Restrict direct push to main/master/release/*
☑  Automatically delete head branches after PR merge
☑  Require linear history (no merge commits from PR)
```

### Commit Message Template (save as `~/.gitmessage`)

```
<type>(<scope>): <summary — imperative, ≤72 chars>

# WHY — explain motivation, not what the code does (git diff does that)
# Reference issues and PRs:

Closes: #
Refs:   JIRA-
```

```bash
git config --global commit.template ~/.gitmessage
# Example: Every `git commit` pre-fills with this template
```

### Git Ignore Templates

```bash
# Generate .gitignore for your stack
curl -s https://www.toptal.com/developers/gitignore/api/go,terraform,node,python,vim > .gitignore
# Example: Generates a comprehensive .gitignore for a Go + Terraform + Node project
```

---

## 📚 Resources

| Resource | URL |
|----------|-----|
| 📖 Official Git Docs | https://git-scm.com/docs |
| 📚 Pro Git Book (Free) | https://git-scm.com/book |
| ✅ Conventional Commits Spec | https://www.conventionalcommits.org |
| 🔧 git-filter-repo (secret removal) | https://github.com/newren/git-filter-repo |
| 🪝 pre-commit Framework | https://pre-commit.com |
| 🌊 GitHub Flow Guide | https://guides.github.com/introduction/flow |
| ✈️  Git Flight Rules (incident recovery) | https://github.com/k88hudson/git-flight-rules |
| 🔍 gitignore Templates | https://www.toptal.com/developers/gitignore |
| 📊 Semantic Versioning | https://semver.org |

---

<div align="center">

---

### ✦ Created & Maintained by

```
╔═══════════════════════════════════════════════════╗
║                                                   ║
║    👨‍💻  Krishna Yada                             ║
║                                                   ║
║    Senior Linux Administrator                    ║
║    & DevOps Engineer                              ║
║                                                   ║
║    ☁️  Cloud  |  🐳 Containers  |  🔧 Automation   ║
║                                                   ║
╚═══════════════════════════════════════════════════╝
```

[![GitHub](https://img.shields.io/badge/GitHub-Krishna%20Yada-181717?style=for-the-badge&logo=github)](https://github.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Krishna%20Yada-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com)

---

```
┌────────────────────────────────────────────────────────────┐
│                                                            │
│   "A good commit history is documentation that never      │
│    lies. Your code tells you how — your commits tell       │
│    you why."                                               │
│                                                            │
│                          — Krishna Yada                   │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

**⭐ Star this repo if it made you ship faster or saved you from a disaster!**

*If this cheat sheet helped you recover a lost commit, escape a bad merge,*  
*or pass a DevOps interview — you know what to do.* 🚀

---

© Krishna Yada · MIT License · Contributions Welcome via PR

</div>
