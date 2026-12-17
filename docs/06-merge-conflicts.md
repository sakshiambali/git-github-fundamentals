# Merge Conflicts

## What Is a Merge Conflict?

A merge conflict happens when Git cannot automatically combine changes from different histories. A common case is when two branches change the same lines of the same file. Git pauses so a person can decide what the final content should be.

Conflicts are a normal part of collaboration. They do not mean the repository is broken, and Git does not choose which change is correct for you.

## Why Do Conflicts Happen?

- Two branches edit the same line differently.
- One branch edits a file while another deletes or renames it.
- Changes are made in overlapping sections and Git cannot determine the intended result.

## Identify a Conflict

After a merge or pull reports a conflict, run:

```bash
git status
```

Git lists files that need attention. Open each conflicted file and look for conflict markers like these:

```text
<<<<<<< HEAD
The version from the branch currently checked out
=======
The version being merged in
>>>>>>> add-heading
```

`<<<<<<<`, `=======`, and `>>>>>>>` are temporary markers inserted by Git. `HEAD` here means the currently checked-out commit. The final marker often includes the other branch's name. Do not leave these markers in the completed file.

## Resolve a Conflict Step by Step

1. Read the surrounding code or text and understand both changes.
2. Edit the file to the correct final version. Keep one version, combine both, or write a new result as appropriate.
3. Remove every conflict marker from the resolved section.
4. Save the file and inspect it to ensure the result is correct.
5. Run `git status` and any relevant tests.
6. Stage the resolved file with `git add <file>`.
7. Finish the operation. For a merge, run `git commit` if Git asks for a merge commit, or follow its message to run `git merge --continue`. For a pull that used a merge, the same merge completion applies.

Example commands for a conflicted `README.md`:

```bash
git status
```

After editing the file and removing its markers:

```bash
git add README.md
git status
git commit
```

If Git already completed the merge commit automatically after staging, it will say so; check `git status` and `git log --oneline` rather than making an unnecessary second commit. If you started a rebase instead of a merge, the continuation command is `git rebase --continue`, not `git merge --continue`.

## Simple Example

Suppose the current branch contains:

```text
Welcome to the project.
```

Another branch changes that same line, and Git shows:

```text
<<<<<<< HEAD
Welcome to the project.
=======
Welcome to our learning project.
>>>>>>> update-welcome
```

If the desired final wording is `Welcome to our Git learning project.`, replace the entire marked section with:

```text
Welcome to our Git learning project.
```

Then save, test or review the file, stage it, and complete the merge as described above.

## Cancel a Merge in Progress

If you started a merge and decide not to continue, `git merge --abort` usually returns the working tree to its pre-merge state:

```bash
git merge --abort
```

Check `git status` afterwards. Save or copy important uncommitted work before aborting; do not use this as a substitute for resolving changes you want to keep.
