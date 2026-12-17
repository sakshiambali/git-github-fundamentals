# Git Cheat Sheet

Replace placeholders such as `<file>` and `<branch>` with your own names. Run commands from inside the project folder.

## Setup and Repository

| Command | What it does | Example |
| --- | --- | --- |
| `git config --global user.name "Your Name"` | Sets the name recorded in commits. | `git config --global user.name "Asha Kumar"` |
| `git config --global user.email "you@example.com"` | Sets the commit email. | `git config --global user.email "asha@example.com"` |
| `git init` | Starts a local repository in the current folder. | `git init` |
| `git clone <url>` | Copies a remote repository locally. | `git clone https://github.com/user/demo.git` |

## Inspect and Stage

| Command | What it does | Example |
| --- | --- | --- |
| `git status` | Shows branch and file states. | `git status` |
| `git diff` | Shows unstaged edits. | `git diff` |
| `git diff --staged` | Shows changes prepared for commit. | `git diff --staged` |
| `git add <file>` | Stages a selected file. | `git add README.md` |
| `git add .` | Stages changes below the current directory. Review status first. | `git add .` |

## Commit and History

| Command | What it does | Example |
| --- | --- | --- |
| `git commit -m "<message>"` | Commits staged changes locally. | `git commit -m "Add setup instructions"` |
| `git log --oneline` | Shows a compact commit history. | `git log --oneline` |
| `git show` | Shows the latest commit and its changes. | `git show` |

## Branches and Merging

| Command | What it does | Example |
| --- | --- | --- |
| `git branch` | Lists local branches. | `git branch` |
| `git switch <branch>` | Switches to an existing branch. | `git switch main` |
| `git switch -c <branch>` | Creates and switches to a branch. | `git switch -c fix-footer` |
| `git merge <branch>` | Merges the named branch into the current branch. | `git merge fix-footer` |
| `git branch -d <branch>` | Deletes a branch Git considers merged. | `git branch -d fix-footer` |

## Remotes and GitHub

| Command | What it does | Example |
| --- | --- | --- |
| `git remote -v` | Lists remote names and URLs. | `git remote -v` |
| `git remote add origin <url>` | Adds a remote named `origin`. | `git remote add origin https://github.com/user/demo.git` |
| `git fetch origin` | Downloads remote updates without integrating them. | `git fetch origin` |
| `git pull origin main` | Fetches and integrates updates into the current branch. | `git pull origin main` |
| `git push -u origin main` | Pushes a branch and sets its upstream. | `git push -u origin main` |

## Undo and Recovery

| Command | What it does | Example |
| --- | --- | --- |
| `git restore <file>` | Discards unstaged edits to a file. This can lose work. | `git restore draft.txt` |
| `git restore --staged <file>` | Unstages a file but keeps its edits. | `git restore --staged draft.txt` |
| `git merge --abort` | Attempts to cancel a merge in progress. | `git merge --abort` |

Before an undo command, run `git status` and make sure you understand what will be discarded. For a step-by-step explanation of the areas and commands, read [Git Workflow](03-git-workflow.md) and [Git Commands](02-git-commands.md).
