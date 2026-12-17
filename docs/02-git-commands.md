# Git Commands

Run Git commands in a terminal opened inside your project folder. Replace text in angle brackets, such as `<file>`, with your own value; do not type the angle brackets unless they are part of the example.

## Configure Your Name and Email

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Purpose: set the name and email recorded in commits. `--global` applies to your user account on this computer. Use the email associated with your GitHub account if you want GitHub to associate your commits with it. These settings do not sign you in to GitHub.

## Start or Get a Repository

| Command | Syntax | Purpose | Example |
| --- | --- | --- | --- |
| `git init` | `git init` | Start tracking the current folder as a new local repository. | `git init` |
| `git clone` | `git clone <url>` | Copy a remote repository, including its history, to your computer. | `git clone https://github.com/octocat/hello-world.git` |

Use `git init` for a new local project. Use `git clone` when the repository already exists remotely.

## Check and Prepare Changes

| Command | Syntax | Purpose | Example |
| --- | --- | --- | --- |
| `git status` | `git status` | Show the current branch and changes that are untracked, modified, or staged. | `git status` |
| `git add` | `git add <file>` or `git add .` | Put selected changes into the staging area. | `git add README.md` |
| `git diff` | `git diff` | Show unstaged changes compared with the last commit. | `git diff` |
| `git diff --staged` | `git diff --staged` | Show staged changes compared with the last commit. | `git diff --staged` |

`git add .` stages changes under the current folder. Review `git status` and the diff before committing, especially when using this form.

## Save and Inspect History

| Command | Syntax | Purpose | Example |
| --- | --- | --- | --- |
| `git commit` | `git commit -m "<message>"` | Save staged changes as a local checkpoint. | `git commit -m "Add contact page"` |
| `git log` | `git log` | Show commit history. | `git log --oneline` |
| `git show` | `git show <commit>` | Show details for a commit; omitting the ID shows the latest commit. | `git show` |

Commit messages should describe the change, for example `Fix header spacing`, not just `changes`.

## Branch Commands

| Command | Syntax | Purpose | Example |
| --- | --- | --- | --- |
| `git branch` | `git branch` | List local branches; the current branch has `*`. | `git branch` |
| `git switch` | `git switch <branch>` | Switch to an existing branch. | `git switch main` |
| `git switch -c` | `git switch -c <new-branch>` | Create a branch and switch to it. | `git switch -c add-search` |
| `git branch -d` | `git branch -d <branch>` | Delete a branch Git considers merged. | `git branch -d add-search` |

Read [Branching and Merging](05-branching-and-merging.md) before merging or deleting work.

## Share Changes with a Remote

| Command | Syntax | Purpose | Example |
| --- | --- | --- | --- |
| `git remote -v` | `git remote -v` | List configured remote names and URLs. | `git remote -v` |
| `git remote add` | `git remote add <name> <url>` | Connect a name, commonly `origin`, to a remote repository. | `git remote add origin https://github.com/your-name/demo.git` |
| `git fetch` | `git fetch <remote>` | Download remote updates without merging them into the current branch. | `git fetch origin` |
| `git pull` | `git pull <remote> <branch>` | Fetch updates and integrate them into the current branch. | `git pull origin main` |
| `git push` | `git push <remote> <branch>` | Send local commits to a remote branch. | `git push -u origin main` |

The first push with `-u` sets an upstream branch, making later `git push` and `git pull` commands shorter in many cases. You may need to authenticate with the hosting service before pushing.

## Undo Carefully

| Command | Syntax | Purpose | Example |
| --- | --- | --- | --- |
| `git restore` | `git restore <file>` | Discard unstaged changes in a file, restoring it from the index. | `git restore notes.txt` |
| `git restore --staged` | `git restore --staged <file>` | Remove a file from staging while keeping its working-directory changes. | `git restore --staged notes.txt` |

The first command can permanently discard uncommitted edits to that file. Check `git status` and save a copy of important work before using commands that discard changes.

## A Small First-Commit Example

```bash
mkdir my-first-project
cd my-first-project
git init
```

Create a file named `README.md` in the folder, then run:

```bash
git status
git add README.md
git diff --staged
git commit -m "Add project README"
git log --oneline
```

This example creates and saves a local commit. It does not create a GitHub repository or push anything online.
