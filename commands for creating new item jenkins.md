<div align="center">

# ⚙️ Jenkins Freestyle Project & Build Parameters

**Create a Freestyle job, run Windows batch commands, use variables, and build with dynamic parameters.**

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Windows CMD](https://img.shields.io/badge/Windows%20CMD-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%20→%20Intermediate-blueviolet?style=for-the-badge)

</div>

---

## 📑 Table of Contents

1. [Create a Freestyle Project](#1--create-a-freestyle-project)
2. [Execute Windows Batch Commands](#2--execute-windows-batch-commands)
3. [Using Variables in Batch Commands](#3--using-variables-in-batch-commands)
4. [Parameterized Builds](#4--parameterized-builds)
5. [Choice Parameter – Browser Selection](#5--choice-parameter--browser-selection)
6. [Display Parameter Values Using ECHO](#6--display-parameter-values-using-echo)
7. [Jenkins Build Parameter Types](#7--jenkins-build-parameter-types)
8. [Windows CMD – Quick Reference](#8--windows-cmd--quick-reference)
9. [Execution Workflow](#9--execution-workflow)
10. [Key Takeaways](#-key-takeaways)

---

## 1. 🆕 Create a Freestyle Project

1. Open **Jenkins**.
2. Select **New Item**.
3. Enter the project name: `cmd_prompt`.
4. Select **Freestyle project**.
5. Click **OK**.

---

## 2. 💻 Execute Windows Batch Commands

> **Navigate to:**
> `Job → Configure → Build Steps → Add build step → Execute Windows batch command`

Add the following commands:

```cmd
cd /d "<project_path>"
mkdir jenkins
dir > output.txt
```

| Command | Description |
|---|---|
| `cd /d` | Navigate to the project directory. |
| `mkdir jenkins` | Create a new directory. |
| `dir > output.txt` | Store the directory listing in a text file. |

**▶️ Run it:** `Apply` → `Save` → `Build Now`

> [!TIP]
> Open **Build History → Console Output** and verify the generated folder and file in your project directory.

---

## 3. 🔤 Using Variables in Batch Commands

Instead of hardcoding directory and output filenames, use variables.

```cmd
cd /d "<project_path>"

SET directory=jenkins1
mkdir %directory%

SET output-file=output2
dir > %output-file%.txt
```

| Syntax | Purpose |
|---|---|
| `SET directory=jenkins1` | Assign a value to a variable. |
| `%directory%` | Retrieve the variable value. |
| `mkdir %directory%` | Create a directory using the variable. |
| `dir > %output-file%.txt` | Save directory information to a variable-based filename. |

**✅ Output:** a directory named `jenkins1` and a file named `output2.txt`.

---

## 4. 🎛️ Parameterized Builds

> [!NOTE]
> **Why use parameters?**
> When directory names, filenames, or browser selections change on every run, editing the batch script each time is unnecessary. Jenkins build parameters accept values dynamically.

### Enable Parameterization

> **Navigate to:** `Job → Configure → General → This project is parameterized`

| Parameter Type | Name | Default Value |
|---|---|---|
| String Parameter | `output-directory` | `jenkins1` |
| String Parameter | `output-file` | `output2` |

Click **Apply → Save**.

### Use Parameters in Batch Commands

Remove the `SET` commands, because Jenkins now provides the values.

```cmd
cd /d "<project_path>"

mkdir "%output-directory%"
dir > "%output-file%.txt"
```

<details>
<summary><b>📦 Example: Build with Parameters (click to expand)</b></summary>

<br>

| Parameter | Input |
|---|---|
| `output-directory` | `jenkins2` |
| `output-file` | `report3` |

**Generated output:**

```text
project/
├── jenkins2/
└── report3.txt
```

</details>

The same Jenkins job can now create different directories and output files without changing the batch commands.

---

## 5. 🌐 Choice Parameter – Browser Selection

For Selenium automation, you may need to run test cases across multiple browsers. Instead of typing browser names manually, use a **Choice Parameter**.

> **Navigate to:** `Configure → General → This project is parameterized → Add Parameter → Choice Parameter`

| Field | Value |
|---|---|
| Name | `browsers` |
| Choices | `chrome`, `edge`, `firefox` |
| Description | Select the browser for execution. |

### Retrieve the Selected Browser

```cmd
echo %browsers%
```

```text
chrome
```

### Execute Selenium Pytest Tests

```cmd
pytest -v -s testcases/ --browser=%browsers%
```

| Argument | Description |
|---|---|
| `-v` | Verbose test execution. |
| `-s` | Display print statements. |
| `testcases/` | Test directory. |
| `--browser` | Pass the selected browser to Pytest. |

> [!IMPORTANT]
> The framework must define and support the `--browser` command-line option (for example, via `pytest_addoption` in `conftest.py`).

<details>
<summary><b>🧩 Sample <code>conftest.py</code> option (click to expand)</b></summary>

<br>

```python
# conftest.py
def pytest_addoption(parser):
    parser.addoption("--browser", action="store", default="chrome",
                     help="Browser to run tests on: chrome | edge | firefox")
```

</details>

---

## 6. 📢 Display Parameter Values Using ECHO

The `echo` command displays the value stored in a variable.

```cmd
echo %first_name%
```

If the Jenkins String Parameter `first_name` has the value `Sidharth`, the console displays:

```text
Sidharth
```

This helps verify that Jenkins parameters are passed correctly to Windows batch commands.

---

## 7. 🧾 Jenkins Build Parameter Types

| Parameter | Description | Example |
|---|---|---|
| **String Parameter** | Accepts user-defined text. | Directory name, filename |
| **Choice Parameter** | Provides predefined options. | Chrome, Edge, Firefox |
| **Boolean Parameter** | Accepts true/false values. | Run regression tests |

---

## 8. 📘 Windows CMD – Quick Reference

| Command | Function |
|---|---|
| `cd /d` | Change drive and directory. |
| `mkdir` | Create a directory. |
| `dir` | List files and directories. |
| `>` | Redirect output (overwrite). |
| `>>` | Append output to a file. |
| `SET` | Define an environment variable. |
| `%variable%` | Access a variable's value. |
| `echo` | Display a value. |

---

## 9. 🔄 Execution Workflow

```mermaid
flowchart TD
    A([Create Freestyle Project]) --> B[Configure Build Steps]
    B --> C[Execute Windows Batch Command]
    C --> D[Configure CMD Commands]
    D --> E[Enable Parameterized Builds]
    E --> F[Add String / Choice / Boolean Parameters]
    F --> G[Pass Parameters to Batch Commands]
    G --> H[Build with Parameters]
    H --> I[Verify Console Output]
    I --> J([Check Generated Files and Directories])

    style A fill:#D24939,color:#fff,stroke:#D24939
    style J fill:#43B02A,color:#fff,stroke:#43B02A
```

---

## 🎯 Key Takeaways

| Concept | Purpose |
|---|---|
| 🆕 **Freestyle Project** | Creates and manages a Jenkins job. |
| 💻 **Windows Batch Commands** | Executes CMD commands through Jenkins. |
| 🔤 **Variables** | Avoid hardcoding values in scripts. |
| 🎛️ **Build Parameters** | Pass dynamic values during job execution. |
| 🌐 **Choice Parameters** | Select browsers for Selenium automation. |

---

## 🚀 Next Step

Integrate Jenkins with the **Selenium-Pytest framework** to execute automated test cases using browser parameters.

<div align="center">

⭐ If this helped you, consider starring the repo!

</div>
