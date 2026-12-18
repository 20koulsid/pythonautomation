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

# 🌿 Git Workflow – Areas, States & Daily Routine

**How your changes move from the working directory to GitHub, and how to move them back.**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Git Bash](https://img.shields.io/badge/Git%20Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%20→%20Intermediate-blueviolet?style=for-the-badge)

</div>

---

## 📑 Table of Contents

1. [The Four Areas](#1--the-four-areas)
2. [Moving Forward: Edit to GitHub](#2--moving-forward-edit-to-github)
3. [Coming Back: Download and Undo](#3--coming-back-download-and-undo)
4. [File State Flow](#4--file-state-flow)
5. [Daily Routine](#5--daily-routine)
6. [Quick Reference](#6--quick-reference)
7. [Common Mistakes](#7--common-mistakes)
8. [Key Takeaways](#-key-takeaways)

---

## 1. 🗺️ The Four Areas

| Area | Where it lives | What it holds |
|---|---|---|
| **Working directory** | Your project folder | Files you edit. |
| **Staging area (index)** | Inside `.git` | Files ready to commit. |
| **Local repository** | The `.git` folder | Saved commits. |
| **Remote repository** | GitHub | Commits shared with the team. |

---

## 2. ⬆️ Moving Forward: Edit to GitHub

```mermaid
flowchart TD
    A["📝 Working directory<br/>edit files here"] -->|"git add login_page.py"| B["📥 Staging area<br/>index: files ready to commit"]
    B -->|"git commit -m 'Add login test'"| C["💾 Local repository<br/>.git: saved commits"]
    C -->|"git push origin main"| D["☁️ Remote repository<br/>GitHub: shared with team"]

    style A fill:#F05032,color:#fff,stroke:#F05032
    style D fill:#43B02A,color:#fff,stroke:#43B02A
```

| Step | Command | What happens |
|---|---|---|
| 1 | `git add login_page.py` | Moves the file into the staging area. |
| 2 | `git commit -m "Add login test"` | Saves the staged changes as a commit. |
| 3 | `git push origin main` | Uploads your commits to GitHub. |

---

## 3. ⬇️ Coming Back: Download and Undo

```mermaid
flowchart TD
    A["☁️ Remote repository"] -->|"git fetch origin<br/>(download only)"| B["💾 Local repository"]
    A -->|"git pull origin main<br/>(fetch + merge)"| B
    B -->|"git reset --soft HEAD~1<br/>(undo last commit, keep changes staged)"| C["📥 Staging area"]
    C -->|"git restore --staged login_page.py<br/>(unstage)"| D["📝 Working directory"]
    D -->|"git restore login_page.py<br/>(discard edits)"| E["📄 Last committed version of the file"]

    style A fill:#43B02A,color:#fff,stroke:#43B02A
    style E fill:#E53935,color:#fff,stroke:#E53935
```

| Goal | Command | Effect |
|---|---|---|
| Download without merging | `git fetch origin` | Updates remote info only. Your files stay unchanged. |
| Download and merge | `git pull origin main` | Runs `fetch` and then `merge`. |
| Undo last commit, keep staged | `git reset --soft HEAD~1` | The commit is removed and the changes stay staged. |
| Unstage a file | `git restore --staged login_page.py` | The file returns to the working directory with edits kept. |
| Discard local edits | `git restore login_page.py` | The file returns to the last committed version. |

> [!WARNING]
> `git restore login_page.py` **permanently discards** your uncommitted edits, and this cannot be undone. Check with `git diff` first.

> [!TIP]
> Use `git fetch` when you want to look at what changed on GitHub before merging it into your branch.

---

## 4. 🔁 File State Flow

```mermaid
stateDiagram-v2
    [*] --> Untracked : create new file
    Untracked --> Staged : git add
    Staged --> Committed : git commit
    Committed --> Modified : edit a committed file
    Modified --> Staged : git add
```

| State | Meaning |
|---|---|
| **Untracked** | A new file Git doesn't know about yet. |
| **Modified** | A tracked file with edits that are not staged. |
| **Staged** | Changes marked for the next commit. |
| **Committed** | Changes safely stored in the local repository. |

---

## 5. 📅 Daily Routine

```mermaid
flowchart LR
    A["git status"] --> B["git add ."]
    B --> C["git commit -m 'message'"]
    C --> D["git pull"]
    D --> E["git push"]

    style A fill:#F05032,color:#fff,stroke:#F05032
    style E fill:#43B02A,color:#fff,stroke:#43B02A
```

```bash
git status
git add .
git commit -m "message"
git pull
git push
```

| Step | Why |
|---|---|
| `git status` | See what changed before staging. |
| `git add .` | Stage all changes. |
| `git commit -m "message"` | Save a snapshot with a clear message. |
| `git pull` | Bring in your teammates' latest work. |
| `git push` | Share your commits on GitHub. |

> [!NOTE]
> Pulling after you commit can create an extra merge commit. For a cleaner history, use `git pull --rebase` instead of `git pull`.

---

## 6. 📘 Quick Reference

| Command | Function |
|---|---|
| `git status` | Show tracked, staged, and untracked files. |
| `git add <file>` | Stage a file. |
| `git add .` | Stage all changes. |
| `git commit -m "<message>"` | Commit staged changes. |
| `git push origin main` | Upload commits to GitHub. |
| `git fetch origin` | Download remote changes without merging. |
| `git pull origin main` | Fetch and merge remote changes. |
| `git reset --soft HEAD~1` | Undo the last commit and keep changes staged. |
| `git restore --staged <file>` | Unstage a file. |
| `git restore <file>` | Discard uncommitted edits. |
| `git diff` | Show unstaged changes. |
| `git log --oneline` | Show a compact commit history. |

---

## 7. ⚠️ Common Mistakes

| Mistake | Better approach |
|---|---|
| Committing without checking `git status` | Review what is staged first. |
| Vague messages like `fix` or `update` | Write what changed, such as `Fix login locator`. |
| Using `git restore <file>` by accident | Run `git diff` first, because it cannot be undone. |
| Pushing without pulling | Pull first to avoid rejected pushes and conflicts. |
| Staging unwanted folders like `.idea/` | Add them to `.gitignore`. |

---

## 🎯 Key Takeaways

| Concept | Purpose |
|---|---|
| 📝 **Working directory** | Where you edit. |
| 📥 **Staging area** | Where you choose what goes into the next commit. |
| 💾 **Local repository** | Where commits are saved. |
| ☁️ **Remote repository** | Where the team shares work. |
| ↩️ **`reset` and `restore`** | Move changes back and undo mistakes safely. |

---

## 🚀 Next Step

Learn **branches** (`git branch`, `git checkout -b`, `git merge`) to work on features without touching `main`.

<div align="center">

⭐ If this helped you, consider starring the repo!

</div>

<div align="center">

⭐ If this helped you, consider starring the repo!

</div>
