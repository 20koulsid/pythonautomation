<div align="center">

# 🧪 Python Selenium Automation – Installation Guide

**Every tool, library, and command you need to set up a Selenium + Pytest automation framework.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![PyCharm](https://img.shields.io/badge/PyCharm-000000?style=for-the-badge&logo=pycharm&logoColor=white)
![Chrome](https://img.shields.io/badge/Google%20Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-blueviolet?style=for-the-badge)

</div>

---

## 📑 Table of Contents

1. [Setup Workflow](#1--setup-workflow)
2. [Software and Tools](#2--software-and-tools)
3. [Virtual Environment](#3--virtual-environment)
4. [Python Libraries](#4--python-libraries)
5. [One-Shot Install](#5--one-shot-install)
6. [Built-in Modules and Auto-Managed Tools](#6--built-in-modules-and-auto-managed-tools)
7. [Freeze and Restore Dependencies](#7--freeze-and-restore-dependencies)
8. [Useful Commands](#8--useful-commands)
9. [Verify Your Setup](#9--verify-your-setup)
10. [Troubleshooting](#10--troubleshooting)
11. [Key Takeaways](#-key-takeaways)

---

## 1. 🔄 Setup Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Install Python]
    B --> C[Install PyCharm and Google Chrome]
    C --> D["Create virtual environment<br/>python -m venv .venv"]
    D --> E["Activate environment<br/>.venv\Scripts\activate"]
    E --> F[Upgrade pip]
    F --> G[Install libraries]
    G --> H["Freeze to requirements.txt"]
    H --> I[Run tests with Pytest]
    I --> J([Automation framework ready])

    style A fill:#3776AB,color:#fff,stroke:#3776AB
    style J fill:#43B02A,color:#fff,stroke:#43B02A
```

---

## 2. 🧰 Software and Tools

| # | Software | How to install |
|---|---|---|
| 1 | **Python** | Download from [python.org](https://www.python.org/downloads/) |
| 2 | **pip** | `python -m ensurepip --upgrade` |
| 3 | **PyCharm** | Download from [jetbrains.com/pycharm](https://www.jetbrains.com/pycharm/) |
| 4 | **Google Chrome** | Download from [google.com/chrome](https://www.google.com/chrome/) |

> [!TIP]
> On Windows, tick **Add Python to PATH** in the Python installer. This avoids most `python is not recognized` errors.

---

## 3. 📦 Virtual Environment

A virtual environment keeps each project's libraries separate.

| # | Purpose | Command |
|---|---|---|
| 5 | Create the environment | `python -m venv .venv` |
| 6 | Activate it | `.venv\Scripts\activate` |
| 7 | Upgrade pip | `python -m pip install --upgrade pip` |

```cmd
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
```

<details>
<summary><b>💡 Activation command for other shells (click to expand)</b></summary>

<br>

| Shell | Command |
|---|---|
| Command Prompt | `.venv\Scripts\activate` |
| PowerShell | `.venv\Scripts\Activate.ps1` |
| Git Bash | `source .venv/Scripts/activate` |
| macOS / Linux | `source .venv/bin/activate` |

</details>

When active, your prompt shows `(.venv)` at the start.

---

## 4. 📚 Python Libraries

Run these inside the activated virtual environment.

| # | Library | Purpose | Install command |
|---|---|---|---|
| 8 | **Selenium** | Browser automation | `python -m pip install selenium` |
| 9 | **Pytest** | Test framework | `python -m pip install pytest` |
| 10 | **DDT** | Data-driven testing | `python -m pip install ddt` |
| 11 | **Softest** | Soft assertions | `python -m pip install softest` |
| 12 | **Pytest HTML** | HTML test reports | `python -m pip install pytest-html` |
| 13 | **OpenPyXL** | Read and write Excel files | `python -m pip install openpyxl` |
| 14 | **PyYAML** | Read YAML config files | `python -m pip install PyYAML` |
| 15 | **Requests** | API calls | `python -m pip install requests` |
| 16 | **Allure Pytest** | Allure reporting | `python -m pip install allure-pytest` |
| 17 | **Pytest-xdist** | Parallel test execution | `python -m pip install pytest-xdist` |
| 18 | **Python-dotenv** | Load `.env` variables | `python -m pip install python-dotenv` |

> [!NOTE]
> `allure-pytest` only produces result files. To open the Allure report you also need the **Allure command-line tool**, which is a separate install.

---

## 5. ⚡ One-Shot Install

Install every library with a single command:

```cmd
python -m pip install selenium pytest ddt softest pytest-html openpyxl PyYAML requests allure-pytest pytest-xdist python-dotenv
```

---

## 6. 🧩 Built-in Modules and Auto-Managed Tools

No installation is needed for these.

| # | Item | Status |
|---|---|---|
| 19 | **Selenium Manager** | Included with Selenium 4. |
| 20 | **Logging** | Built into Python. |
| 21 | **OS** | Built into Python. |
| 22 | **JSON** | Built into Python. |
| 23 | **Time** | Built into Python. |
| 24 | **Inspect** | Built into Python. |
| 26 | **ChromeDriver** | Managed automatically by Selenium Manager. |

> [!IMPORTANT]
> Selenium Manager downloads the matching ChromeDriver for you, so you normally don't install ChromeDriver by hand. It needs Google Chrome installed and an internet connection on the first run.

```python
import logging
import os
import json
import time
import inspect
```

---

## 7. 🧊 Freeze and Restore Dependencies

| # | Purpose | Command |
|---|---|---|
| 25 | Save installed packages | `python -m pip freeze > requirements.txt` |
| – | Restore them on another machine | `python -m pip install -r requirements.txt` |

```cmd
python -m pip freeze > requirements.txt
python -m pip install -r requirements.txt
```

> [!TIP]
> Commit `requirements.txt` to GitHub so Jenkins and teammates install the same versions.

---

## 8. 🛠️ Useful Commands

### Checks

| Purpose | Command |
|---|---|
| Check Python | `python --version` |
| Check pip | `python -m pip --version` |
| List installed packages | `python -m pip list` or `pip list` |
| Check dependency conflicts | `python -m pip check` |

### Running tests

| Purpose | Command |
|---|---|
| Run all tests | `python -m pytest -v -s` |
| Run a specific test | `python -m pytest test_login.py -v -s` |
| Generate an HTML report | `python -m pytest -v --html=report.html --self-contained-html` |
| Run tests in parallel | `python -m pytest -n auto` |
| Generate Allure results | `python -m pytest --alluredir=allure-results` |

### Environment

| Purpose | Command |
|---|---|
| Install from requirements | `python -m pip install -r requirements.txt` |
| Deactivate the environment | `deactivate` |

---

## 9. ✅ Verify Your Setup

Create a file named `test_setup.py`:

```python
from selenium import webdriver


def test_chrome_opens():
    driver = webdriver.Chrome()
    driver.get("https://www.google.com")
    assert "Google" in driver.title
    driver.quit()
```

Run it:

```cmd
python -m pytest test_setup.py -v -s
```

If Chrome opens and the test passes, your setup is complete 🎉

---

## 10. 🩺 Troubleshooting

| Problem | Fix |
|---|---|
| `python` is not recognized | Reinstall Python with **Add to PATH** ticked, or use `py`. |
| PowerShell blocks activation | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, or use Command Prompt. |
| `ModuleNotFoundError` | The virtual environment isn't active, or the package isn't installed in it. |
| Driver or Chrome error | Update Google Chrome and Selenium, and check your internet connection. |
| Version conflicts | Run `python -m pip check` and upgrade or pin the conflicting package. |

---

## 🎯 Key Takeaways

| Concept | Purpose |
|---|---|
| 🐍 **Python + pip** | Language and package manager. |
| 📦 **Virtual environment** | Isolates project dependencies. |
| 🌐 **Selenium + Selenium Manager** | Browser automation with automatic driver handling. |
| 🧪 **Pytest + plugins** | Test running, parallel runs, and reports. |
| 🧊 **`requirements.txt`** | Reproducible installs on any machine or Jenkins. |

---

## 🚀 Next Step

Build the framework structure (`pages/`, `testcases/`, `utilities/`, `conftest.py`) and connect it to **Jenkins** for automated runs.

<div align="center">

⭐ If this helped you, consider starring the repo!

</div>
