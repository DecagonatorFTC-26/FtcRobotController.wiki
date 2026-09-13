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
feature/david_color_sensor
feature/michael_mecanum_drive
feature/anika_limelight_detection
</code></pre><p>Use lowercase letters and underscores. Do not use spaces.</p><hr><h2>Student Development Process</h2><h3>1. Navigate to our development directory<br/> 1.1. Clone the repository</h3><pre><code class="language-bash">/c/FTC/development/
git clone https://github.com/DecagonatorFTC-26/FtcRobotController.git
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
</code></pre><p>The update must be built and tested before it is merged.</p><p>Students should not independently copy SDK files from other repositories or upgrade Gradle, Android Studio configuration, FTC SDK versions, or third-party libraries without coach approval.</p><hr><h2>Team Coding Principles</h2><ol><li><p>Understand the code before copying it.</p></li><li><p>Make one focused change per branch.</p></li><li><p>Test small changes before combining them.</p></li><li><p>Never hide errors by deleting unfamiliar code.</p></li><li><p>Ask questions when the behavior is unclear.</p></li><li><p>Document hardware names and assumptions.</p></li><li><p>Review another student’s code respectfully.</p></li><li><p>Code found online must be understood and adapted—not blindly pasted.</p></li><li><p>Working code is good; understood, tested, and maintainable code is better.</p></li><li><p>Safety takes priority over speed.</p></li></ol><hr><h2>Important Links</h2><ul><li><p><a href="https://github.com/DecagonatorFTC-26/FtcRobotController">DECAGONATOR Repository</a></p></li><li><p><a href="https://github.com/FIRST-Tech-Challenge/FtcRobotController">Official FTC SDK Repository</a></p></li><li><p><a href="https://ftc-docs.firstinspires.org/">FTC Documentation</a></p></li><li><p><a href="https://gm0.org/">Game Manual Zero</a></p></li><li><p><a href="https://docs.revrobotics.com/">REV Robotics Documentation</a></p></li><li><p><a href="https://pedropathing.com/">Pedro Pathing Documentation</a></p></li></ul><hr><h2>Need Help?</h2><p>If you are blocked:</p><ol><li><p>Read the error message completely.</p></li><li><p>Check this wiki and the repository documentation.</p></li><li><p>Run <code inline="">git status</code> and save the output.</p></li><li><p>Take a screenshot of the error if necessary.</p></li><li><p>Explain what you attempted.</p></li><li><p>Ask a mentor or coach.</p></li></ol><p>When asking for help, do not say only “it is not working.” Explain what you expected, what actually happened, and what you already tried.</p></body></html><!--EndFragment-->
</body>
</html># DECAGONATOR FTC Robot Controller Wiki
