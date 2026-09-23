<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Windows Development Prerequisites</h1><p>Before cloning or working on the DECAGONATOR FTC Robot Controller project, every student must install and verify:</p><ul><li><p>Scoop</p></li><li><p>Git</p></li><li><p>Git Bash</p></li><li><p>OpenJDK 17</p></li><li><p>Java compiler</p></li><li><p>Git identity</p></li></ul><h2>DECAGONATOR Software Standard</h2>
Software | Team standard
-- | --
Operating system | Windows
Package manager | Scoop
Java | Eclipse Temurin OpenJDK 17
Scoop Java package | java/temurin17-jdk
Source control | Git
GitHub repository | DecagonatorFTC-26/FtcRobotController

<blockquote><p>Java 17 means the complete <strong>JDK</strong>, not only a JRE. The JDK includes both the Java runtime and the Java compiler required to build the FTC project.</p></blockquote><hr><h1>Step 1: Check Existing Software</h1><p>Open <strong>Windows PowerShell</strong> and run:</p><pre><code class="language-powershell">scoop --version
git --version
java -version
javac -version
</code></pre><p>Review the results:</p><ul><li><p>If <code inline="">scoop</code> displays a version, Scoop is installed.</p></li><li><p>If <code inline="">git</code> displays a version, Git is installed.</p></li><li><p>If <code inline="">java</code> displays version <code inline="">17</code>, Java 17 is installed.</p></li><li><p>If <code inline="">javac</code> displays version <code inline="">17</code>, the Java 17 compiler is installed.</p></li></ul><p>If all four checks succeed, do not reinstall the software. Continue to <a href="https://chatgpt.com/c/6aa60ca1-c324-83ea-bdd5-37949ed0a09e#step-7-verify-the-ftc-gradle-environment">Verify the FTC Gradle Environment</a>.</p><p>If one or more commands are not recognized, follow the corresponding installation steps below.</p><hr><h1>Step 2: Install Scoop</h1><p>Skip this step if <code inline="">scoop --version</code> already works.</p><h2>Open PowerShell Correctly</h2><ol><li><p>Open the Windows Start menu.</p></li><li><p>Search for <strong>PowerShell</strong>.</p></li><li><p>Open a normal PowerShell window.</p></li><li><p>Do not select <strong>Run as administrator</strong>.</p></li></ol><p>Run:</p><pre><code class="language-powershell">Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
</code></pre><p>If PowerShell asks for confirmation, enter:</p><pre><code class="language-text">Y
</code></pre><p>Install Scoop using the official installer:</p><pre><code class="language-powershell">irm get.scoop.sh | iex
</code></pre><p>Close PowerShell and open a new PowerShell window.</p><p>Verify:</p><pre><code class="language-powershell">scoop --version
</code></pre><p>Do not continue until this command works.</p><p>Official Scoop installation documentation:</p><p><a href="https://github.com/ScoopInstaller/Install">https://github.com/ScoopInstaller/Install</a></p><hr><h1>Step 3: Update Scoop</h1><p>Run:</p><pre><code class="language-powershell">scoop update
</code></pre><p>This updates Scoop and its package information.</p><hr><h1>Step 4: Install Git and Git Bash</h1><p>Check whether Git is already installed:</p><pre><code class="language-powershell">git --version
</code></pre><p>If Git is not installed, run:</p><pre><code class="language-powershell">scoop install git
</code></pre><p>Close PowerShell and open it again.</p><p>Verify:</p><pre><code class="language-powershell">git --version
</code></pre><p>The output should begin with:</p><pre><code class="language-text">git version
</code></pre><p>The Scoop Git package also installs Git Bash.</p><p>Open the Windows Start menu and search for:</p><pre><code class="language-text">Git Bash
</code></pre><hr><h1>Step 5: Configure Your Git Identity</h1><p>Every student must use their own name and GitHub email address for commits.</p><p>In Git Bash, run:</p><pre><code class="language-bash">git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
</code></pre><p>Example:</p><pre><code class="language-bash">git config --global user.name "Arun Student"
git config --global user.email "arun@example.com"
</code></pre><p>Use the email address connected to your own GitHub account. Do not use the team’s old shared-account email.</p><p>Verify:</p><pre><code class="language-bash">git config --global user.name
git config --global user.email
</code></pre><p>The commands should display your own information.</p><blockquote><p>Git identity controls the author information recorded in commits. It does not give repository access. Students must also accept the DECAGONATOR GitHub organization invitation.</p></blockquote><hr><h1>Step 6: Install OpenJDK 17</h1><h2>Add the Scoop Java bucket</h2><p>Run in PowerShell:</p><pre><code class="language-powershell">scoop bucket add java
</code></pre><p>Install the team-approved OpenJDK 17 package:</p><pre><code class="language-powershell">scoop install java/temurin17-jdk
</code></pre><p>Scoop should configure both the Java executable path and <code inline="">JAVA_HOME</code>.</p><p>Close all PowerShell, Git Bash, and Android Studio windows. Then open a new PowerShell window.</p><h2>Verify Java</h2><p>Run:</p><pre><code class="language-powershell">java -version
</code></pre><p>The output must show Java version 17, similar to:</p><pre><code class="language-text">openjdk version "17.0.x"
</code></pre><p>Verify the compiler:</p><pre><code class="language-powershell">javac -version
</code></pre><p>The output must begin with:</p><pre><code class="language-text">javac 17
</code></pre><p>Verify <code inline="">JAVA_HOME</code>:</p><pre><code class="language-powershell">$env:JAVA_HOME
</code></pre><p>Display the Scoop installation location:</p><pre><code class="language-powershell">scoop prefix temurin17-jdk
</code></pre><h2>Existing OpenJDK 17 installations</h2><p>If your computer already shows:</p><pre><code class="language-text">java version: 17
javac version: 17
</code></pre><p>do not install another JDK unless a coach asks you to.</p><p>Multiple Java installations can cause Gradle and Android Studio to use different Java versions.</p><p>If <code inline="">java -version</code> reports Java 8, 11, 21, or another version, stop and ask a coach before changing or uninstalling anything.</p><hr><h1>Step 7: Verify the FTC Gradle Environment (Optional)</h1><p>Open Git Bash inside the local <code inline="">FtcRobotController</code> folder.</p><p>Run:</p><pre><code class="language-bash">./gradlew --version
</code></pre><p>Find the <code inline="">JVM</code> entry in the output.</p><p>It must show Java 17, similar to:</p><pre><code class="language-text">JVM: 17.0.x
</code></pre><p>Then test the project build:</p><pre><code class="language-bash">./gradlew build
</code></pre><p>The expected result is:</p><pre><code class="language-text">BUILD SUCCESSFUL
</code></pre><p>The first build may take several minutes because Gradle needs to download dependencies.</p><p>Do not close the terminal while Gradle is downloading or building.</p><hr><h1>Step 8: Check Android Studio’s Gradle JDK</h1><p>Open the FTC project in Android Studio.</p><p>Navigate to:</p><pre><code class="language-text">File
→ Settings
→ Build, Execution, Deployment
→ Build Tools
→ Gradle
→ Gradle JDK
</code></pre><p>Select Java 17.</p><p>If the Scoop Java installation is not listed automatically, find its location in PowerShell:</p><pre><code class="language-powershell">scoop prefix temurin17-jdk
</code></pre><p>The location should look similar to:</p><pre><code class="language-text">C:\Users\your-name\scoop\apps\temurin17-jdk\current
</code></pre><p>Use that folder as the Gradle JDK location.</p><p>Do not select a Java 8, Java 11, Java 21, or JRE-only installation.</p><hr><h1>Final Verification Checklist</h1><p>Before continuing to the repository setup, verify:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">scoop --version</code> works</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">git --version</code> works</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Git Bash opens successfully</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">java -version</code> reports version 17</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">javac -version</code> reports version 17</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">JAVA_HOME</code> contains a valid JDK path</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Git username contains the student’s own name</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Git email belongs to the student’s GitHub account</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">./gradlew --version</code> reports JVM 17</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">./gradlew build</code> completes successfully</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The student has accepted the DECAGONATOR organization invitation</p></li></ul><hr><h1>Troubleshooting</h1><h2><code inline="">scoop</code> is not recognized</h2><p>Close PowerShell and open a new PowerShell window.</p><p>Then try:</p><pre><code class="language-powershell">scoop --version
</code></pre><p>If it still fails, send a screenshot of the complete PowerShell output to a coach.</p><h2><code inline="">git</code> is not recognized</h2><p>Run:</p><pre><code class="language-powershell">scoop install git
</code></pre><p>Close and reopen PowerShell or Git Bash.</p><p>Verify:</p><pre><code class="language-powershell">git --version
</code></pre><h2><code inline="">java</code> or <code inline="">javac</code> is not recognized</h2><p>Close PowerShell, Git Bash, and Android Studio. Open a new PowerShell window and run:</p><pre><code class="language-powershell">java -version
javac -version
$env:JAVA_HOME
</code></pre><p>If the commands still fail, send all three outputs to a coach.</p><h2>Java reports the wrong version</h2><p>Run:</p><pre><code class="language-powershell">java -version
scoop list
scoop prefix temurin17-jdk
</code></pre><p>Send the complete output to a coach.</p><p>Do not uninstall Java or manually edit system environment variables unless a coach instructs you to do so.</p><h2>Gradle reports the wrong JVM</h2><p>Run:</p><pre><code class="language-bash">./gradlew --version
</code></pre><p>Then verify Android Studio’s <strong>Gradle JDK</strong> setting and select the Scoop-installed Java 17 location.</p><h2>Build fails</h2><p>Run:</p><pre><code class="language-bash">./gradlew build --stacktrace
</code></pre><p>Send the following to a coach:</p><ol><li><p>Screenshot of the complete error</p></li><li><p>Output of <code inline="">java -version</code></p></li><li><p>Output of <code inline="">javac -version</code></p></li><li><p>Output of <code inline="">./gradlew --version</code></p></li><li><p>The current Git branch from <code inline="">git branch --show-current</code></p></li></ol><p>Do not delete Gradle files, change dependency versions, or copy fixes from the internet without understanding and coach approval.</p><hr><h1>Next Step</h1><p>After all prerequisite checks pass, continue with the appropriate repository instructions:</p><ul><li><p>New students: clone the DECAGONATOR organization repository.</p></li><li><p>Existing students: migrate the old GitHub <code inline="">origin</code> to the organization repository.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>