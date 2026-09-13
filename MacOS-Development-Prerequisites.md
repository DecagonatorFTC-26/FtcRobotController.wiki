<html>
<body>
<!--StartFragment--><html><head></head><body><h1>macOS Development Prerequisites</h1><p>This page is for students using an Apple MacBook or Mac desktop.</p><p>Windows students should follow the <a href="https://github.com/DecagonatorFTC-26/FtcRobotController/wiki/Windows-Development-Prerequisites">Windows Development Prerequisites</a> page instead.</p><hr><h1>Git Bash vs macOS Terminal</h1><p>Mac students do not need to install Git Bash.</p>
Windows | macOS
-- | --
Uses Git Bash | Uses the built-in Terminal application
Common shell is Bash | Default shell is usually Zsh
Uses Scoop | Uses Homebrew
Windows paths such as C:\Users\Name | macOS paths such as /Users/Name
Gradle command may be gradlew.bat | Gradle command is ./gradlew

</body></html><!--EndFragment-->
</body>
</html># macOS Development Prerequisites

This page is for students using an Apple MacBook or Mac desktop.

Windows students should follow the [[Windows Development Prerequisites](https://github.com/DecagonatorFTC-26/FtcRobotController/wiki/Windows-Development-Prerequisites)](https://github.com/DecagonatorFTC-26/FtcRobotController/wiki/Windows-Development-Prerequisites) page instead.

---

# Git Bash vs macOS Terminal

Mac students do not need to install Git Bash.

| Windows                               | macOS                                  |
| ------------------------------------- | -------------------------------------- |
| Uses Git Bash                         | Uses the built-in Terminal application |
| Common shell is Bash                  | Default shell is usually Zsh           |
| Uses Scoop                            | Uses Homebrew                          |
| Windows paths such as `C:\Users\Name` | macOS paths such as `/Users/Name`      |
| Gradle command may be `gradlew.bat`   | Gradle command is `./gradlew`          |

Git Bash provides Windows with a Unix-style command-line environment. macOS already has a Unix-based command-line environment through Terminal.

The Git commands are the same on Windows and macOS:

```bash
git clone
git status
git branch
git switch
git add
git commit
git push
git pull
```

Mac students should run all Git and Gradle commands in **Terminal**.

> Do not try to run Scoop or PowerShell installation commands on a Mac.

---

# Step 1: Open Terminal

1. Press `Command + Space`.
2. Type `Terminal`.
3. Press Enter.

The prompt may look similar to:

```text
student@MacBook-Pro ~ %
```

The `%` is the Zsh prompt. Do not type the `%` when copying commands.

Check the active shell:

```bash
echo $SHELL
```

The expected result is usually:

```text
/bin/zsh
```

---

# Step 2: Check Existing Software

Run:

```bash
brew --version
git --version
java -version
javac -version
```

Review the results:

* If `brew` displays a version, Homebrew is installed.
* If `git` displays a version, Git is installed.
* If `java` displays version 17, Java 17 is installed.
* If `javac` displays version 17, the Java compiler is installed.

If all four commands work, do not reinstall the software. Continue to [[Configure Git Identity](https://chatgpt.com/c/6aa60ca1-c324-83ea-bdd5-37949ed0a09e#step-6-configure-git-identity)](#step-6-configure-git-identity).

---

# Step 3: Install Homebrew

Homebrew is the package manager used by DECAGONATOR students on macOS.

Skip this step if `brew --version` already works.

Copy and run the official Homebrew installation command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

The installer will explain what it is going to do before continuing.

The Mac may ask for the student’s computer password.

When typing a password in Terminal:

* No characters may appear on the screen.
* This is normal.
* Type the password and press Enter.

## Important Homebrew final step

At the end of installation, Homebrew may display commands under:

```text
Next steps
```

Run the commands shown by Homebrew.

The exact commands depend on whether the Mac uses Apple Silicon or an Intel processor.

After completing the installation, close Terminal and open it again.

Verify:

```bash
brew --version
```

Official Homebrew website:

https://brew.sh/

---

# Step 4: Identify the Mac Processor

Run:

```bash
uname -m
```

Possible results:

| Result   | Mac type                                       |
| -------- | ---------------------------------------------- |
| `arm64`  | Apple Silicon, such as M1, M2, M3, M4 or newer |
| `x86_64` | Intel Mac                                      |

This information may be useful when troubleshooting Homebrew or Android Studio.

---

# Step 5: Install Git

Check whether Git is installed:

```bash
git --version
```

If Git is missing or opens an installation prompt, install the Homebrew version:

```bash
brew update
brew install git
```

Close and reopen Terminal.

Verify:

```bash
git --version
```

Check the Git location:

```bash
which git
```

A Homebrew Git installation commonly appears under one of these locations:

```text
/opt/homebrew/bin/git
```

or:

```text
/usr/local/bin/git
```

---

# Step 6: Configure Git Identity

Every student must use their own name and GitHub email for commits.

Run:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

Example:

```bash
git config --global user.name "Arun Student"
git config --global user.email "arun@example.com"
```

Verify:

```bash
git config --global user.name
git config --global user.email
```

Use the email address associated with your personal GitHub account.

Do not use the team’s old shared-account email.

> Git identity determines whose name appears on a commit. It does not control GitHub login or repository permissions.

---

# Step 7: Install OpenJDK 17

DECAGONATOR uses Eclipse Temurin OpenJDK 17.

Check the existing Java version:

```bash
java -version
javac -version
```

If both commands report version 17, do not install another JDK.

If Java 17 is not installed, run:

```bash
brew install --cask temurin@17
```

The installation may request the Mac password.

Close and reopen Terminal after installation.

Verify:

```bash
java -version
javac -version
```

Both commands must report version 17.

List the Java installations detected by macOS:

```bash
/usr/libexec/java_home -V
```

Find the Java 17 installation:

```bash
/usr/libexec/java_home -v 17
```

The location may look similar to:

```text
/Library/Java/JavaVirtualMachines/temurin-17.jdk/Contents/Home
```

---

# Step 8: Configure `JAVA_HOME`

First, set `JAVA_HOME` for the current Terminal session:

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
export PATH="$JAVA_HOME/bin:$PATH"
```

Verify:

```bash
echo "$JAVA_HOME"
java -version
javac -version
```

## Make the setting permanent

Run each of these commands once:

```bash
echo 'export JAVA_HOME=$(/usr/libexec/java_home -v 17)' >> ~/.zshrc
echo 'export PATH="$JAVA_HOME/bin:$PATH"' >> ~/.zshrc
```

Reload the Zsh configuration:

```bash
source ~/.zshrc
```

Verify again:

```bash
echo "$JAVA_HOME"
java -version
javac -version
```

> Do not repeatedly run the two `echo` commands. Repeating them adds duplicate lines to `.zshrc`.

---

# Step 9: Navigate Between Folders

macOS uses forward slashes in file paths.

Show the current folder:

```bash
pwd
```

List files and folders:

```bash
ls
```

Go to the Documents folder:

```bash
cd ~/Documents
```

Enter the FTC project:

```bash
cd ~/Documents/FtcRobotController
```

Go back one folder:

```bash
cd ..
```

Paths containing spaces must be enclosed in quotation marks:

```bash
cd "~/Documents/FTC Robotics"
```

Alternatively, type `cd ` with a space and drag the folder from Finder into Terminal.

---

# Step 10: Clone or Migrate the Repository

## New student

If the FTC project has never been cloned, follow:

[[Complete New Development Setup](https://github.com/DecagonatorFTC-26/FtcRobotController/wiki/Decagonator%E2%80%9036013%E2%80%90Wiki)](https://github.com/DecagonatorFTC-26/FtcRobotController/wiki/Decagonator%E2%80%9036013%E2%80%90Wiki)

Use macOS Terminal anywhere the instructions mention Git Bash.

## Existing student

If the student previously cloned from:

```text
https://github.com/decagonatorftc/FtcRobotController
```

follow:

[[Migrate to the Organization Repository](https://github.com/DecagonatorFTC-26/FtcRobotController/wiki/Migrating-to-Org-github)](https://github.com/DecagonatorFTC-26/FtcRobotController/wiki/Migrating-to-Org-github)

The Git migration commands are the same in Git Bash and macOS Terminal.

---

# Step 11: Verify the FTC Gradle Environment

Open Terminal inside the `FtcRobotController` folder.

You can navigate manually:

```bash
cd ~/Documents/FtcRobotController
```

Confirm that you are in the correct folder:

```bash
pwd
ls
```

The project folder should contain files such as:

```text
gradlew
build.gradle
settings.gradle
TeamCode
RobotCore
```

Check the Gradle environment:

```bash
./gradlew --version
```

Find the `JVM` entry.

It must report Java 17:

```text
JVM: 17.0.x
```

Build the project:

```bash
./gradlew build
```

The expected result is:

```text
BUILD SUCCESSFUL
```

The first build may take several minutes while Gradle downloads dependencies.

---

# Step 12: Configure Android Studio

Open the FTC project in Android Studio.

Navigate to:

```text
Android Studio
→ Settings
→ Build, Execution, Deployment
→ Build Tools
→ Gradle
→ Gradle JDK
```

Depending on the Android Studio version, the menu may be named **Preferences** instead of **Settings**.

Select a Java 17 JDK.

To find the correct Java location, run:

```bash
/usr/libexec/java_home -v 17
```

Use the returned location as the Gradle JDK if Android Studio does not detect it automatically.

---

# Final Verification

Run these commands from the FTC project folder:

```bash
brew --version
git --version
java -version
javac -version
echo "$JAVA_HOME"
git config --global user.name
git config --global user.email
git remote -v
git branch --show-current
./gradlew --version
```

Confirm:

* [ ] Homebrew is installed
* [ ] Git is installed
* [ ] Java reports version 17
* [ ] `javac` reports version 17
* [ ] `JAVA_HOME` points to Java 17
* [ ] Git contains the student’s name and email
* [ ] `origin` points to `DecagonatorFTC-26/FtcRobotController`
* [ ] The current development branch begins with `feature/`
* [ ] Gradle reports JVM 17
* [ ] Android Studio uses JDK 17
* [ ] `./gradlew build` completes successfully
* [ ] The student has accepted the GitHub organization invitation

---

# Troubleshooting

## `brew: command not found`

Close and reopen Terminal.

If it still fails, review the `Next steps` displayed by the Homebrew installer.

Apple Silicon usually uses:

```text
/opt/homebrew
```

Intel Macs usually use:

```text
/usr/local
```

Do not manually change system folders. Ask a coach before making additional changes.

## `java: command not found`

Run:

```bash
/usr/libexec/java_home -V
```

If Java 17 is listed, run:

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
export PATH="$JAVA_HOME/bin:$PATH"
```

Then verify:

```bash
java -version
javac -version
```

## Java reports the wrong version

Run:

```bash
/usr/libexec/java_home -V
echo "$JAVA_HOME"
java -version
```

Send the complete output to a coach.

Do not uninstall another Java version without coach guidance.

## `permission denied: ./gradlew`

Run:

```bash
chmod +x gradlew
```

Then retry:

```bash
./gradlew --version
```

## Gradle uses the wrong Java version

Run:

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
./gradlew --stop
./gradlew --version
```

Also verify the Gradle JDK inside Android Studio.

## GitHub push permission error

Confirm that:

1. The student accepted the `DecagonatorFTC-26` organization invitation.
2. The student belongs to `FTC-students`.
3. The student is using their personal GitHub account.
4. `origin` points to the organization repository.

Check:

```bash
git remote -v
git config --global user.name
git config --global user.email
```

When GitHub asks for authentication, use the student’s GitHub account. GitHub passwords cannot be used directly for HTTPS Git operations.

---

# Command Translation Quick Reference

| Task                | Windows Git Bash            | macOS Terminal              |
| ------------------- | --------------------------- | --------------------------- |
| Show current folder | `pwd`                       | `pwd`                       |
| List files          | `ls`                        | `ls`                        |
| Change folder       | `cd folder-name`            | `cd folder-name`            |
| Show Git status     | `git status`                | `git status`                |
| Show current branch | `git branch --show-current` | `git branch --show-current` |
| Build FTC project   | `./gradlew build`           | `./gradlew build`           |
| Install software    | Scoop                       | Homebrew                    |
| Shell configuration | Usually Bash                | `~/.zshrc`                  |