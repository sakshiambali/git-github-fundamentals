# Git and GitHub Interview Questions

These short answers are starting points. In an interview, explain the idea in your own words and give an example when asked.

## Basic Questions

### 1. What is Git?

Git is a distributed version control system that records changes to files and lets people manage project history.

### 2. What is version control?

Version control is a way to record and manage changes to files over time so versions can be compared, shared, and recovered.

### 3. What is the difference between Git and GitHub?

Git is the version control tool. GitHub is an online platform that hosts Git repositories and provides collaboration features.

### 4. What is a repository?

A repository is a project tracked by Git, including its files and commit history.

### 5. What is a commit?

A commit is a saved checkpoint of staged changes in a repository's local history.

### 6. What is the staging area?

It is the preparation area where you select changes to include in the next commit. `git add` stages changes.

### 7. What does `git status` do?

It reports the current branch and whether files are untracked, modified, or staged.

### 8. What does `git add` do?

It stages file changes for the next commit. It does not create a commit by itself.

### 9. What does `git commit` do?

It records staged changes as a new local checkpoint with a message.

### 10. What is a branch?

A branch is a named line of work that can move forward with new commits, allowing changes to be developed separately.

### 11. What is the default branch?

It is the repository's primary branch, commonly named `main`. The actual name depends on repository setup.

### 12. What is a remote repository?

A remote is another copy of a repository, often hosted on GitHub, that local repositories can exchange commits with.

## Practical Questions

### 13. How do you create a new repository in a folder?

Run `git init` from that folder.

### 14. How do you copy a GitHub repository to your computer?

Use `git clone <repository-url>`, then change into the created folder.

### 15. How do you see the commit history?

Run `git log`; `git log --oneline` displays a shorter view.

### 16. How do you create and switch to a branch?

Run `git switch -c <branch-name>`.

### 17. How do you switch to an existing branch?

Run `git switch <branch-name>`.

### 18. How do you combine a branch into the current branch?

Switch to the branch that should receive the work, then run `git merge <source-branch>`.

### 19. What is the difference between `git fetch` and `git pull`?

Fetch downloads remote updates without integrating them into the current branch. Pull fetches and then integrates updates into the current branch.

### 20. What does `git push` do?

It sends local commits to a remote repository branch.

### 21. What is the difference between `git clone` and `git fork`?

Clone creates a local copy on your computer. Fork creates a copy of a repository under your GitHub account.

### 22. What is a Pull Request?

A Pull Request is a proposal to review and merge changes from one branch or repository into another, with discussion and review on GitHub.

### 23. How do you see unstaged changes?

Run `git diff`.

### 24. How do you see staged changes?

Run `git diff --staged`.

### 25. How do you unstage a file but keep its edits?

Run `git restore --staged <file>`.

## Scenario-Based Questions

### 26. You edited a file but have not staged it. How do you prepare it for a commit?

Run `git add <file>`, then check `git status` and `git diff --staged` before committing.

### 27. You committed locally. Is the change on GitHub now?

Not necessarily. A commit is local until you push it to a configured remote.

### 28. A teammate pushed new commits. How can you get them?

Use `git fetch` to download and inspect them, or `git pull` to download and integrate them into the current branch.

### 29. Git reports a merge conflict. What should you do?

Check `git status`, open the listed files, decide on the correct combined content, remove conflict markers, test, stage the resolved files, and complete the merge.

### 30. You want to work on a feature without changing `main`. What do you do?

Create and switch to a feature branch with `git switch -c <feature-name>`, then commit the feature work there.

### 31. You accidentally staged a file but want to keep its edits unstaged. What do you do?

Run `git restore --staged <file>`. The working-directory changes remain.

### 32. You accidentally changed a file and want to discard its unstaged edits. What do you do?

First confirm the file and changes with `git status` and `git diff`. Then `git restore <file>` discards those unstaged edits. This action can lose work.

### 33. A push is rejected because the remote has newer work. What is a sensible next step?

Fetch or pull the remote updates, review and integrate them, resolve any conflicts, then push again. Check `git status` and follow any Git error message rather than forcing the push.

### 34. You created a feature branch and finished its work. How do you add it to `main`?

Switch to `main`, run `git merge <feature-branch>`, check the result, and push `main` if it is connected to a remote. A team may instead use a Pull Request for review.

### 35. Why might a team use a Pull Request instead of pushing directly to `main`?

A Pull Request gives teammates a place to review, discuss, and test a change before it is merged into the main branch.

### 36. What should you check before making a commit?

Run `git status` and review `git diff --staged` to confirm that the intended files and changes are staged. Use a clear commit message.
