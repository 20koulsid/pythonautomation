<div align="center">

# ☁️ Push & Pull with GitHub

**Connect your local project to GitHub, push your commits, and pull your team's changes, for both new and existing repos.**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Git Bash](https://img.shields.io/badge/Git%20Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-blueviolet?style=for-the-badge)

</div>

---

## 📑 Table of Contents

1. [Before You Start](#1--before-you-start)
2. [Push a New Repository](#2--push-a-new-repository)
3. [Push an Existing Repository](#3--push-an-existing-repository)
4. [Rename the Branch: master ↔ main](#4--rename-the-branch-master--main)
5. [Pull Changes from GitHub](#5--pull-changes-from-github)
6. [Clone a Repository](#6--clone-a-repository)
7. [Handle Merge Conflicts](#7--handle-merge-conflicts)
8. [Command Breakdown](#8--command-breakdown)
9. [Workflow](#9--workflow)
10. [Authentication](#10--authentication)
11. [Troubleshooting](#11--troubleshooting)
12. [Quick Reference](#12--quick-reference)
13. [Key Takeaways](#-key-takeaways)

---

## 1. ✅ Before You Start

1. Sign in to [GitHub](https://github.com).
2. Click **New repository**.
3. Enter a repository name and choose **Public** or **Private**.
4. Click **Create repository**.
5. Copy the repository URL, for example:

```text
https://github.com/<username>/<repo>.git
```

> [!TIP]
> If your project already has files, create the GitHub repository **empty**: don't tick **Add a README**, **.gitignore**, or **license**. This avoids merge conflicts on your first push.

---

## 2. 🆕 Push a New Repository

Use this when your project is not yet a Git repository.

```bash
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin <git-url-of-the-project>
git push -u origin main
```

> [!NOTE]
> This example stages only `../README.md`. To include every file in the project, use `git add .` instead.

---

## 3. 📂 Push an Existing Repository

Use this when your project already has a local Git repository with commits.

```bash
git remote add origin <repo-url>
git branch -M main
git push -u origin main
```

---

## 4. 🔀 Rename the Branch: master ↔ main

| Goal | Command |
|---|---|
| Rename `master` to `main` | `git branch -M main` |
| Rename `main` to `master` | `git branch -M master` |
| Check the current branch | `git branch` |

> [!IMPORTANT]
> `-M` renames the **current** branch and overwrites an existing branch of that name. Make sure the branch name matches the one you push: `git push -u origin main` after renaming to `main`.

<details>
<summary><b>⚙️ Make new repositories start with <code>main</code> (click to expand)</b></summary>

<br>

```bash
git config --global init.defaultBranch main
```

After this, `git init` creates `main` automatically and you can skip the rename.

</details>

---

## 5. ⬇️ Pull Changes from GitHub

Pull brings commits from GitHub into your local repository, so you stay in sync with your team.

```bash
git pull origin main
```

If you pushed with `-u`, a plain `git pull` works too.

### Fetch vs Pull

| Command | What it does | Changes your files? |
|---|---|---|
| `git fetch origin` | Downloads new commits only. | ❌ No |
| `git pull origin main` | `git fetch` + `git merge`. Downloads and merges. | ✅ Yes |
| `git pull --rebase origin main` | `git fetch` + `git rebase`. Replays your commits on top, giving a linear history. | ✅ Yes |

> [!TIP]
> Not sure what changed on GitHub? Run `git fetch origin`, then `git log HEAD..origin/main --oneline` to preview incoming commits before merging.

### Pull to an existing local branch for the first time

If Git says `There is no tracking information for the current branch`, link your branch to GitHub once:

```bash
git branch --set-upstream-to=origin/main main
```

### Pull when GitHub already has files

If you created the GitHub repo with a README and your local repo has its own history:

```bash
git pull origin main --allow-unrelated-histories
```

> [!WARNING]
> Commit or stash your local changes before pulling. Uncommitted edits to the same files can block the pull.

---

## 6. 📥 Clone a Repository

Use `clone` to download a GitHub project to your machine **for the first time**. No `git init` or `git remote add` is needed.

```bash
git clone https://github.com/<username>/<repo>.git
cd <repo>
```

`clone` does all of this for you:

| Automatic step | Result |
|---|---|
| Downloads the full history | All files and commits are local. |
| Creates the `.git` folder | The folder is already a repository. |
| Adds the remote `origin` | Pointing to the URL you cloned. |
| Checks out the default branch | Usually `main`. |

After cloning, use `git pull` to get later updates.

---

## 7. ⚔️ Handle Merge Conflicts

A conflict happens when you and a teammate changed the **same lines** of a file.

```text
Auto-merging login_page.py
CONFLICT (content): Merge conflict in login_page.py
```

Git marks the file like this:

```text
<<<<<<< HEAD
your version of the lines
=======
the version from GitHub
>>>>>>> origin/main
```

### Resolve it

1. Open the file and decide which lines to keep (or combine both).
2. Delete the markers `<<<<<<<`, `=======`, and `>>>>>>>`.
3. Stage and commit the result:

```bash
git add login_page.py
git commit -m "Resolve merge conflict in login_page.py"
git push
```

> [!NOTE]
> If you pulled with `--rebase`, finish with `git rebase --continue` instead of `git commit`. To cancel, use `git rebase --abort` or `git merge --abort`.

---

## 8. 🧾 Command Breakdown

| Command | Description |
|---|---|
| `git init` | Initialize a local repository. |
| `git add README.md` | Stage the README file. |
| `git commit -m "first commit"` | Save the first snapshot. |
| `git branch -M main` | Rename the current branch to `main`. |
| `git remote add origin <url>` | Link your local repo to the GitHub repo and name the link `origin`. |
| `git push -u origin main` | Upload `main` to GitHub and set it as the default upstream. |
| `git pull origin main` | Download and merge new commits from GitHub. |
| `git fetch origin` | Download new commits without merging. |
| `git clone <url>` | Copy a GitHub repository to your machine. |

> [!TIP]
> The `-u` flag remembers `origin main`, so later you can simply run `git push` and `git pull`.

---

## 9. 🔄 Workflow

### First-time push

```mermaid
flowchart TD
    A([Create repo on GitHub]) --> B{Local project is a Git repo?}
    B -- No --> C[git init]
    C --> D[git add]
    D --> E["git commit -m 'first commit'"]
    B -- Yes --> F
    E --> F["git branch -M main"]
    F --> G["git remote add origin &lt;url&gt;"]
    G --> H["git push -u origin main"]
    H --> I([Code is on GitHub])

    style A fill:#181717,color:#fff,stroke:#181717
    style I fill:#43B02A,color:#fff,stroke:#43B02A
```

### Push and pull between you and GitHub

```mermaid
sequenceDiagram
    participant L as 💻 Local repo
    participant R as ☁️ GitHub (origin)

    L->>R: git push origin main
    Note over R: Your commits are shared
    R-->>L: git fetch origin (download only)
    R-->>L: git pull origin main (fetch + merge)
    Note over L: Teammates' commits are now local
```

### Daily team routine

```bash
git pull          # get the latest work
# ...edit files...
git add .
git commit -m "Describe your change"
git push          # share your work
```

---

## 10. 🔐 Authentication

> [!IMPORTANT]
> GitHub no longer accepts your account password for HTTPS pushes and pulls of private repos. Use one of these:

| Method | How |
|---|---|
| **Browser sign-in** | Git Credential Manager (included with Git for Windows) opens a login window on your first push or pull. |
| **Personal access token** | Create one under *GitHub → Settings → Developer settings → Personal access tokens* and paste it when asked for a password. |
| **SSH** | Add an SSH key to GitHub and use the `git@github.com:<username>/<repo>.git` URL. |

---

## 11. 🩺 Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `remote origin already exists` | A remote is already configured. | `git remote set-url origin <new-url>` |
| `src refspec main does not match any` | There is no commit yet, or the branch has a different name. | Make a commit, then check the branch with `git branch`. |
| `failed to push some refs` / `rejected` | GitHub has commits you don't have locally. | `git pull origin main`, resolve any conflicts, then push again. |
| `refusing to merge unrelated histories` | Local and GitHub repos started separately. | `git pull origin main --allow-unrelated-histories` |
| `no tracking information for the current branch` | The local branch isn't linked to a remote branch. | `git branch --set-upstream-to=origin/main main` |
| `Your local changes would be overwritten by merge` | Uncommitted edits clash with incoming changes. | Commit or `git stash` your changes, then pull. |
| `Authentication failed` | Wrong password or expired token. | Use a personal access token or sign in through the browser. |
| `not a git repository` | You're not in the project folder. | `cd` into the project, or run `git init`. |

<details>
<summary><b>🔍 Useful remote commands (click to expand)</b></summary>

<br>

| Purpose | Command |
|---|---|
| Show linked remotes | `git remote -v` |
| Change the remote URL | `git remote set-url origin <new-url>` |
| Remove a remote | `git remote remove origin` |
| Stash local changes | `git stash` |
| Restore stashed changes | `git stash pop` |

</details>

---

## 12. 📘 Quick Reference

| Command | Function |
|---|---|
| `git init` | Create a local repository. |
| `git add .` | Stage all changes. |
| `git commit -m "<message>"` | Commit staged changes. |
| `git branch -M main` | Rename the current branch to `main`. |
| `git remote add origin <url>` | Connect to a GitHub repository. |
| `git remote -v` | Verify the connection. |
| `git push -u origin main` | First push, setting the upstream. |
| `git push` | Later pushes. |
| `git pull` | Download and merge the latest changes. |
| `git pull --rebase` | Download and replay your commits on top. |
| `git fetch origin` | Download changes without merging. |
| `git clone <url>` | Copy a GitHub repo to your machine. |
| `git stash` / `git stash pop` | Temporarily shelve and restore uncommitted changes. |

---

## 🎯 Key Takeaways

| Concept | Purpose |
|---|---|
| ☁️ **GitHub repo** | Remote home for your code. |
| 🔗 **`origin`** | The nickname for your GitHub URL. |
| 🌿 **`main`** | The default branch name on GitHub. |
| ⬆️ **`push -u`** | Uploads and links your local branch to the remote. |
| ⬇️ **`pull`** | Fetches and merges your team's latest commits. |
| 📥 **`clone`** | First-time download of a GitHub project. |
| ⚔️ **Conflicts** | Fix the markers, `git add`, then commit. |
| 🔐 **Token or SSH** | Required for secure authentication. |

---

## 🚀 Next Step

Learn **branches** (`git branch`, `git checkout -b`, `git merge`) and **pull requests** to collaborate without touching `main` directly.

<div align="center">

⭐ If this helped you, consider starring the repo!

</div>
---

## 📑 Table of Contents

1. [Before You Start](#1--before-you-start)
2. [Push a New Repository](#2--push-a-new-repository)
3. [Push an Existing Repository](#3--push-an-existing-repository)
4. [Rename the Branch: master ↔ main](#4--rename-the-branch-master--main)
5. [Command Breakdown](#5--command-breakdown)
6. [Workflow](#6--workflow)
7. [Authentication](#7--authentication)
8. [Troubleshooting](#8--troubleshooting)
9. [Quick Reference](#9--quick-reference)
10. [Key Takeaways](#-key-takeaways)

---

## 1. ✅ Before You Start

1. Sign in to [GitHub](https://github.com).
2. Click **New repository**.
3. Enter a repository name and choose **Public** or **Private**.
4. Click **Create repository**.
5. Copy the repository URL, for example:

```text
https://github.com/<username>/<repo>.git
```

> [!TIP]
> If your project already has files, create the GitHub repository **empty**: don't tick **Add a README**, **.gitignore**, or **license**. This avoids merge conflicts on your first push.

---

## 2. 🆕 Push a New Repository

Use this when your project is not yet a Git repository.

```bash
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin <git-url-of-the-project>
git push -u origin main
```

> [!NOTE]
> This example stages only `../README.md`. To include every file in the project, use `git add .` instead.

---

## 3. 📂 Push an Existing Repository

Use this when your project already has a local Git repository with commits.

```bash
git remote add origin <repo-url>
git branch -M main
git push -u origin main
```

---

## 4. 🔀 Rename the Branch: master ↔ main

| Goal | Command |
|---|---|
| Rename `master` to `main` | `git branch -M main` |
| Rename `main` to `master` | `git branch -M master` |
| Check the current branch | `git branch` |

> [!IMPORTANT]
> `-M` renames the **current** branch and overwrites an existing branch of that name. Make sure the branch name matches the one you push: `git push -u origin main` after renaming to `main`.

<details>
<summary><b>⚙️ Make new repositories start with <code>main</code> (click to expand)</b></summary>

<br>

```bash
git config --global init.defaultBranch main
```

After this, `git init` creates `main` automatically and you can skip the rename.

</details>

---

## 5. 🧾 Command Breakdown

| Command | Description |
|---|---|
| `git init` | Initialize a local repository. |
| `git add README.md` | Stage the README file. |
| `git commit -m "first commit"` | Save the first snapshot. |
| `git branch -M main` | Rename the current branch to `main`. |
| `git remote add origin <url>` | Link your local repo to the GitHub repo and name the link `origin`. |
| `git push -u origin main` | Upload `main` to GitHub and set it as the default upstream. |

> [!TIP]
> The `-u` flag remembers `origin main`, so later you can simply run `git push` and `git pull`.

---

## 6. 🔄 Workflow

```mermaid
flowchart TD
    A([Create repo on GitHub]) --> B{Local project is a Git repo?}
    B -- No --> C[git init]
    C --> D[git add]
    D --> E["git commit -m 'first commit'"]
    B -- Yes --> F
    E --> F["git branch -M main"]
    F --> G["git remote add origin &lt;url&gt;"]
    G --> H["git push -u origin main"]
    H --> I([Code is on GitHub])

    style A fill:#181717,color:#fff,stroke:#181717
    style I fill:#43B02A,color:#fff,stroke:#43B02A
```

---

## 7. 🔐 Authentication

> [!IMPORTANT]
> GitHub no longer accepts your account password for HTTPS pushes. Use one of these:

| Method | How |
|---|---|
| **Browser sign-in** | Git Credential Manager (included with Git for Windows) opens a login window on your first push. |
| **Personal access token** | Create one under *GitHub → Settings → Developer settings → Personal access tokens* and paste it when asked for a password. |
| **SSH** | Add an SSH key to GitHub and use the `git@github.com:<username>/<repo>.git` URL. |

---

## 8. 🩺 Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `remote origin already exists` | A remote is already configured. | Update it: `git remote set-url origin <new-url>` |
| `src refspec main does not match any` | There is no commit yet, or the branch has a different name. | Make a commit, then check the branch with `git branch`. |
| `failed to push some refs` / `rejected` | GitHub has commits you don't have locally, such as an auto-created README. | `git pull origin main --allow-unrelated-histories`, then push again. |
| `Authentication failed` | Wrong password or expired token. | Use a personal access token or sign in through the browser. |
| `not a git repository` | You're not in the project folder, or you haven't run `git init`. | `cd` into the project and run `git init`. |

<details>
<summary><b>🔍 Useful remote commands (click to expand)</b></summary>

<br>

| Purpose | Command |
|---|---|
| Show linked remotes | `git remote -v` |
| Change the remote URL | `git remote set-url origin <new-url>` |
| Remove a remote | `git remote remove origin` |

</details>

---

## 9. 📘 Quick Reference

| Command | Function |
|---|---|
| `git init` | Create a local repository. |
| `git add .` | Stage all changes. |
| `git commit -m "<message>"` | Commit staged changes. |
| `git branch -M main` | Rename the current branch to `main`. |
| `git remote add origin <url>` | Connect to a GitHub repository. |
| `git remote -v` | Verify the connection. |
| `git push -u origin main` | First push, setting the upstream. |
| `git push` | Later pushes. |

---

## 🎯 Key Takeaways

| Concept | Purpose |
|---|---|
| ☁️ **GitHub repo** | Remote home for your code. |
| 🔗 **`origin`** | The nickname for your GitHub URL. |
| 🌿 **`main`** | The default branch name on GitHub. |
| ⬆️ **`push -u`** | Uploads and links your local branch to the remote. |
| 🔐 **Token or SSH** | Required for secure authentication. |

---

## 🚀 Next Step

Learn the day-to-day flow of `git add`, `git commit`, `git pull`, and `git push` in the **Git Workflow** guide.

<div align="center">

⭐ If this helped you, consider starring the repo!

</div>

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
| `git add .` | Stages all new and modified files in the current directory, **including hidden files** such as `../../.idea`. |
| `git add *` | Uses the shell wildcard, which **skips hidden files** (names starting with `.`). |

> [!WARNING]
> `git add .` also stages folders like `../../.idea` or `__pycache__/`. Create a `.gitignore` file to exclude them:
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
| Staging unwanted folders like `../../.idea` | Add them to `.gitignore`. |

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
