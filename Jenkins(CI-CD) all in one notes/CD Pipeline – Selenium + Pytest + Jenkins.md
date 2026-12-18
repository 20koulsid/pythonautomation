<div align="center">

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
