# Branching and Merging

## What Is a Branch?

A branch is a named line of development in a Git repository. It points to a commit and can move forward as new commits are made. The default branch is often called `main`.

## Why Use Branches?

- Keep unfinished work separate from the stable main branch.
- Let people develop features or fixes in parallel.
- Make it easier to review a focused set of changes.
- Merge a completed and reviewed change into another branch.

## Create and Switch Branches

Check your current branch and working tree first:

```bash
git status
git branch
```

Create a branch and switch to it in one step:

```bash
git switch -c add-contact-page
```

Switch to an existing branch:

```bash
git switch main
```

Older Git versions may use `git checkout -b add-contact-page` to create and switch. `git switch` is the clearer command for branch switching.

## Simple Branch and Merge Example

Start from an up-to-date `main` branch, then create a feature branch:

```bash
git switch main
git switch -c add-contact-page
```

Make and save the feature changes on the new branch:

```bash
git status
git add contact.html
git commit -m "Add contact page"
```

Return to `main` and merge the feature branch:

```bash
git switch main
git merge add-contact-page
```

If the merge succeeds, Git may create a merge commit or move `main` forward directly. The result depends on the branch history. Test the project and run `git status` afterwards.

## Delete a Branch

After its work has been merged, delete the local feature branch:

```bash
git branch -d add-contact-page
```

The `-d` option asks Git to prevent deletion when it believes the branch has unmerged work. Do not force-delete a branch unless you understand what work could be lost. Deleting a local branch does not delete a branch on GitHub; remote branch cleanup is separate.

## Merge Conflicts

If both branches changed the same part of a file in incompatible ways, Git may pause the merge and ask you to resolve a conflict. The merge has not completed until you resolve the file, stage it, and finish the merge. See [Merge Conflicts](06-merge-conflicts.md) for a worked example.
