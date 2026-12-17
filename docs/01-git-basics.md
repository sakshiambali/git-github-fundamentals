# Git Basics

## What Is Git?

Git is a **version control system (VCS)**. It records changes to files over time, so you can see what changed, when it changed, and restore an earlier version when needed. Git is free, open-source software that runs on your computer and can also work with remote repositories.

A saved checkpoint in Git is called a **commit**. A commit usually contains a set of related changes, a short description, and a link to the commit before it.

## What Is a Version Control System?

A version control system helps one person or a team manage changing files. Instead of making copies such as `project-final-final-2`, you record meaningful checkpoints and use their history to understand or recover work.

### Types of Version Control Systems

| Type | How it works | Example or note |
| --- | --- | --- |
| Local VCS | Keeps version history on one computer. | Simple local revision-tracking tools. |
| Centralized VCS (CVCS) | A central server stores the main history; users connect to it to get or submit changes. | Subversion (SVN). |
| Distributed VCS (DVCS) | Each user normally has a complete repository history locally and can exchange changes with other repositories. | Git. |

Git is distributed: you can inspect history and commit locally without an internet connection. Sharing with GitHub requires a network connection.

## Why Do We Use Git?

- To keep a history of project changes.
- To compare versions and understand exactly what changed.
- To return to a known version if a change causes a problem.
- To work on separate features using branches.
- To coordinate changes with other developers.
- To share code through hosting services such as GitHub.

## Advantages and Importance

- **Traceability:** commits show a change's author, date, and message.
- **Recovery:** earlier committed versions remain available in the history.
- **Parallel work:** branches let people work on different tasks separately.
- **Collaboration:** changes can be reviewed and combined instead of copied by hand.
- **Local work:** most everyday Git operations do not require a server.
- **Industry use:** Git is widely used in software projects and is a valuable development skill.

Git history is not a substitute for a backup. A local repository can still be lost if the computer fails, so important work should also be backed up or pushed to a remote repository.

## Git and GitHub: What Is the Difference?

| Git | GitHub |
| --- | --- |
| A version control tool installed and used on a computer. | A website and cloud service for hosting Git repositories and collaborating. |
| Tracks file history and creates commits. | Stores remote copies and adds tools such as Pull Requests, Issues, and code review. |
| Can be used without GitHub or the internet. | Uses Git repositories and typically needs an internet connection to collaborate. |

Git is the tool; GitHub is one service that hosts Git repositories. GitHub is not the only Git hosting service.

## Key Terms

- **Repository (repo):** a project folder tracked by Git, including its history.
- **Working directory:** the checked-out project files you are currently editing.
- **Staging area:** a preparation area for changes that will go into the next commit.
- **Commit:** a named checkpoint in the repository history.
- **Branch:** a movable line of work, commonly used to develop a feature separately.
- **Remote:** another copy of a repository, often hosted on GitHub.

Continue with [Git Workflow](03-git-workflow.md) to see how these pieces fit together.
