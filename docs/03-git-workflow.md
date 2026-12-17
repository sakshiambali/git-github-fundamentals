# Git Workflow

Git has three main local areas and can also exchange work with a remote repository.

## The Four Places to Know

| Place | Meaning |
| --- | --- |
| Working directory | The files in your project folder that you can edit. |
| Staging area (index) | A selection of changes prepared for the next commit. Staging lets you choose which edits belong together. |
| Local repository | The Git history stored on your computer, including commits and branches. |
| Remote repository | A repository stored elsewhere, often on GitHub, that can be shared with others. |

## Complete Git Workflow

```mermaid
flowchart LR
    W[Working directory] -->|git add| S[Staging area]
    S -->|git commit| L[Local repository]
    L -->|git push| R[Remote repository]
    R -->|git fetch or git pull| L
    L -->|checkout or switch| W
```

`git fetch` downloads remote information without integrating it into your current branch. `git pull` fetches and then integrates remote changes. See [GitHub](04-github.md) for the collaboration version of this workflow.

## Step by Step

1. **Edit files.** Make changes in the working directory.
2. **Inspect changes.** Run `git status` and, when useful, `git diff`.
3. **Stage selected changes.** Run `git add <file>` for each file you intend to include.
4. **Review the staged version.** Run `git diff --staged` to see what the next commit will contain.
5. **Commit.** Run `git commit -m "Describe the change"`. This saves a checkpoint in the local repository.
6. **Share.** Run `git push` to send commits to a remote branch, if one is configured.
7. **Receive teammates' work.** Run `git fetch` to inspect updates, or `git pull` to fetch and integrate them.

## Example

Suppose you update `index.html` and want to save the change:

```bash
git status
git add index.html
git diff --staged
git commit -m "Update home page title"
git push origin main
```

The exact branch name may be `main` or another name. Check it with `git branch --show-current`. If the push is rejected because the remote has newer commits, fetch or pull and resolve any conflicts before trying again.

## Remember

- `git add` prepares changes; it does not create a commit.
- `git commit` saves locally; it does not upload to GitHub.
- `git push` uploads commits to a remote repository.
- `git fetch` downloads remote information; it does not by itself change your working files.
- `git pull` downloads and integrates changes into the current branch.
