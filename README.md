# Git & GitHub Learning

Hands-on practice repo from **Week 1 of my DevOps learning journey**. Every command here was run in Ubuntu (WSL), and the commit history in this repo is the proof. 🚀

## 📚 What I Practiced

| Topic | Commands | Where to see it in this repo |
|---|---|---|
| Git basics | `init`, `add`, `commit`, `log`, `diff`, `.gitignore` | `chore: initial project setup` |
| Branching & merging | `switch -c`, `merge`, `branch -d` | `feat: add deploy script` branch |
| Merge conflict resolution | Manual fix of conflict markers | `merge: resolve config conflict` |
| Remotes & SSH | `remote add`, `push -u`, `pull`, `fetch --prune`, SSH key auth | `origin` on GitHub |
| Pull Request workflow | Feature branch → PR → review → merge | PR #1 `feat: add backup script` |
| Stash | `stash push -u`, `stash list`, `stash pop` | `feat: add monitoring stub` |
| Interactive rebase | `rebase -i HEAD~3` (squash 3 commits into 1) | `docs: add practice notes` |
| Amend + safe force push | `commit --amend`, `push --force-with-lease` | Fixed squashed commit message |
| Cherry-pick | `cherry-pick <hash>` (backport a hotfix) | `fix: add hotfix script` on `release/1.0` |
| Revert | `revert HEAD` (safe undo on a shared branch) | `Revert "bad commit"` |
| Reset & reflog | `reset --hard`, `reflog` (recovered "lost" commits) | Recovered commits on `main` |
| Tags & releases | Annotated tags, semantic versioning, GitHub Releases | `v1.0.0`, `v0.9.1` |

## 🌳 Branches

- `main`: stable branch with all practice work
- `release/1.0`: release branch with a cherry-picked hotfix (GitFlow style)

## 📁 Repo Structure

```
git-github-learning/
├── scripts/
│   ├── health.sh     # server health check
│   ├── deploy.sh     # deploy script
│   ├── backup.sh     # backup script (added via PR)
│   └── hotfix.sh     # hotfix (cherry-picked to release/1.0)
├── config.txt        # used for merge conflict practice
├── monitor.sh        # used for stash practice
├── notes.txt         # used for interactive rebase practice
├── git-graph.png     # commit graph screenshot
├── .gitignore
└── README.md
```

## 💡 Key Learnings

- **merge vs rebase:** merge keeps the full history; rebase gives a clean linear history but rewrites commits.
- **reset vs revert:** use `reset` only for local commits; use `revert` on shared or pushed branches.
- **fetch vs pull:** `fetch` only downloads changes; `pull` = `fetch` + `merge`.
- **Push rejected?** Run `git pull` first and never force push to a shared branch.
- **`git reflog` is a lifesaver.** Commits are rarely truly lost.
- **Branching strategies:** GitFlow suits scheduled releases; trunk-based suits CI/CD.

## 🔍 See the History

```bash
git log --oneline --graph --all
```

![Git commit graph](git-graph.png)

## ⏭️ Next

Week 2: Linux & Shell Scripting 🐧

---
⭐ Part of my #LearningInPublic DevOps journey
