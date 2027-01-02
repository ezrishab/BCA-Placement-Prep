# Git and GitHub Interview Notes

Git is the version-control tool on your computer; GitHub is the website that hosts Git repositories so teams can share code, review changes and track issues. Interviewers ask Git questions to check whether you can work in a team without losing code.

## Core idea: three areas
- **Working directory** — files you are editing right now.
- **Staging area (index)** — changes you have marked with `git add` for the next commit.
- **Repository (.git)** — committed snapshots (history).

A commit is a snapshot of the staged files with a message, author and parent commit. Git stores snapshots, not differences, which is why branching is cheap.

## Everyday commands
```bash
git init                 # start a repo in this folder
git status               # what changed, what is staged
git add file.java        # stage one file (git add . stages all)
git commit -m "Add login validation"
git log --oneline        # short history
git diff                 # unstaged changes; git diff --staged for staged
git clone <url>          # copy a remote repo with full history
git pull                 # fetch + merge from remote
git push                 # upload your commits to remote
```

## Branches and merging
- A branch is just a movable pointer to a commit. `git switch -c feature/login` creates and moves to a new branch.
- Merge combines two branches. If both changed the same lines, Git stops with a **merge conflict** — you edit the file, remove the conflict markers, `git add` it and commit.
- **Rebase** replays your commits on top of another branch for a straight history. Never rebase commits others already pulled.
- Fast-forward merge: the target branch had no new commits, so the pointer simply moves.

## Undoing mistakes (very common interview topic)
| Situation | Command | Safe? |
|---|---|---|
| Discard unstaged edits in a file | `git restore file` | Loses edits |
| Unstage a file, keep edits | `git restore --staged file` | Safe |
| Fix last commit message/files | `git commit --amend` | Only if not pushed |
| Undo a pushed commit | `git revert <hash>` | Safe, adds a new commit |
| Move branch back, keep changes staged | `git reset --soft HEAD~1` | Rewrites history |
| Move back and discard everything | `git reset --hard HEAD~1` | Destructive |
| Temporarily park work | `git stash` / `git stash pop` | Safe |

Rule of thumb: `revert` for shared history, `reset` only for your own unpushed commits.

## Remote and collaboration flow
1. Fork or clone the repository.
2. Create a feature branch, commit small logical changes with clear messages.
3. Push the branch and open a **Pull Request (PR)** on GitHub.
4. Teammates review, CI tests run, then the PR is merged and the branch deleted.
- `origin` is the default name of the remote you cloned from.
- `.gitignore` lists files Git should not track (build output, secrets, IDE files). Never commit passwords or API keys — even deleting them later keeps them in history.

## Interview questions
1. **Git vs GitHub?** Git is the distributed version-control system; GitHub is a hosting/collaboration platform built on Git (PRs, issues, actions).
2. **Merge vs rebase?** Merge keeps both histories with a merge commit; rebase rewrites your commits onto the target for linear history.
3. **What is HEAD?** A pointer to the current commit/branch you are on.
4. **How do you resolve a merge conflict?** Open the conflicted file, choose the correct code between `<<<<<<<`, `=======`, `>>>>>>>`, remove markers, stage and commit.
5. **What does `git pull` do?** `git fetch` (download) followed by merge (or rebase if configured).
6. **How do you undo the last pushed commit?** `git revert HEAD` and push — history stays intact.
7. **What is a detached HEAD?** You checked out a commit directly instead of a branch; new commits there are lost unless you create a branch.

## Practice tasks
- Create a repo, make three commits, and view them with `git log --oneline --graph`.
- Create a branch, change the same line on both branches, and resolve the conflict yourself.
- Practise `git stash`, `git revert` and `git restore --staged` on a throwaway repo.
- Write a `.gitignore` for a Java or Flutter project and explain every line.

## Author

**Rishab Kumar (ezrishab)** — final-year BCA student at CIMAGE Professional College, Patna, Bihar (2024–2027), building with Flutter, Java, React and Python. Open to internships and entry-level IT roles.

- GitHub: https://github.com/ezrishab
- LinkedIn: https://www.linkedin.com/in/ezrishab/
- Instagram: https://www.instagram.com/ezrishab/
- Portfolio: https://ezrishab.github.io/
- Google Developer: https://g.dev/ezrishab
