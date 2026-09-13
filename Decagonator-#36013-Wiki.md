<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DECAGONATOR FTC Robot Controller Wiki</h1><p>Welcome to the official software wiki for <strong>DECAGONATOR FTC Team</strong>.</p><p>This repository is our team fork of the official <a href="https://github.com/FIRST-Tech-Challenge/FtcRobotController">FIRST Tech Challenge FtcRobotController</a> repository.</p><p>The purpose of this wiki is to help students and coaches consistently develop, review, test, and deploy robot code.</p><hr><h2>Repository Information</h2>
Repository | Purpose
-- | --
FIRST-Tech-Challenge/FtcRobotController | Official FIRST FTC SDK repository
DecagonatorFTC-26/FtcRobotController | DECAGONATOR team repository
origin | Our DECAGONATOR GitHub repository
upstream | Official FIRST FTC repository

<h3>Development flow</h3><pre><code class="language-text">feature/student_name_feature
              ↓
         integration
              ↓
         competition
              ↓
            master
</code></pre><h3>Branch naming convention</h3><p>Every student development branch must follow:</p><pre><code class="language-text">feature/student_name_feature_name
</code></pre><p>Examples:</p><pre><code class="language-text">feature/arun_motor_test
feature/priya_color_sensor
feature/rahul_mecanum_drive
feature/anika_limelight_detection
</code></pre><p>Use lowercase letters and underscores. Do not use spaces.</p><hr><h2>Student Development Process</h2><h3>1. Clone the repository</h3><pre><code class="language-bash">git clone https://github.com/DecagonatorFTC-26/FtcRobotController.git
cd FtcRobotController
</code></pre><h3>2. Start from the latest integration branch</h3><pre><code class="language-bash">git switch integration
git pull origin integration
</code></pre><h3>3. Create your feature branch</h3><pre><code class="language-bash">git switch -c feature/student_name_feature_name
</code></pre><h3>4. Make and review your changes</h3><p>Before committing:</p><pre><code class="language-bash">git status
git diff
</code></pre><h3>5. Commit your changes</h3><pre><code class="language-bash">git add .
git commit -m "Add motor telemetry test"
</code></pre><p>Commit messages must clearly describe the change.</p><p>Good examples:</p><pre><code class="language-text">Add front-left motor telemetry
Fix mecanum wheel direction
Create color sensor test OpMode
Add gamepad control for intake servo
</code></pre><p>Avoid unclear messages such as:</p><pre><code class="language-text">changes
updated code
testing
final fix
</code></pre><h3>6. Push your feature branch</h3><pre><code class="language-bash">git push -u origin feature/student_name_feature_name
</code></pre><h3>7. Create a pull request</h3><p>Create the pull request using:</p><pre><code class="language-text">Base branch: integration
Compare branch: feature/student_name_feature_name
</code></pre><p>The pull request must explain:</p><ul><li><p>What was changed</p></li><li><p>Why the change was needed</p></li><li><p>How the code was tested</p></li><li><p>Which robot components are affected</p></li><li><p>Any known issues or remaining work</p></li></ul><hr><h2>Pull Request Approval Rules</h2><p>All protected branches require approval from the <code inline="">FTC-coaches</code> team.</p><p>Students may:</p><ul><li><p>Create feature branches</p></li><li><p>Commit and push code</p></li><li><p>Create pull requests</p></li><li><p>Respond to review comments</p></li><li><p>Fix problems and push additional commits</p></li></ul><p>Students may not:</p><ul><li><p>Push directly to <code inline="">integration</code></p></li><li><p>Push directly to <code inline="">competition</code></p></li><li><p>Push directly to <code inline="">master</code></p></li><li><p>Merge a PR without the required coach approval</p></li><li><p>Bypass a failed build</p></li><li><p>Force-push or delete protected branches</p></li></ul><p>At least one member of <code inline="">FTC-coaches</code> must approve the pull request before it can be merged.</p><p>If new code is pushed after approval, GitHub may dismiss the old approval and require another coach review.</p><hr><h2>Pull Request Checklist</h2><p>Before requesting coach approval, confirm:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> The project builds successfully</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Code is placed under the correct <code inline="">TeamCode</code> package</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Only related files were changed</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Hardware names match the Robot Configuration</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Motors are tested at low power first</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Telemetry is included where useful</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Unused code and imports are removed</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> No passwords, tokens, or personal information are committed</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The robot behavior was tested or the PR explains why it was not tested</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The PR description is complete</p></li></ul><hr><h2>Build the Project</h2><h3>macOS or Linux</h3><pre><code class="language-bash">./gradlew build
</code></pre><h3>Windows Command Prompt or PowerShell</h3><pre><code class="language-powershell">gradlew.bat build
</code></pre><p>A successful build does not prove that the robot will behave correctly. It only confirms that the project compiles and passes configured automated checks.</p><p>Robot testing is still required.</p><hr><h2>Robot Testing Rules</h2><p>Before testing code on the physical robot:</p><ol><li><p>Place the robot on blocks if wheels may move.</p></li><li><p>Confirm that the correct OpMode is selected.</p></li><li><p>Verify the Driver Hub is connected to the correct Control Hub.</p></li><li><p>Start motor testing with low power.</p></li><li><p>Keep hands, hair, wires, and clothing away from moving mechanisms.</p></li><li><p>Have another team member ready to stop the OpMode.</p></li><li><p>Record the test result in the pull request or engineering journal.</p></li></ol><p>Never test an unfamiliar drivetrain or mechanism at full power.</p><hr><h2>Competition Code</h2><p>The <code inline="">competition</code> branch represents code approved for robot testing and competition use.</p><p>Before moving code from <code inline="">integration</code> to <code inline="">competition</code>:</p><ul><li><p>The project must build successfully.</p></li><li><p>Relevant functionality must be tested on the robot.</p></li><li><p>Known issues must be documented.</p></li><li><p>At least one coach must approve the PR.</p></li><li><p>The team must confirm the correct robot configuration.</p></li></ul><p>Do not deploy an unreviewed student feature branch as official competition code.</p><hr><h2>Official FTC SDK Updates</h2><p>Only coaches should synchronize updates from the official FTC repository.</p><pre><code class="language-bash">git fetch upstream
</code></pre><p>Official SDK updates must be introduced through a separate update branch:</p><pre><code class="language-bash">git switch integration
git pull origin integration
git switch -c chore/official_ftc_sdk_update
git merge upstream/master
</code></pre><p>The update must be built and tested before it is merged.</p><p>Students should not independently copy SDK files from other repositories or upgrade Gradle, Android Studio configuration, FTC SDK versions, or third-party libraries without coach approval.</p><hr><h2>Team Coding Principles</h2><ol><li><p>Understand the code before copying it.</p></li><li><p>Make one focused change per branch.</p></li><li><p>Test small changes before combining them.</p></li><li><p>Never hide errors by deleting unfamiliar code.</p></li><li><p>Ask questions when the behavior is unclear.</p></li><li><p>Document hardware names and assumptions.</p></li><li><p>Review another student’s code respectfully.</p></li><li><p>Code found online must be understood and adapted—not blindly pasted.</p></li><li><p>Working code is good; understood, tested, and maintainable code is better.</p></li><li><p>Safety takes priority over speed.</p></li></ol><hr><h2>Recommended Wiki Pages</h2><p>As this wiki grows, create these additional pages:</p><ul><li><p><a href="https://chatgpt.com/c/Getting-Started">Getting Started</a></p></li><li><p><a href="https://chatgpt.com/c/Git-and-GitHub-Workflow">Git and GitHub Workflow</a></p></li><li><p><a href="https://chatgpt.com/c/Branching-Strategy">Branching Strategy</a></p></li><li><p><a href="https://chatgpt.com/c/Pull-Request-Guide">Pull Request Guide</a></p></li><li><p><a href="https://chatgpt.com/c/Android-Studio-Setup">Android Studio Setup</a></p></li><li><p><a href="https://chatgpt.com/c/Building-and-Deploying">Building and Deploying</a></p></li><li><p><a href="https://chatgpt.com/c/Robot-Hardware-Configuration">Robot Hardware Configuration</a></p></li><li><p><a href="https://chatgpt.com/c/Programming-Standards">Programming Standards</a></p></li><li><p><a href="https://chatgpt.com/c/Mecanum-Drive">Mecanum Drive</a></p></li><li><p><a href="https://chatgpt.com/c/Sensors-and-Limelight">Sensors and Limelight</a></p></li><li><p><a href="https://chatgpt.com/c/Pedro-Pathing">Pedro Pathing</a></p></li><li><p><a href="https://chatgpt.com/c/Competition-Release-Process">Competition Release Process</a></p></li><li><p><a href="https://chatgpt.com/c/Troubleshooting">Troubleshooting</a></p></li><li><p><a href="https://chatgpt.com/c/Useful-FTC-Resources">Useful FTC Resources</a></p></li></ul><hr><h2>Important Links</h2><ul><li><p><a href="https://github.com/DecagonatorFTC-26/FtcRobotController">DECAGONATOR Repository</a></p></li><li><p><a href="https://github.com/FIRST-Tech-Challenge/FtcRobotController">Official FTC SDK Repository</a></p></li><li><p><a href="https://ftc-docs.firstinspires.org/">FTC Documentation</a></p></li><li><p><a href="https://gm0.org/">Game Manual Zero</a></p></li><li><p><a href="https://docs.revrobotics.com/">REV Robotics Documentation</a></p></li><li><p><a href="https://pedropathing.com/">Pedro Pathing Documentation</a></p></li></ul><hr><h2>Need Help?</h2><p>If you are blocked:</p><ol><li><p>Read the error message completely.</p></li><li><p>Check this wiki and the repository documentation.</p></li><li><p>Run <code inline="">git status</code> and save the output.</p></li><li><p>Take a screenshot of the error if necessary.</p></li><li><p>Explain what you attempted.</p></li><li><p>Ask a programming team member or coach.</p></li></ol><p>When asking for help, do not say only “it is not working.” Explain what you expected, what actually happened, and what you already tried.</p></body></html><!--EndFragment-->
</body>
</html># DECAGONATOR FTC Robot Controller Wiki

Welcome to the official software wiki for **DECAGONATOR FTC Team**.

This repository is our team fork of the official [[FIRST Tech Challenge FtcRobotController](https://github.com/FIRST-Tech-Challenge/FtcRobotController)](https://github.com/FIRST-Tech-Challenge/FtcRobotController) repository.

The purpose of this wiki is to help students and coaches consistently develop, review, test, and deploy robot code.

---

## Repository Information

| Repository                                | Purpose                           |
| ----------------------------------------- | --------------------------------- |
| `FIRST-Tech-Challenge/FtcRobotController` | Official FIRST FTC SDK repository |
| `DecagonatorFTC-26/FtcRobotController`    | DECAGONATOR team repository       |
| `origin`                                  | Our DECAGONATOR GitHub repository |
| `upstream`                                | Official FIRST FTC repository     |

Students must clone and push code only to the DECAGONATOR repository.

---

## Where We Write Robot Code

Most team-created Java code belongs inside:

```text
TeamCode/src/main/java/org/firstinspires/ftc/teamcode
```

Examples include:

* TeleOp OpModes
* Autonomous OpModes
* Drivetrain code
* Motor and servo controls
* Sensor integration
* Limelight integration
* Pedro Pathing code
* Robot hardware configuration classes
* Utility classes

Do not modify FTC SDK framework files unless a coach specifically approves the change.

---

## Branch Structure

| Branch        | Purpose                                     | Who can push or merge?      |
| ------------- | ------------------------------------------- | --------------------------- |
| `feature/*`   | Individual student development              | Students and coaches        |
| `integration` | Combined code under development and testing | Coaches through approved PR |
| `competition` | Robot-tested competition code               | Coaches through approved PR |
| `master`      | Stable team checkpoint and release history  | Coaches through approved PR |

### Development flow

```text
feature/student_name_feature
              ↓
         integration
              ↓
         competition
              ↓
            master
```

### Branch naming convention

Every student development branch must follow:

```text
feature/student_name_feature_name
```

Examples:

```text
feature/john_motor_test
feature/rajesh_color_sensor
feature/shepard_mecanum_drive
feature/riya_limelight_detection
```

Use lowercase letters and underscores. Do not use spaces.

---

## Student Development Process

### 1. Clone the repository

```bash
git clone https://github.com/DecagonatorFTC-26/FtcRobotController.git
cd FtcRobotController
```

### 2. Start from the latest integration branch

```bash
git switch integration
git pull origin integration
```

### 3. Create your feature branch

```bash
git switch -c feature/student_name_feature_name
```

### 4. Make and review your changes

Before committing:

```bash
git status
git diff
```

### 5. Commit your changes

```bash
git add .
git commit -m "Add motor telemetry test"
```

Commit messages must clearly describe the change.

Good examples:

```text
Add front-left motor telemetry
Fix mecanum wheel direction
Create color sensor test OpMode
Add gamepad control for intake servo
```

Avoid unclear messages such as:

```text
changes
updated code
testing
final fix
```

### 6. Push your feature branch

```bash
git push -u origin feature/student_name_feature_name
```

### 7. Create a pull request

Create the pull request using:

```text
Base branch: integration
Compare branch: feature/student_name_feature_name
```

The pull request must explain:

* What was changed
* Why the change was needed
* How the code was tested
* Which robot components are affected
* Any known issues or remaining work

---

## Pull Request Approval Rules

All protected branches require approval from the `FTC-coaches` team.

Students may:

* Create feature branches
* Commit and push code
* Create pull requests
* Respond to review comments
* Fix problems and push additional commits

Students may not:

* Push directly to `integration`
* Push directly to `competition`
* Push directly to `master`
* Merge a PR without the required coach approval
* Bypass a failed build
* Force-push or delete protected branches

At least one member of `FTC-coaches` must approve the pull request before it can be merged.

If new code is pushed after approval, GitHub may dismiss the old approval and require another coach review.

---

## Pull Request Checklist

Before requesting coach approval, confirm:

* [ ] The project builds successfully
* [ ] Code is placed under the correct `TeamCode` package
* [ ] Only related files were changed
* [ ] Hardware names match the Robot Configuration
* [ ] Motors are tested at low power first
* [ ] Telemetry is included where useful
* [ ] Unused code and imports are removed
* [ ] No passwords, tokens, or personal information are committed
* [ ] The robot behavior was tested or the PR explains why it was not tested
* [ ] The PR description is complete

---

## Build the Project

### macOS or Linux

```bash
./gradlew build
```

### Windows Command Prompt or PowerShell

```powershell
gradlew.bat build
```

A successful build does not prove that the robot will behave correctly. It only confirms that the project compiles and passes configured automated checks.

Robot testing is still required.

---

## Robot Testing Rules

Before testing code on the physical robot:

1. Place the robot on blocks if wheels may move.
2. Confirm that the correct OpMode is selected.
3. Verify the Driver Hub is connected to the correct Control Hub.
4. Start motor testing with low power.
5. Keep hands, hair, wires, and clothing away from moving mechanisms.
6. Have another team member ready to stop the OpMode.
7. Record the test result in the pull request or engineering journal.

Never test an unfamiliar drivetrain or mechanism at full power.

---

## Competition Code

The `competition` branch represents code approved for robot testing and competition use.

Before moving code from `integration` to `competition`:

* The project must build successfully.
* Relevant functionality must be tested on the robot.
* Known issues must be documented.
* At least one coach must approve the PR.
* The team must confirm the correct robot configuration.

Do not deploy an unreviewed student feature branch as official competition code.

---

## Official FTC SDK Updates

Only coaches should synchronize updates from the official FTC repository.

```bash
git fetch upstream
```

Official SDK updates must be introduced through a separate update branch:

```bash
git switch integration
git pull origin integration
git switch -c chore/official_ftc_sdk_update
git merge upstream/master
```

The update must be built and tested before it is merged.

Students should not independently copy SDK files from other repositories or upgrade Gradle, Android Studio configuration, FTC SDK versions, or third-party libraries without coach approval.

---

## Team Coding Principles

1. Understand the code before copying it.
2. Make one focused change per branch.
3. Test small changes before combining them.
4. Never hide errors by deleting unfamiliar code.
5. Ask questions when the behavior is unclear.
6. Document hardware names and assumptions.
7. Review another student’s code respectfully.
8. Code found online must be understood and adapted—not blindly pasted.
9. Working code is good; understood, tested, and maintainable code is better.
10. Safety takes priority over speed.

---

## Recommended Wiki Pages

As this wiki grows, create these additional pages:

* [[Getting Started](https://chatgpt.com/c/Getting-Started)](Getting-Started)
* [[Git and GitHub Workflow](https://chatgpt.com/c/Git-and-GitHub-Workflow)](Git-and-GitHub-Workflow)
* [[Branching Strategy](https://chatgpt.com/c/Branching-Strategy)](Branching-Strategy)
* [[Pull Request Guide](https://chatgpt.com/c/Pull-Request-Guide)](Pull-Request-Guide)
* [[Android Studio Setup](https://chatgpt.com/c/Android-Studio-Setup)](Android-Studio-Setup)
* [[Building and Deploying](https://chatgpt.com/c/Building-and-Deploying)](Building-and-Deploying)
* [[Robot Hardware Configuration](https://chatgpt.com/c/Robot-Hardware-Configuration)](Robot-Hardware-Configuration)
* [[Programming Standards](https://chatgpt.com/c/Programming-Standards)](Programming-Standards)
* [[Mecanum Drive](https://chatgpt.com/c/Mecanum-Drive)](Mecanum-Drive)
* [[Sensors and Limelight](https://chatgpt.com/c/Sensors-and-Limelight)](Sensors-and-Limelight)
* [[Pedro Pathing](https://chatgpt.com/c/Pedro-Pathing)](Pedro-Pathing)
* [[Competition Release Process](https://chatgpt.com/c/Competition-Release-Process)](Competition-Release-Process)
* [[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](Troubleshooting)
* [[Useful FTC Resources](https://chatgpt.com/c/Useful-FTC-Resources)](Useful-FTC-Resources)

---

## Important Links

* [[DECAGONATOR Repository](https://github.com/DecagonatorFTC-26/FtcRobotController)](https://github.com/DecagonatorFTC-26/FtcRobotController)
* [[Official FTC SDK Repository](https://github.com/FIRST-Tech-Challenge/FtcRobotController)](https://github.com/FIRST-Tech-Challenge/FtcRobotController)
* [[FTC Documentation](https://ftc-docs.firstinspires.org/)](https://ftc-docs.firstinspires.org/)
* [[Game Manual Zero](https://gm0.org/)](https://gm0.org/)
* [[REV Robotics Documentation](https://docs.revrobotics.com/)](https://docs.revrobotics.com/)
* [[Pedro Pathing Documentation](https://pedropathing.com/)](https://pedropathing.com/)

---

## Need Help?

If you are blocked:

1. Read the error message completely.
2. Check this wiki and the repository documentation.
3. Run `git status` and save the output.
4. Take a screenshot of the error if necessary.
5. Explain what you attempted.
6. Ask a programming team member or coach.

When asking for help, do not say only “it is not working.” Explain what you expected, what actually happened, and what you already tried.
