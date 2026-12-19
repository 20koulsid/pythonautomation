<div align="center">
    <div align="center">

# 🚀 Running Selenium Tests from Jenkins

### Learning Notes · Day Summary

*Create a job • Run pytest • Parameterize browser and environment • Use `%WORKSPACE%`*

![Jenkins](https://img.shields.io/badge/Jenkins-Job-D24939?logo=jenkins&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-Execution-0A9EDC?logo=pytest&logoColor=white)
![Type](https://img.shields.io/badge/Type-Learning%20Notes-success)

</div>

---

> 📘 **What I learned today:** how to run my Selenium + pytest framework from **Jenkins on my local machine**, and how to make the browser and environment **selectable at build time**.

## 🧭 Flow at a glance

```
Create job → Add command → Build → Parameterize (browser, url) → Use %WORKSPACE% → (Company: fetch job and run)
```

---

## 1. Created a new job
- Created a **new Jenkins job** for the test execution.
- Opened the job's **Configure** page, where the build command is added.

## 2. Pasted the directory (from Configure)
In the job's **Configure** → build step, the first line goes to the project folder:
```bat
cd /d <file path>
```
| Part | Meaning |
|------|---------|
| `cd` | Change directory |
| `/d` | Also switches the **drive** (for example from `C:` to `D:`) |
| `<file path>` | Folder that contains the automation project |

## 3. Pasted the test command
Added the next line below the `cd` command:
```bat
python -m pytest -v -s --browser chrome --url beta.dazn.com --html=reportjenkins.html testcases
```
| Part | Meaning |
|------|---------|
| `python -m pytest` | Run pytest through Python |
| `-v` | Verbose output (shows each test name and result) |
| `-s` | Show `print()` output in the console |
| `--browser chrome` | Custom option from `conftest.py` (which browser to open) |
| `--url beta.dazn.com` | Custom option from `conftest.py` (which environment to test) |
| `--html=reportjenkins.html` | Creates an HTML report file (pytest-html) |
| `testcases` | Folder that holds the test files |

## 4. Built the job
- Clicked **Build Now**.
- The **whole test suite was executed** from Jenkins.

✅ *Result: the framework runs from Jenkins, not only from the command line.*

---

## 5. Parameterized the browser and URL
**Why:** the tests must run on **multiple browsers** and **multiple environments** (stag, beta, prod), so the values should not be hard-coded.

In the job **Configure** → **This project is parameterized** → **Choice Parameter**:

| Parameter name | Type | Choices (examples) | Used for |
|----------------|------|--------------------|----------|
| `browser` | Choice | chrome, firefox, edge | Which browser runs the tests |
| `url` | Choice | `<stag url>`, `<beta url>`, `<prod url>` | Which environment is tested |

Now **Build Now** becomes **Build with Parameters**, and the values are selected from the dropdown before each run.

## 6. Updated the command to use the parameters
Replaced the fixed values with the parameter names inside `%...%`:
```bat
cd /d D:\dazn_automation
python -m pytest -v -s --browser %browser% --url %url% --html=reportjenkins.html testcases
```
| Before | After |
|--------|-------|
| `--browser chrome` | `--browser %browser%` |
| `--url beta.dazn.com` | `--url %url%` |

> 💡 In Windows batch commands, Jenkins parameters are read with `%name%`. The parameter **name** must match exactly.

## 7. Used a custom workspace and `%WORKSPACE%`
Instead of typing the directory path inside the command:

1. Job **Configure** → **General** → scroll down and click **Advanced**.
2. Select **Use custom workspace**.
3. Paste the project **path** in the **Directory** box.
4. Go to the build step and scroll to **"See the list of available environment variables"**.
5. Find the **`WORKSPACE`** variable there.
6. Use it in the command with `%`.

**Final command:**
```bat
cd %WORKSPACE%
python -m pytest -v -s --browser %browser% --url %url% --html=reportjenkins.html testcases
```
**Benefit:** the path is set in **one place** (the workspace). The command no longer has a hard-coded folder, so it is easier to move or reuse.

---

## 🔄 How the command changed during the day

| Version | Command | Limitation / improvement |
|---------|---------|--------------------------|
| 1 | `cd /d <path>` + `--browser chrome --url beta.dazn.com` | Fixed browser, fixed environment, path typed in command |
| 2 | `cd /d D:\dazn_automation` + `--browser %browser% --url %url%` | Browser and environment selectable |
| 3 | `cd %WORKSPACE%` + `--browser %browser% --url %url%` | Path comes from the workspace setting |

---

## 🏢 Local vs company setup

| | This practice (local) | Company side |
|---|----------------------|--------------|
| Where the code is | On my machine (custom workspace points to the folder) | The job **fetches** the project and runs the test cases there |
| Who runs it | Me, from my local Jenkins | The Jenkins job on the company setup |

*What I did today was the brief version of running the script through Jenkins from local. In the company, the same idea applies, but the job fetches the code and executes the cases.*

---

## ✅ Quick summary
1. Create a Jenkins job.
2. `cd /d <path>` to reach the project.
3. Run `python -m pytest ... testcases`.
4. Build it and check the whole suite runs.
5. Add **Choice Parameters** for `browser` and `url`.
6. Use `%browser%` and `%url%` in the command.
7. Use a **custom workspace** and `cd %WORKSPACE%` instead of a typed path.

# 🔁 CI/CD Pipeline – Selenium + Pytest + Jenkins

**From code commit to test execution, reporting, and deployment.**

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate-blueviolet?style=for-the-badge)

</div>

---

## 📑 Table of Contents

1. [Overview](#1--overview)
2. [Pipeline Flow](#2--pipeline-flow)
3. [Stage-by-Stage Breakdown](#3--stage-by-stage-breakdown)
4. [Jenkins Triggers](#4--jenkins-triggers)
5. [Build Commands](#5--build-commands)
6. [Reports and Artifacts](#6--reports-and-artifacts)
7. [Sample Jenkinsfile](#7--sample-jenkinsfile)
8. [Best Practices](#8--best-practices)
9. [Key Takeaways](#-key-takeaways)

---

## 1. 📖 Overview

This pipeline automates the whole journey of a test automation change:

> **Developer → Git → GitHub → Jenkins → Selenium/Pytest → Reports → Deployment**

| Tool | Role |
|---|---|
| **Git / GitHub** | Version control and code hosting. |
| **Jenkins** | Orchestrates the pipeline (CI/CD server). |
| **Python** | Language of the automation framework. |
| **Selenium** | Browser automation. |
| **Pytest** | Test runner and reporting hooks. |

---

## 2. 🔄 Pipeline Flow

```mermaid
flowchart TD
    A([👨‍💻 Developer]) --> B[Write / Update Automation Code]
    B --> C[Git: Commit and Push]
    C --> D[(GitHub Repository)]
    D --> E{{Jenkins Trigger<br/>Webhook / Manual / Scheduled}}
    E --> F[Checkout Latest Code]
    F --> G["Install Dependencies<br/>requirements.txt"]
    G --> H["Setup Environment<br/>Python + Selenium + Pytest"]
    H --> I["Execute Test Cases<br/>Pytest"]
    I --> J{Test Results}
    J -- PASS --> K[Generate Reports<br/>HTML Report + Logs]
    J -- FAIL --> K
    K --> L[Capture Screenshots<br/>Failed Scenarios]
    L --> M[Publish Test Results]
    M --> N[Jenkins Dashboard]
    N --> O{All tests passed?}
    O -- Yes --> P[🚀 Deployment CD]
    P --> Q([🌍 Production])
    O -- No --> R([🔔 Notify Team and Fix])
    R --> B

    style A fill:#D24939,color:#fff,stroke:#D24939
    style Q fill:#43B02A,color:#fff,stroke:#43B02A
    style R fill:#E53935,color:#fff,stroke:#E53935
```

> [!IMPORTANT]
> Reports and screenshots are generated for **both** PASS and FAIL runs. The quality gate before deployment makes sure only a fully passing build reaches production.

---

## 3. 🧱 Stage-by-Stage Breakdown

| # | Stage | What happens |
|---|---|---|
| 1 | **Write / Update Code** | The developer creates or updates automation scripts. |
| 2 | **Commit & Push** | Changes go to GitHub with `git add`, `git commit`, `git push`. |
| 3 | **Jenkins Trigger** | A webhook, manual build, or schedule starts the job. |
| 4 | **Checkout** | Jenkins pulls the latest code from the repository. |
| 5 | **Install Dependencies** | Packages are installed from `requirements.txt`. |
| 6 | **Setup Environment** | Python, Selenium, and Pytest are ready to run. |
| 7 | **Execute Tests** | Pytest runs the test cases on the selected browser. |
| 8 | **Generate Reports** | An HTML report and logs are created. |
| 9 | **Capture Screenshots** | Failed scenarios save a screenshot for debugging. |
| 10 | **Publish Results** | Results appear on the Jenkins dashboard. |
| 11 | **Deployment (CD)** | A passing build is deployed. |
| 12 | **Production** | The release goes live. |

---

## 4. ⏱️ Jenkins Triggers

| Trigger | How it works | Use case |
|---|---|---|
| 🪝 **Webhook** | GitHub notifies Jenkins on every push. | Run tests on each commit. |
| 🖱️ **Manual** | Click **Build Now** or **Build with Parameters**. | On-demand runs, browser selection. |
| 🕒 **Scheduled** | Cron expression in **Build Triggers**. | Nightly regression. |

<details>
<summary><b>🕒 Example cron schedule (click to expand)</b></summary>

<br>

```text
H 2 * * 1-5
```

Runs once between 2:00 and 2:59 AM, Monday to Friday.

</details>

---

## 5. 💻 Build Commands

Use **Execute Windows batch command** in your Freestyle job:

```cmd
cd /d "<project_path>"

pip install -r requirements.txt

pytest -v -s testcases/ --browser=%browsers% --html=reports/report.html --self-contained-html
```

| Command | Description |
|---|---|
| `pip install -r requirements.txt` | Install project dependencies. |
| `--browser=%browsers%` | Browser chosen through the Jenkins Choice Parameter. |
| `--html=reports/report.html` | Generate an HTML report (needs `pytest-html`). |
| `--self-contained-html` | Embed CSS and assets in a single report file. |

> [!NOTE]
> Add `pytest-html` to `requirements.txt`. Your framework must also support the `--browser` option.

---

## 6. 📊 Reports and Artifacts

```text
project/
├── testcases/
├── reports/
│   └── report.html
├── screenshots/
│   └── test_login_failed.png
├── logs/
└── requirements.txt
```

| Output | Purpose |
|---|---|
| **HTML Report** | Readable pass/fail summary of the run. |
| **Logs** | Detailed execution trace for debugging. |
| **Screenshots** | Visual evidence of failed scenarios. |

> [!TIP]
> In Jenkins, use **Post-build Actions → Archive the artifacts** with `reports/**, screenshots/**` so every build keeps its own results.

---

## 7. 📝 Sample Jenkinsfile

<details>
<summary><b>Declarative pipeline version (click to expand)</b></summary>

<br>

```groovy
pipeline {
    agent any

    parameters {
        choice(name: 'browsers', choices: ['chrome', 'edge', 'firefox'],
               description: 'Select the browser for execution.')
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Install Dependencies') {
            steps { bat 'pip install -r requirements.txt' }
        }
        stage('Run Tests') {
            steps {
                bat 'pytest -v -s testcases/ --browser=%browsers% --html=reports/report.html --self-contained-html'
            }
        }
        stage('Deploy') {
            when { expression { currentBuild.currentResult == 'SUCCESS' } }
            steps { echo 'Deploying to production...' }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'reports/**, screenshots/**', allowEmptyArchive: true
        }
        failure {
            echo 'Build failed. Check the report and screenshots.'
        }
    }
}
```

</details>

---

## 8. ✅ Best Practices

| Practice | Why it matters |
|---|---|
| 🚦 **Gate deployment on passing tests** | Prevents broken builds reaching production. |
| 🔒 **Never hardcode credentials** | Use Jenkins credentials and environment variables. |
| 🧪 **Run browsers headless in CI** | Faster and more stable on build servers. |
| 📦 **Pin dependency versions** | Keeps builds reproducible. |
| 🗂️ **Archive reports and screenshots** | Makes failures easy to investigate later. |

---

## 🎯 Key Takeaways

| Concept | Purpose |
|---|---|
| 🪝 **Trigger** | Starts the pipeline automatically or on demand. |
| 📥 **Checkout + Install** | Builds a clean, reproducible environment. |
| 🧪 **Pytest execution** | Runs Selenium tests across browsers. |
| 📊 **Reports + Screenshots** | Explain every pass and failure. |
| 🚀 **CD** | Delivers only verified builds to production. |

---

## 🚀 Next Step

Add a **Jenkins webhook** from your GitHub repository so every push triggers this pipeline automatically.

<div align="center">

⭐ If this helped you, consider starring the repo!

</div>
