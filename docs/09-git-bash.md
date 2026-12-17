# Git Bash

## What Is Git Bash?

Git Bash is a terminal application included with Git for Windows. It provides a Bash shell and a collection of familiar command-line tools, as well as access to Git commands. A **shell** is a program that reads commands you type and runs them.

Git Bash is one convenient way to use Git on Windows. You can also use Git from PowerShell, Command Prompt, Windows Terminal, or the VS Code integrated terminal when Git is installed and available on your `PATH`.

## Why Do Windows Developers Use It?

- Git Bash offers Bash-style commands often shown in Git tutorials.
- Many Unix-like commands such as `pwd`, `ls`, and `mkdir` are available.
- It provides a familiar environment for developers who also work on Linux or macOS.
- Git commands work there without translating examples written for Bash.

## Common Git Bash Commands

| Command | Purpose | Example |
| --- | --- | --- |
| `pwd` | Print the current folder path. | `pwd` |
| `ls` | List files and folders. | `ls` |
| `cd <folder>` | Move into a folder. | `cd Documents` |
| `cd ..` | Move up one folder. | `cd ..` |
| `mkdir <folder>` | Create a folder. | `mkdir practice` |
| `touch <file>` | Create an empty file if it does not exist. | `touch README.md` |
| `clear` | Clear the visible terminal screen. | `clear` |
| `git status` | Show the repository state. | `git status` |

After `cd` into a repository, you can run normal Git commands such as `git add`, `git commit`, and `git push`.

## Git Bash and Command Prompt

| Git Bash | Command Prompt (CMD) |
| --- | --- |
| Provides a Bash-style shell and Unix-like commands. | Provides the Windows Command Prompt shell and its commands. |
| Common commands include `ls`, `pwd`, and `touch`. | Common equivalents include `dir`, `cd`, and `type nul > file` for creating a file. |
| Uses paths such as `/c/Users/Name` in many Bash contexts. | Uses paths such as `C:\Users\Name`. |
| Git commands are available when Git for Windows is installed. | Git commands are available when Git is installed and added to `PATH`. |

Both can run Git. The difference is mainly the shell and its everyday commands, not the Git history they work with.

## Open Git Bash in a Project

You can launch Git Bash from the Start menu and use `cd` to navigate to your project, or open a terminal in VS Code and select Git Bash from the terminal profile menu if it is available. To check that Git is available, run:

```bash
git --version
```

Then move into your project folder and check the repository:

```bash
cd /c/Users/YourName/Documents/my-first-project
git status
```

Replace the example path with the folder on your computer. On Windows, Git Bash often represents the `C:` drive as `/c/`.
