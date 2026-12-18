<div align="center">

# 🚀 Run Jenkins Locally with the WAR File

**Check Java, download `jenkins.war`, start the server, unlock Jenkins, and reach the dashboard.**

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Windows CMD](https://img.shields.io/badge/Windows%20CMD-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-blueviolet?style=for-the-badge)

</div>

---

## 📑 Table of Contents

1. [Prerequisites](#1--prerequisites)
2. [Check the Java Version](#2--check-the-java-version)
3. [Download the Jenkins WAR File](#3--download-the-jenkins-war-file)
4. [Start Jenkins](#4--start-jenkins)
5. [Open Jenkins in the Browser](#5--open-jenkins-in-the-browser)
6. [Unlock Jenkins](#6--unlock-jenkins)
7. [Install Plugins and Create the Admin User](#7--install-plugins-and-create-the-admin-user)
8. [Setup Workflow](#8--setup-workflow)
9. [Troubleshooting](#9--troubleshooting)
10. [Quick Reference](#10--quick-reference)
11. [Key Takeaways](#-key-takeaways)

---

## 1. ✅ Prerequisites

| Requirement | Details |
|---|---|
| **Java (JDK/JRE)** | A Java version supported by your Jenkins release. |
| **`jenkins.war`** | Downloaded from the official Jenkins website. |
| **Command Prompt** | Used to start the Jenkins server. |
| **Free port** | `9090` or `8080`. |

> [!NOTE]
> Current Jenkins releases require a recent Java LTS version (Java 17 or 21 at the time of writing). Check the requirements on [jenkins.io](https://www.jenkins.io/doc/book/installing/) for your version.

---

## 2. ☕ Check the Java Version

Open **Command Prompt** and run:

```cmd
java -version
```

Example output:

```text
openjdk version "17.0.x" ...
```

> [!WARNING]
> If you see `'java' is not recognized as an internal or external command`, Java is not installed or not added to your `PATH`.

---

## 3. 📥 Download the Jenkins WAR File

1. Go to the official [Jenkins download page](https://www.jenkins.io/download/).
2. Download the **Generic Java package (`.war`)**.
3. Note the folder where `jenkins.war` is saved.

---

## 4. ▶️ Start Jenkins

1. Open the folder that contains `jenkins.war`.
2. Click the address bar, type `cmd`, and press **Enter**. This opens Command Prompt in that folder.
3. Run the Jenkins command:

```cmd
java -jar jenkins.war --httpPort=9090
```

> [!TIP]
> If port `9090` is already in use, use `8080` instead:
>
> ```cmd
> java -jar jenkins.war --httpPort=8080
> ```

Keep this window open while you use Jenkins. Closing it stops the server.

Wait until the console shows:

```text
Jenkins is fully up and running
```

---

## 5. 🌐 Open Jenkins in the Browser

Open your browser and go to the port you chose:

| Port | URL |
|---|---|
| `9090` | http://localhost:9090 |
| `8080` | http://localhost:8080 |

---

## 6. 🔑 Unlock Jenkins

On the first run, Jenkins generates an **initial admin password** and prints it in the Command Prompt:

```text
*************************************************************
Jenkins initial setup is required. An admin user has been created
and a password generated.
Please use the following password to proceed to installation:

<your-generated-password>

This may also be found at:
C:\Users\<username>\.jenkins\secrets\initialAdminPassword
*************************************************************
```

1. Copy the password from the console.
2. Paste it into the **Unlock Jenkins** page.
3. Click **Continue**.

> [!IMPORTANT]
> The password is generated only the first time Jenkins starts. If you miss it, open the `initialAdminPassword` file shown in the console output.

---

## 7. 🧩 Install Plugins and Create the Admin User

### Customize Jenkins

Select **Install suggested plugins** and wait for the installation to finish.

### Create the first admin user

| Option | What to do |
|---|---|
| **Create a user** | Fill in username, password, full name, and email, then click **Save and Continue**. |
| **Skip** | Click **Skip and continue as admin** to use the initial password as the login. |

Confirm the **Jenkins URL** and click **Save and Finish**, then **Start using Jenkins**.

<details>
<summary><b>💡 Should I skip creating an admin user? (click to expand)</b></summary>

<br>

Skipping is fine for local practice and learning. If you skip, log in with the username `admin` and the initial password.

For anything shared or long-lived, create a proper admin user with your own password.

</details>

You should now see the **Jenkins Dashboard** 🎉

---

## 8. 🔄 Setup Workflow

```mermaid
flowchart TD
    A([Open Command Prompt]) --> B["java -version"]
    B --> C[Download jenkins.war]
    C --> D[Open the war folder in CMD]
    D --> E["java -jar jenkins.war --httpPort=9090"]
    E --> F{Port 9090 free?}
    F -- No --> G[Use port 8080]
    F -- Yes --> H
    G --> H[Open localhost in browser]
    H --> I[Copy password from console]
    I --> J[Unlock Jenkins]
    J --> K[Install suggested plugins]
    K --> L[Create admin user or skip]
    L --> M([Jenkins Dashboard])

    style A fill:#D24939,color:#fff,stroke:#D24939
    style M fill:#43B02A,color:#fff,stroke:#43B02A
```

---

## 9. 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| `java` is not recognized | Install Java and add it to your `PATH`. |
| Port already in use | Start Jenkins on a different port, such as `8080`. |
| Page does not load | Make sure the Command Prompt window is still running Jenkins. |
| Lost the initial password | Open `C:\Users\<username>\.jenkins\secrets\initialAdminPassword`. |
| Plugin installation fails | Check your internet connection and use **Retry**. |

---

## 10. 📘 Quick Reference

| Command | Function |
|---|---|
| `java -version` | Check the installed Java version. |
| `java -jar jenkins.war --httpPort=9090` | Start Jenkins on port 9090. |
| `java -jar jenkins.war --httpPort=8080` | Start Jenkins on port 8080. |
| `Ctrl + C` | Stop the Jenkins server in the console. |

---

## 🎯 Key Takeaways

| Concept | Purpose |
|---|---|
| ☕ **Java** | Required to run Jenkins. |
| 📦 **`jenkins.war`** | Self-contained Jenkins server. |
| 🔌 **`--httpPort`** | Chooses the port Jenkins listens on. |
| 🔑 **Initial password** | Unlocks Jenkins on the first run. |
| 🧩 **Suggested plugins** | Installs the standard set of Jenkins plugins. |

---

## 🚀 Next Step

Create your first **Freestyle Project** and run Windows batch commands with build parameters.

<div align="center">

⭐ If this helped you, consider starring the repo!

</div>
