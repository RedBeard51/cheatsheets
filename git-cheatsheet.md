# Git and GitHub Cheat Sheet

Quick reference for everyday Git, GitHub CLI (`gh`), and common fixes.

Placeholders in `<angle brackets>` get replaced with your own values (leave the brackets out).

## Contents

- [One-Time Setup](#one-time-setup)
- [Starting a Repo](#starting-a-repo)
- [Daily Workflow](#daily-workflow)
- [Viewing History and Changes](#viewing-history-and-changes)
- [.gitignore](#gitignore)
- [Undoing Things](#undoing-things)
- [Branches](#branches)
- [Merge Conflicts](#merge-conflicts)
- [Stash](#stash)
- [Pull Requests and Collaboration](#pull-requests-and-collaboration)
- [Rebase](#rebase)
- [Tags and Releases](#tags-and-releases)
- [Authentication](#authentication)
- [Committed a Secret](#committed-a-secret)
- [GitHub CLI Quick Reference](#github-cli-quick-reference)
- [Conventions](#conventions)

---

## One-Time Setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase false          # pull merges by default (predictable for beginners)
git config --list                              # show all settings
```

Line endings (matters when switching between Mac and Windows):

```bash
git config --global core.autocrlf input        # on Mac/Linux
git config --global core.autocrlf true         # on Windows
```

Global ignore file for OS junk like `.DS_Store`:

```bash
echo ".DS_Store" >> ~/.gitignore_global
git config --global core.excludesfile ~/.gitignore_global
```

Install the GitHub CLI:

```bash
brew install gh                                # Mac (Homebrew)
conda install -c conda-forge gh                # Mac (conda alternative)
winget install --id GitHub.cli                 # Windows
```

---

## Starting a Repo

New local project pushed to a new GitHub repo (with `gh`):

```bash
git init
git add .
git commit -m "Initial commit"
gh repo create <repo-name> --public --source=. --remote=origin --push
```

New local project pushed to a repo already created on github.com:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```

Copy an existing repo to your machine:

```bash
git clone https://github.com/<user>/<repo>.git
gh repo clone <user>/<repo>                    # same thing with gh
```

Remotes:

```bash
git remote -v                                  # list remotes
git remote set-url origin <new-url>            # change where origin points
git remote remove origin
```

---

## Daily Workflow

```bash
git status                                     # what changed
git add <file>                                 # stage one file
git add .                                      # stage everything
git commit -m "Add deposit validation"         # commit staged changes
git push                                       # send commits to GitHub
git pull                                       # get and merge remote changes
git fetch                                      # get remote changes without merging
```

First push of a new branch:

```bash
git push -u origin <branch>                    # -u links it, then plain git push works
```

---

## Viewing History and Changes

```bash
git log --oneline                              # compact history
git log --oneline --graph --all                # history with branches drawn
git log -p <file>                              # every change to one file
git show <commit>                              # what one commit changed
git diff                                       # unstaged changes
git diff --staged                              # staged changes (what will be committed)
git diff main..<branch>                        # difference between two branches
git blame <file>                               # who last changed each line
```

---

## .gitignore

Create `.gitignore` before the first commit when possible. Common entries for Java projects:

```gitignore
# Compiled output
bin/
out/
build/
target/
*.class

# IDE
.metadata/
.idea/
*.iml
.vscode/

# OS
.DS_Store
Thumbs.db

# Secrets and environment
.env
*.env
```

Added `.gitignore` after files were already committed:

```bash
git rm -r --cached .                           # untrack everything (files stay on disk)
git add .                                      # re-add, now respecting .gitignore
git commit -m "Remove files covered by .gitignore"
git push
```

Untrack one file or folder only:

```bash
git rm --cached <file>
git rm -r --cached <folder>
```

Check why a file is or isn't ignored:

```bash
git check-ignore -v <file>
```

Templates for most languages: https://github.com/github/gitignore

---

## Undoing Things

Pick based on whether the commit has been pushed.

### Not committed yet

```bash
git restore <file>                             # discard changes to a file (cannot be undone)
git restore --staged <file>                    # unstage, keep the changes
```

### Committed but NOT pushed

```bash
git commit --amend -m "Fixed message"          # fix the last commit message
git add <forgotten-file>
git commit --amend --no-edit                   # add a forgotten file to the last commit
git reset --soft HEAD~1                        # undo last commit, keep changes staged
git reset HEAD~1                               # undo last commit, keep changes unstaged
git reset --hard HEAD~1                        # undo last commit AND delete the changes
```

### Already pushed

```bash
git revert <commit>                            # new commit that reverses an old one (safe)
git push
```

Only if you amended or reset a commit that was already pushed, and nobody else uses the branch:

```bash
git push --force-with-lease                    # safer than --force; refuses if remote has new work
```

### Recover "lost" commits

```bash
git reflog                                     # every place HEAD has been, including after resets
git reset --hard <commit-from-reflog>
```

### Remove untracked files

```bash
git clean -n                                   # preview what would be deleted
git clean -fd                                  # delete untracked files and folders
```

---

## Branches

```bash
git branch                                     # list local branches
git branch -a                                  # include remote branches
git switch -c <branch>                         # create and switch to a new branch
git switch <branch>                            # switch to an existing branch
git merge <branch>                             # merge <branch> into the current branch
git branch -d <branch>                         # delete a merged branch
git branch -D <branch>                         # force delete an unmerged branch
git push origin --delete <branch>              # delete the branch on GitHub
git fetch --prune                              # clean up references to deleted remote branches
git branch -m <new-name>                       # rename the current branch
```

Typical feature branch flow:

```bash
git switch main
git pull
git switch -c feature/<short-description>
# ...work and commit...
git push -u origin feature/<short-description>
gh pr create --fill
```

---

## Merge Conflicts

Git marks conflicts inside the file:

```text
<<<<<<< HEAD
your version
=======
their version
>>>>>>> feature/other-branch
```

To resolve:

1. Edit the file to the version you want and delete the markers.
2. Stage and finish the merge.

```bash
git status                                     # lists conflicted files
git add <file>
git commit                                     # completes the merge
git merge --abort                              # or back out and return to before the merge
```

---

## Stash

Set work aside without committing it, for example to switch branches.

```bash
git stash push -m "half-done layout"           # stash tracked changes
git stash -u                                   # include untracked files
git stash list
git stash pop                                  # reapply most recent and remove it
git stash apply stash@{1}                      # reapply a specific one and keep it
git stash drop stash@{1}
```

---

## Pull Requests and Collaboration

```bash
gh pr create --fill                            # PR from current branch, using commit messages
gh pr create --title "Add login" --body "Adds login form and validation"
gh pr list
gh pr view --web                               # open the PR in the browser
gh pr checkout <number>                        # pull someone's PR branch locally to test it
gh pr merge <number> --squash --delete-branch
```

Keep a feature branch current with main:

```bash
git switch main
git pull
git switch <branch>
git merge main
```

Contributing to someone else's repo (fork workflow):

```bash
gh repo fork <user>/<repo> --clone             # fork, clone, and set up upstream remote
git fetch upstream
git merge upstream/main                        # bring in the original repo's changes
```

---

## Rebase

Replays your commits on top of another branch for a straight-line history. Do not rebase commits other people have already pulled.

```bash
git pull --rebase                              # pull without creating a merge commit
git rebase main                                # move current branch on top of main
git rebase --continue                          # after fixing a conflict during rebase
git rebase --abort                             # cancel and go back
```

---

## Tags and Releases

```bash
git tag -a v1.0.0 -m "First release"
git push origin v1.0.0
git push --tags                                # push all tags
git tag                                        # list tags
gh release create v1.0.0 --generate-notes      # GitHub release from a tag
```

Version format is `MAJOR.MINOR.PATCH` (semantic versioning).

---

## Authentication

### HTTPS (simplest)

```bash
gh auth login                                  # sign in through the browser
gh auth setup-git                              # let git use gh for credentials
gh auth status                                 # check who you're signed in as
```

GitHub does not accept account passwords for Git over HTTPS. Use `gh auth login` or a personal access token.

### SSH

```bash
ssh-keygen -t ed25519 -C "you@example.com"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519 # Mac
gh ssh-key add ~/.ssh/id_ed25519.pub --title "MacBook Pro"
ssh -T git@github.com                          # test the connection
git remote set-url origin git@github.com:<user>/<repo>.git
```

---

## Committed a Secret

1. **Revoke or rotate the key first.** Once pushed, assume it has been seen.
2. Add the file to `.gitignore` and untrack it.
3. To remove it from all history, use `git filter-repo`:

```bash
brew install git-filter-repo
git filter-repo --path .env --invert-paths
git remote add origin <url>                    # filter-repo removes the remote on purpose
git push --force --all
```

---

## GitHub CLI Quick Reference

```bash
gh repo create <name> --private --source=. --remote=origin --push
gh repo view --web                             # open current repo in the browser
gh repo list
gh issue create --title "Bug: ..." --body "..."
gh issue list
gh browse                                      # open repo page for the current folder
```

---

## Conventions

**Commit messages**

- Imperative mood, as if giving a command: `Add overdraft fee`, not `Added overdraft fee`
- Summary line around 50 characters, no period
- Optional body after a blank line explaining why

Conventional Commits prefixes (common on teams):

```text
feat: add random green background option
fix: handle negative withdrawal amount
docs: update README setup steps
refactor: move balance logic into BankAccount
chore: add .gitignore
```

**Branch names**

```text
feature/menu-bar
fix/withdraw-validation
docs/readme-update
```

**Habits**

- `git status` before every commit
- Pull before starting work on a shared branch
- Small commits that each do one thing
- Never commit `.env` files, keys, or passwords
- Every repo gets a `README.md` and a `.gitignore`
