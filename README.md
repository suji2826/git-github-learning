<div align="center">

# 🌿 Git & GitHub — Hands-On Learning Lab

**A practical, command-by-command journey through Git & GitHub — the way real DevOps teams use them.**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu%20(WSL)-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

![Release](https://img.shields.io/github/v/release/suji2826/git-github-learning?style=flat-square&color=blue)
![Last commit](https://img.shields.io/github/last-commit/suji2826/git-github-learning?style=flat-square)
![Repo size](https://img.shields.io/github/repo-size/suji2826/git-github-learning?style=flat-square)

</div>

---

## 📖 About This Repo

This is not a copy-paste notes repo. **Every command in this README was actually run** in Ubuntu (WSL), and the **commit history of this repository is the proof** — merge conflicts, a Pull Request, a squashed rebase, a cherry-picked hotfix, a revert, a reflog recovery and tagged releases are all visible in `git log`.

> 🎯 **Goal:** Understand Git deeply enough to work confidently in a team, handle mistakes without panic, and support CI/CD workflows as a DevOps engineer.

---

## 🗂️ Table of Contents

1. [How Git Works](#-how-git-works)
2. [Environment Setup](#️-environment-setup)
3. [Command Reference](#-command-reference)
   - [Basics](#1-basics)
   - [Branching & Merging](#2-branching--merging)
   - [Remotes & GitHub](#3-remotes--github)
   - [Stash](#4-stash)
   - [Rebase](#5-rebase)
   - [Cherry-pick](#6-cherry-pick)
   - [Undoing Changes](#7-undoing-changes-reset-vs-revert)
   - [Recovery & Debugging](#8-recovery--debugging)
   - [Tags & Releases](#9-tags--releases)
4. [Pull Request Workflow](#-pull-request-workflow)
5. [Branching Strategies](#-branching-strategies)
6. [This Repo's History, Explained](#-this-repos-history-explained)
7. [Real Problems I Faced & How I Fixed Them](#-real-problems-i-faced--how-i-fixed-them)
8. [Screenshots](#-screenshots)
9. [Key Comparisons](#️-key-comparisons)
10. [Best Practices I Follow](#-best-practices-i-follow)
11. [Interview Questions](#-interview-questions)
12. [Quick Cheat Sheet](#-quick-cheat-sheet)

---

## 🧠 How Git Works

Git tracks changes across **three local areas** plus a **remote**:

```mermaid
flowchart LR
    WD["📝 Working Directory<br/>(files you edit)"]
    SA["📦 Staging Area<br/>(next snapshot)"]
    LR["🗄️ Local Repository<br/>(.git history)"]
    RR["☁️ Remote Repository<br/>(GitHub)"]

    WD -- "git add" --> SA
    SA -- "git commit" --> LR
    LR -- "git push" --> RR
    RR -- "git fetch / git pull" --> LR
    LR -- "git switch / git restore" --> WD
```

| Concept | Meaning |
|---|---|
| **Commit** | A snapshot of the project, identified by a SHA hash (e.g. `e698f6c`) |
| **Branch** | A movable pointer to a commit |
| **HEAD** | Pointer to where you currently are (usually a branch) |
| **Remote** | A hosted copy of the repo (`origin` = default name) |
| **Tag** | A permanent label on a commit (used for releases) |
| **Detached HEAD** | HEAD points directly to a commit/tag instead of a branch |

---

## ⚙️ Environment Setup

```bash
# Identity (used in every commit)
git config --global user.name "Sujitha S"
git config --global user.email "<github-email>"
git config --global init.defaultBranch main
git config --list

# SSH authentication with GitHub (no passwords on every push)
ssh-keygen -t ed25519 -C "<github-email>"
cat ~/.ssh/id_ed25519.pub        # add this public key in GitHub → Settings → SSH keys
ssh -T git@github.com            # "Hi suji2826! You've successfully authenticated"
```



> 🔐 **Learned:** GitHub no longer accepts account passwords for Git operations — use **SSH keys** or a **Personal Access Token**. Only the `.pub` key is shared; the private key never leaves the machine.

---

## 📚 Command Reference

### 1. Basics

| Command | What it does |
|---|---|
| `git init` | Create a new repository (`.git` folder) |
| `git status` | Show modified, staged and untracked files |
| `git add <file>` / `git add .` | Move changes to the staging area |
| `git commit -m "msg"` | Save staged changes as a snapshot |
| `git log --oneline --graph --all` | Visual, compact history of all branches |
| `git diff` | Unstaged changes |
| `git diff --staged` | Changes that will go into the next commit |
| `git show <commit>` | Details of one commit |
| `git restore <file>` | Discard unstaged changes in a file |
| `git restore --staged <file>` | Unstage a file (keep the changes) |
| `git rm --cached <file>` | Stop tracking a file but keep it locally |

```bash
git init
echo "# Git & GitHub Learning" > README.md
printf ".env\n*.log\nnode_modules/\n" > .gitignore
git add .
git commit -m "chore: initial project setup"
```

**`.gitignore`** keeps secrets and generated files out of history — `.env`, logs, `node_modules/`, `*.tfstate`. A leaked secret in Git history is a real security incident.

---

### 2. Branching & Merging

| Command | What it does |
|---|---|
| `git branch` / `git branch -a` | List local / all branches |
| `git switch -c <branch>` | Create and switch to a new branch |
| `git switch <branch>` | Switch branches |
| `git merge <branch>` | Merge a branch into the current branch |
| `git merge --no-ff <branch>` | Always create a merge commit |
| `git merge --abort` | Cancel a conflicted merge |
| `git branch -d <branch>` | Delete a merged branch |

**Merge conflict — practiced in this repo (`config.txt`):**

```text
<<<<<<< HEAD
Env: production
=======
Env: staging
>>>>>>> feature/deploy-script
```

```bash
# 1. edit the file, keep the correct content, remove the markers
# 2. mark as resolved and finish the merge
git add config.txt
git commit -m "merge: resolve config conflict"
```


> 💡 **Fast-forward vs 3-way merge:** if the target branch has no new commits, Git just moves the pointer forward (fast-forward). If both branches moved, Git creates a merge commit with two parents.

---

### 3. Remotes & GitHub

| Command | What it does |
|---|---|
| `git clone <url>` | Copy a remote repo with full history |
| `git remote -v` | Show connected remotes |
| `git remote add origin <url>` | Connect a local repo to GitHub |
| `git remote set-url origin <url>` | Fix/change a remote URL |
| `git push -u origin main` | Push and set upstream tracking |
| `git fetch` | Download remote changes **without** touching your files |
| `git pull` | `fetch` + `merge` |
| `git pull --rebase` | `fetch` + `rebase` (linear history) |
| `git fetch --prune` | Remove references to deleted remote branches |
| `git push --force-with-lease` | Safe force push — refuses if someone else pushed |
| `git push origin --delete <branch>` | Delete a remote branch |

---

### 4. Stash

Save unfinished work temporarily to switch context (e.g. an urgent bug fix).

```bash
git stash push -u -m "wip monitoring"   # -u includes untracked files
git stash list
git stash pop                            # restore + remove from stash
git stash apply                          # restore, keep in stash
git stash drop stash@{0}
```

---

### 5. Rebase

Replays your commits on top of another base for a clean, linear history.

```bash
git rebase main
git rebase --continue    # after fixing a conflict
git rebase --abort       # cancel
```

**Interactive rebase — practiced here:** squashed `notes 1`, `notes 2`, `notes 3` into one clean commit.

```bash
git rebase -i HEAD~3
# pick   c259825 notes 1
# squash 2c24ffc notes 2
# squash aacb2ed notes 3
git commit --amend -m "docs: add practice notes"
git push --force-with-lease
```


> ⚠️ **Golden rule:** never rebase commits that others already pulled from a shared branch.

---

### 6. Cherry-pick

Apply **one specific commit** to another branch — typically to backport a hotfix to a release branch.

```bash
git switch release/1.0
git cherry-pick f667848
```

> 💡 The cherry-picked commit gets a **new hash** (`f667848` on `main` → `ae2d1ec` on `release/1.0`) because it is a new commit with a different parent.


---

### 7. Undoing Changes (reset vs revert)

| | `git reset` | `git revert` |
|---|---|---|
| How | Moves the branch pointer backwards | Creates a new commit that undoes a previous one |
| History | Rewritten ❌ | Preserved ✅ |
| Safe on shared branches? | No | Yes |
| Use for | Local, unpushed commits | Pushed / production commits |

**Reset modes (`HEAD~1` = one commit back):**

| Mode | Commit | Staging | Working files |
|---|---|---|---|
| `--soft` | removed | changes kept staged | kept |
| `--mixed` (default) | removed | cleared | kept |
| `--hard` | removed | cleared | **deleted** ⚠️ |

```bash
git revert HEAD --no-edit        # practiced: Revert "bad commit"
git reset --soft HEAD~1          # undo commit, keep work staged
```

---

### 8. Recovery & Debugging

| Command | What it does |
|---|---|
| `git reflog` | History of everywhere HEAD has been — recovers "lost" commits |
| `git blame <file>` | Who changed each line and when |
| `git bisect` | Binary search to find the commit that introduced a bug |

```bash
git reflog                       # find the hash before the mistake
git reset --hard <hash>          # bring it back
```


---

### 9. Tags & Releases

| Command | What it does |
|---|---|
| `git tag -a v1.0.0 -m "msg"` | Annotated tag (author, date, message) — used for releases |
| `git tag v1.0.0` | Lightweight tag (just a name) |
| `git tag -a v0.9.1 <commit> -m "msg"` | Tag an older commit / another branch |
| `git push origin v1.0.0` | Push one tag (normal `git push` does **not** push tags) |
| `git push origin --tags` | Push all tags |
| `git tag -d v1.0.0` / `git push origin --delete v1.0.0` | Delete local / remote tag |

**Semantic Versioning — `MAJOR.MINOR.PATCH`**

| Part | Bump when | Example |
|---|---|---|
| MAJOR | Breaking change | `1.4.2 → 2.0.0` |
| MINOR | New backward-compatible feature | `1.4.2 → 1.5.0` |
| PATCH | Bug fix | `1.4.2 → 1.4.3` |

In CI/CD, pushing a tag like `v1.0.0` commonly triggers a release or production deployment pipeline:

```yaml
on:
  push:
    tags: ['v*']
```

This repo has **`v1.0.0`** and **`v1.1.0`** on `main` (both published as GitHub Releases) and **`v0.9.1`** on `release/1.0`.


---

## 🔀 Pull Request Workflow

```mermaid
flowchart LR
    A["git switch main<br/>git pull"] --> B["git switch -c feature/x"]
    B --> C["commit changes"]
    C --> D["git push -u origin feature/x"]
    D --> E["Open PR on GitHub"]
    E --> F{"Review +<br/>CI checks"}
    F -- "changes requested" --> C
    F -- "approved" --> G["Merge PR"]
    G --> H["git switch main<br/>git pull<br/>git branch -d feature/x"]
```

Practiced in this repo with **PR #1 — `feat: add backup script`**.


**Branch protection** (Settings → Branches) for `main`: require a PR before merging, require approvals, require status checks to pass — so nobody pushes untested code directly to production.

---

## 🌳 Branching Strategies

| | GitFlow | GitHub Flow | Trunk-Based |
|---|---|---|---|
| Branches | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | `main` + feature branches | `main` + very short-lived branches |
| Branch lifetime | Days–weeks | Days | Hours–1 day |
| Release style | Scheduled, versioned | Merge to main = deploy | Continuous, with feature flags |
| Best for | Versioned products, mobile apps | Small teams, web apps | CI/CD-heavy DevOps teams |
| Trade-off | Heavy process, more conflicts | Harder for large releases | Needs strong automated tests |

```mermaid
gitGraph
    commit id: "v1.0"
    branch develop
    commit id: "dev work"
    branch feature/login
    commit id: "login UI"
    commit id: "login API"
    checkout develop
    merge feature/login
    branch release/1.1
    commit id: "bump version"
    checkout main
    merge release/1.1 tag: "v1.1"
    checkout develop
    merge release/1.1
```

> 🗣️ **My take:** the right strategy depends on release frequency and team size. For CI/CD with frequent deploys, trunk-based or GitHub Flow with branch protection and automated tests; GitFlow for products with planned, versioned releases.

---

## 🧾 This Repo's History, Explained

```mermaid
gitGraph
    commit id: "e698f6c setup"
    branch feature/deploy-script
    commit id: "6743644 deploy"
    checkout main
    commit id: "c9e0e8a prod env"
    merge feature/deploy-script id: "a3ca0ee conflict fixed"
    branch feature/backup-script
    commit id: "cf8a75b backup"
    checkout main
    merge feature/backup-script id: "5bc1a8b PR 1 merged"
    commit id: "4192958 stash demo"
    commit id: "afedfa4 squashed notes"
    branch release/1.0
    checkout main
    commit id: "f667848 hotfix"
    checkout release/1.0
    cherry-pick id: "f667848 hotfix"
    checkout main
    commit id: "087d32e bad commit"
    commit id: "b2b0147 revert" tag: "v1.0.0"
```

| Commit | What it demonstrates |
|---|---|
| `e698f6c` chore: initial project setup | `init`, `add`, `commit`, `.gitignore` |
| `6743644` + `c9e0e8a` → `a3ca0ee` | Two branches changing the same file → **merge conflict resolved manually** |
| `cf8a75b` → `5bc1a8b` | Feature branch → **Pull Request #1** merged on GitHub |
| `4192958` feat: add monitoring stub | Work saved and restored with **`git stash`** |
| `afedfa4` docs: add practice notes | 3 commits **squashed** with interactive rebase, message fixed with `--amend` |
| `f667848` → `ae2d1ec` | Hotfix **cherry-picked** to `release/1.0` (tagged `v0.9.1`) |
| `087d32e` → `b2b0147` | Bad commit safely undone with **`git revert`** (tagged `v1.0.0`) |
| *(reflog)* | Commits removed by a wrong `reset --hard`, **recovered with `git reflog`** |
| `a1498e2` + `6de734d` → `351d7a0` | Second conflict demo on `app.conf`, **resolved manually** |
| `21f482f` docs: add learning logs | Three `log:` commits **squashed** into one with `rebase -i` |
| `2458219` → `5721f24` | Security patch **cherry-picked** from `main` to `release/1.0` |
| `95f4206` → `fbf0b46` | Debug-mode commit undone with **`git revert`** |
| `861872a` docs: add git tips | Removed with `reset --hard`, **recovered via `reflog`**, tagged `v1.1.0` |

```
git-github-learning/
├── scripts/
│   ├── health.sh      # server health check
│   ├── deploy.sh      # added on a feature branch (merge conflict demo)
│   ├── backup.sh      # added through PR #1
│   ├── hotfix.sh      # cherry-picked to release/1.0
│   └── security-patch.sh  # cherry-picked to release/1.0
├── config.txt         # merge conflict + revert practice
├── app.conf           # second merge conflict practice
├── monitor.sh         # stash practice
├── notes.txt          # interactive rebase practice
├── learning-log.md    # squash practice
├── git-tips.md        # reflog recovery practice
├── git-graph.png      # commit graph screenshot
├── screenshots/       # step-by-step proof of each concept
├── .gitignore
└── README.md
```

---

## 🧯 Real Problems I Faced & How I Fixed Them

The best learning came from things that went wrong:

<details>
<summary><b>1. <code>-bash: suji2826: No such file or directory</code></b></summary>

**Cause:** I typed the placeholder literally — `git@github.com:<suji2826>/repo.git`. Bash treats `<` as input redirection.
**Fix:** removed the angle brackets → `git remote add origin git@github.com:suji2826/git-github-learning.git`
**Lesson:** `<...>` in docs means "replace this", never type it.
</details>

<details>
<summary><b>2. First SSH connection: "authenticity of host can't be established"</b></summary>

**Cause:** first time connecting to github.com over SSH.
**Fix:** verified the fingerprint matched GitHub's official ED25519 fingerprint, typed `yes` → saved to `~/.ssh/known_hosts`. Then generated an ED25519 key and added the public key to GitHub.
**Lesson:** always verify host fingerprints — this is what protects against man-in-the-middle attacks.
</details>

<details>
<summary><b>3. <code>! [rejected] main -> main (fetch first)</code></b></summary>

**Cause:** I merged PR #1 on GitHub, so the remote `main` had a merge commit my local `main` didn't have. Git even said `Your branch is up to date with 'origin/main'` — because that status is based on the **last fetch**, not live data.
**Fix:** `git pull` (fast-forwarded), then continued.
**Lesson:** always pull before push; never `--force` on a shared branch.
</details>

<details>
<summary><b>4. Squash worked, but the commit message didn't change</b></summary>

**Cause:** saved the second rebase editor without editing the combined message.
**Fix:** `git commit --amend -m "docs: add practice notes"` + `git push --force-with-lease` (safe because it's my own branch).
**Lesson:** `--force-with-lease` > `--force` — it refuses to overwrite work you haven't seen.
</details>

<details>
<summary><b>5. <code>fatal: bad revision 'hash'</code></b></summary>

**Cause:** ran `git cherry-pick hash` literally.
**Fix:** got the real hash with `git log main --oneline -1` → `git cherry-pick f667848`.
</details>

<details>
<summary><b>6. Lost commits after a wrong <code>git reset --hard</code> 😱</b></summary>

**Cause:** during the reset demo I reset to the wrong hash and then ran `reset --hard HEAD~1`, which removed the hotfix, bad commit and revert from `main`.
**Fix:** `git reflog` → found `Revert "bad commit"` → `git reset --hard b2b0147` → everything back → pushed.
**Lesson:** local commits are almost never truly lost — reflog keeps them (~90 days by default). Double-check the target before `reset --hard`.
</details>

<details>
<summary><b>7. GitHub kept suggesting "Compare & pull request" for <code>release/1.0</code></b></summary>

**Cause:** GitHub suggests a PR for any recently pushed branch with commits not in `main`.
**Decision:** did **not** merge — in GitFlow a release branch stays separate, and the hotfix already existed on `main`.
</details>

---

## 📸 Screenshots

Every screenshot below is from this repository, captured while practicing.

### 1. Setup & First Commit
Initialised the repo, added `.gitignore` and a starter script, and made the first commit.

![Setup & First Commit](screenshots/01-setup.png)

### 2. SSH Authentication with GitHub
Authenticated with GitHub using an ED25519 SSH key and verified the `origin` remote.

![SSH Authentication with GitHub](screenshots/02-ssh-auth.png)

### 3. Merge Conflict
Two branches changed `config.txt`, so Git stopped the merge with a conflict.

![Merge Conflict](screenshots/03-merge-conflict.png)

### 4. Resolving a Conflict
Read the conflict markers in `app.conf`, kept the correct value, and completed the merge commit.

![Resolving a Conflict](screenshots/04-conflict-resolved.png)

### 5. Pull Request Merged on GitHub
Feature branch pushed, PR #1 opened and merged into `main`, branch deleted after merge.

![Pull Request Merged on GitHub](screenshots/05-pull-request.png)

### 6. Stash
Shelved unfinished work with `git stash`, got a clean working tree, then restored it with `stash pop`.

![Stash](screenshots/06-stash.png)

### 7. Interactive Rebase (Squash)
Squashed three `log:` commits into one clean commit with `git rebase -i HEAD~3`.

![Interactive Rebase (Squash)](screenshots/07-rebase-squash.png)

### 8. Cherry-pick a Fix
Copied a security patch from `main` to `release/1.0`. Same message, new hash (`2458219` → `5721f24`).

![Cherry-pick a Fix](screenshots/08-cherry-pick.png)

### 9. Revert a Bad Commit
Undid a mistake safely with `git revert`, keeping history intact.

![Revert a Bad Commit](screenshots/09-revert.png)

### 10. Reflog Recovery
Deleted a commit with `reset --hard`, found it in `git reflog`, and brought it back.

![Reflog Recovery](screenshots/10-reflog-recovery.png)

### 11. Annotated Tags
Release tags following semantic versioning, including a patch tag on `release/1.0`.

![Annotated Tags](screenshots/11-tags.png)

### 12. GitHub Releases
Published `v1.0.0` and `v1.1.0` as GitHub Releases from the tags.

![GitHub Releases](screenshots/12-github-release.png)

### 13. Final Commit Graph
The full history in one view: branches, merges, PR, cherry-picks, reverts and tags.

![Final Commit Graph](git-graph.png)

---

## ⚖️ Key Comparisons

| A | B | Difference |
|---|---|---|
| `git fetch` | `git pull` | fetch only downloads; pull = fetch + merge |
| `git merge` | `git rebase` | merge preserves history + merge commit; rebase rewrites into a straight line |
| `git reset` | `git revert` | reset rewrites history (local); revert adds an undo commit (shared) |
| `git stash pop` | `git stash apply` | pop removes the stash; apply keeps it |
| lightweight tag | annotated tag | annotated stores author, date, message — use for releases |
| `--force` | `--force-with-lease` | lease refuses if the remote changed since your last fetch |
| `git switch` | `git checkout` | switch is the modern, branch-only command; checkout does many things |
| Git | GitHub | Git = version control tool; GitHub = hosting + PRs, Actions, Releases, Issues |

---

## ✅ Best Practices I Follow

- **Conventional Commits** — `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`
- Small, focused commits with clear messages
- One feature = one branch: `feature/...`, `fix/...`, `hotfix/...`, `release/...`
- `git pull` before starting work and before pushing
- Never commit secrets — `.gitignore` first; if a secret leaks, **rotate it immediately**, then clean history
- Never rewrite history on shared branches; use `revert`
- Protect `main` with required PR reviews and status checks
- Tag every release with semantic versioning

---

## 🎤 Interview Questions

<details>
<summary><b>Click to expand 15 questions I prepared</b></summary>

1. **Git vs GitHub?** — Git is a distributed version control system; GitHub hosts Git repos and adds PRs, Actions, Issues and Releases.
2. **fetch vs pull?** — fetch downloads only; pull = fetch + merge.
3. **merge vs rebase?** — merge keeps history with a merge commit; rebase creates linear history by rewriting commits.
4. **reset vs revert?** — reset moves the branch pointer (rewrites history); revert creates a new undo commit (safe for shared branches).
5. **Three reset modes?** — `--soft` keeps staged, `--mixed` keeps unstaged, `--hard` discards everything.
6. **How do you resolve a merge conflict?** — open the file, keep the correct code, remove markers, `git add`, then `git commit` / `git rebase --continue`.
7. **What is `git stash`?** — temporarily shelves uncommitted changes.
8. **When do you use cherry-pick?** — to apply a specific commit (e.g. a hotfix) to another branch.
9. **Lightweight vs annotated tags?** — annotated tags store metadata and are used for releases.
10. **What is detached HEAD?** — HEAD points to a commit instead of a branch; create a branch to keep work.
11. **How do you recover a deleted commit?** — `git reflog`, then `git reset --hard <hash>` or `git switch -c recover <hash>`.
12. **Push rejected — what now?** — `git pull` (or `--rebase`), resolve conflicts, push again; no force on shared branches.
13. **A secret was committed — what do you do?** — rotate/revoke it first, then remove it from history (`git filter-repo` / BFG) and force push.
14. **GitFlow vs trunk-based?** — GitFlow: long-lived branches, scheduled releases. Trunk-based: short branches, daily merges, CI/CD and feature flags.
15. **What is a fast-forward merge?** — when the target has no new commits, Git just moves the pointer; no merge commit.

</details>

---

## ⚡ Quick Cheat Sheet

```bash
# Basics
git init | git clone <url>
git status | git add . | git commit -m "msg"
git log --oneline --graph --all
git diff | git diff --staged

# Branches
git switch -c <branch> | git switch <branch>
git merge <branch> | git branch -d <branch>

# Remote
git remote -v | git fetch | git pull | git push -u origin <branch>
git push --force-with-lease

# History tools
git stash push -m "msg" | git stash pop
git rebase -i HEAD~3
git cherry-pick <hash>
git revert <hash> | git reset --soft|--mixed|--hard HEAD~1
git reflog

# Tags
git tag -a v1.0.0 -m "Release" | git push origin v1.0.0
```

---

## 👩‍💻 Author

**Sujitha S** — B.Tech AI & Data Science · Aspiring DevOps Engineer

[![GitHub](https://img.shields.io/badge/GitHub-suji2826-181717?style=flat-square&logo=github)](https://github.com/suji2826)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sujitha%20Shanmugam-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/sujitha-shanmugam-52175032b)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-orange?style=flat-square&logo=googlechrome&logoColor=white)](https://suji2826.github.io/Sujitha-portfolio.github.io)

<div align="center">

⭐ *If this repo helped you revise Git, consider giving it a star!*

**#LearningInPublic · #DevOps**

</div>
