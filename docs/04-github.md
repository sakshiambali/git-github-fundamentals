# GitHub

## What Is GitHub?

GitHub is an online service that hosts Git repositories. It adds collaboration features around Git, including code review, Pull Requests, Issues, project discussions, and access controls. Git is the version control tool; GitHub is a hosting and collaboration platform that uses Git.

## Features and Advantages

- **Remote repositories:** keep a copy of project history online and accessible to collaborators.
- **Pull Requests:** propose changes and discuss or review them before merging.
- **Issues:** record bugs, tasks, and ideas.
- **Branch protection and access controls:** help teams manage who can change important branches.
- **Project visibility:** share public projects or collaborate privately, subject to repository settings.
- **Web interface:** browse files, commits, branches, and reviews in a browser.

## Create a Repository on GitHub

1. Sign in to GitHub.
2. Choose **New repository** from the plus menu or your repositories page.
3. Enter a repository name, such as `my-first-project`.
4. Choose whether it is public or private.
5. If you already have files locally, consider leaving **Add a README file** unchecked to avoid an initial-history mismatch. If starting on GitHub, adding a README is useful.
6. Select **Create repository**.
7. Follow GitHub's displayed instructions to connect your local project, or clone the new repository.

## Clone, Push, Fetch, and Pull

### Clone

Clone downloads a remote repository and its history into a new local folder:

```bash
git clone https://github.com/your-name/my-first-project.git
cd my-first-project
```

### Push

Push sends committed local changes to a remote branch:

```bash
git push -u origin main
```

Here `origin` is a conventional remote name and `main` is the branch name. Use the actual names configured in your repository.

### Fetch and Pull

Fetch downloads remote commits so Git can report what is available, but does not integrate them into your current branch:

```bash
git fetch origin
```

Pull fetches and integrates updates into the current branch:

```bash
git pull origin main
```

Use `git status` before and after integrating changes. A pull can result in a merge conflict if local and remote edits overlap.

## Fork and Pull Request

- **Fork:** your GitHub account's copy of someone else's repository. A fork lets you propose changes without direct write access to the original project.
- **Pull Request (PR):** a GitHub proposal to review and merge commits from one branch or repository into another. A Pull Request does not automatically merge the changes; a maintainer or authorized contributor reviews and completes the merge.

### Typical Fork Contribution

1. Open the project on GitHub and select **Fork**.
2. Clone your fork to your computer.
3. Create a branch for your change.
4. Edit, test, stage, and commit the change.
5. Push the branch to your fork.
6. Open a Pull Request from your fork's branch to the original project's target branch.
7. Discuss feedback, make requested updates, and push new commits to the same branch.
8. The project maintainer reviews and merges the Pull Request if accepted.

## Team Collaboration Workflow

```mermaid
flowchart TD
    A[Clone shared repository] --> B[Create a feature branch]
    B --> C[Edit, stage, and commit]
    C --> D[Push branch to GitHub]
    D --> E[Open Pull Request]
    E --> F[Review and discuss]
    F -->|Changes requested| C
    F -->|Approved| G[Merge Pull Request]
    G --> H[Update local main branch]
```

For a small team with direct repository access, members may push branches to the shared repository. In open-source projects, contributors commonly push to their forks and open Pull Requests to the original repository.

## Authentication Reminder

GitHub may ask you to authenticate when cloning a private repository or pushing. Follow GitHub's current instructions for HTTPS or SSH authentication. Never put a password, personal access token, or private key in source code, a command that you will save publicly, or a committed file.
