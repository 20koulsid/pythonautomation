<div align="center">

# 🌿 Git Commands – Local Repository Guide

**Initialize a repo, stage files, configure your identity, and make your first commit.**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Git Bash](https://img.shields.io/badge/Git%20Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-blueviolet?style=for-the-badge)

</div>

---

## 📑 Table of Contents

1. [Overview](#1--overview)
2. [Open Git Bash and Navigate to Your Project](#2--open-git-bash-and-navigate-to-your-project)
3. [Check Status and Initialize the Repository](#3--check-status-and-initialize-the-repository)
4. [Stage Files](#4--stage-files)
5. [Configure Your Identity](#5--configure-your-identity)
6. [Commit Your Changes](#6--commit-your-changes)
7. [Add All Modified Files at Once](#7--add-all-modified-files-at-once)
8. [Git Workflow](#8--git-workflow)
9. [Quick Reference](#9--quick-reference)
10. [Key Takeaways](#-key-takeaways)

---

## 1. 📖 Overview

> [!NOTE]
> Everything in this guide happens in your **local repository**. Nothing is sent to GitHub until you add a remote and push.

Git moves your files through three areas:

| Area | Meaning |
|---|---|
| **Working Directory** | Files on your disk, including new and modified ones. |
| **Staging Area** | Files marked with `git add`, ready to be committed. |
| **Local Repository** | Saved snapshots (commits) stored in the `.git` folder. |

---

## 2. 📂 Open Git Bash and Navigate to Your Project

Open **Git Bash** and move to the folder that contains your files:

```bash
cd /path/to/your/project
```

---

## 3. 🔍 Check Status and Initialize the Repository

Check whether the folder is already a Git repository:

```bash
git status
```

If it is not, Git shows:

```text
fatal: not a git repository (or any of the parent directories): .git
```

Initialize the repository:

```bash
git init
```

> [!TIP]
> `git init` creates a hidden `.git` folder. That folder is the repository.

Run `git status` again. Your files now show up as **untracked**:

```text
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        gitnew.py
        .idea/
```

---

## 4. 📥 Stage Files

Add a specific file to the staging area:

```bash
git add filename
```

Example:

```bash
git add gitnew.py
```

Check the status again:

```text
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   gitnew.py

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .idea/
```

| Section | Meaning |
|---|---|
| **Changes to be committed** | Staged files that will go into the next commit. |
| **Untracked files** | New files that Git is not tracking yet. |

<details>
<summary><b>↩️ How do I unstage a file? (click to expand)</b></summary>

<br>

```bash
git rm --cached gitnew.py
```

On a repository with at least one commit, you can also use `git restore --staged gitnew.py`.

</details>

---

## 5. 👤 Configure Your Identity

Git needs to know who is making the commits. Run these once per machine:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Verify the configuration:

```bash
git config --global --list
```

```text
user.name=Your Name
user.email=you@example.com
```

> [!IMPORTANT]
> Use the same email as your GitHub account so your commits are linked to your profile.

---

## 6. 💾 Commit Your Changes

Save the staged files as a snapshot with a message:

```bash
git commit -m "Add gitnew.py"
```

> [!TIP]
> Write short, meaningful messages, for example `Add login test` or `Fix browser parameter`.

---

## 7. 📦 Add All Modified Files at Once

Instead of adding files one by one:

```bash
git add .
```

| Command | Behavior |
|---|---|
| `git add .` | Stages all new and modified files in the current directory, **including hidden files** such as `.idea/`. |
| `git add *` | Uses the shell wildcard, which **skips hidden files** (names starting with `.`). |

> [!WARNING]
> `git add .` also stages folders like `.idea/` or `__pycache__/`. Create a `.gitignore` file to exclude them:
>
> ```text
> .idea/
> __pycache__/
> *.pyc
> ```

---

## 8. 🔄 Git Workflow

```mermaid
flowchart TD
    A([Open Git Bash]) --> B[cd to project folder]
    B --> C{git status}
    C -- "fatal: not a git repository" --> D[git init]
    C -- "Already a repo" --> E
    D --> E[Create or modify files]
    E --> F["git add &lt;file&gt; or git add ."]
    F --> G[git config user.name / user.email]
    G --> H["git commit -m 'message'"]
    H --> I([Snapshot saved in local repo])

    style A fill:#F05032,color:#fff,stroke:#F05032
    style I fill:#43B02A,color:#fff,stroke:#43B02A
```

---

## 9. 📘 Quick Reference

| Command | Function |
|---|---|
| `cd <path>` | Move to the project directory. |
| `git init` | Initialize a new local repository. |
| `git status` | Show tracked, staged, and untracked files. |
| `git add <file>` | Stage a specific file. |
| `git add .` | Stage all changes, including hidden files. |
| `git config --global user.name` | Set your commit name. |
| `git config --global user.email` | Set your commit email. |
| `git config --global --list` | Show all global settings. |
| `git commit -m "<message>"` | Commit staged files with a message. |

---

## 🎯 Key Takeaways

| Concept | Purpose |
|---|---|
| 🆕 **`git init`** | Turns a normal folder into a Git repository. |
| 🔍 **`git status`** | Shows what is tracked, staged, or untracked. |
| 📥 **`git add`** | Moves changes into the staging area. |
| 👤 **`git config`** | Sets the identity used on every commit. |
| 💾 **`git commit`** | Saves a snapshot of the staged changes. |

---

## 🚀 Next Step

Connect your local repository to GitHub and push your commits:

```bash
git remote add origin https://github.com/<username>/<repo>.git
git branch -M main
git push -u origin main
```

<div align="center">

⭐ If this helped you, consider starring the repo!

</div>
