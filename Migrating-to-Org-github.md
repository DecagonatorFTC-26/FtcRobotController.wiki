<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Repository Setup and Migration</h1><p>This page explains how students should connect their local FTC Robot Controller project to the new DECAGONATOR organization repository.</p><h2>Repository Locations</h2><h3>Current organization repository</h3><pre><code class="language-text">https://github.com/DecagonatorFTC-26/FtcRobotController
</code></pre><p>This is the repository all students must use going forward.</p><h3>Previous repository</h3><pre><code class="language-text">https://github.com/decagonatorftc/FtcRobotController
</code></pre><p>The previous repository is maintained temporarily only to help existing students migrate their work.</p><hr>
<h2><span>Which Instructions Should I Follow?</span></h2>

<table>
  <thead>
    <tr>
      <th>Your situation</th>
      <th>Follow</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>You already cloned the old repository</td>
      <td>
        <a href="#option-a-migrate-an-existing-setup">
          Option A: Migrate Existing Setup
        </a>
      </td>
    </tr>
    <tr>
      <td>You have not installed or cloned the project yet</td>
      <td>
        <a href="#option-b-clone-the-new-repository">
          Option B: Clone the New Repository
        </a>
      </td>
    </tr>
    <tr>
      <td>Your <code>origin</code> already points to <code>DecagonatorFTC-26</code></td>
      <td>No migration is required</td>
    </tr>
    <tr>
      <td>You are unsure</td>
      <td>Run <code>git remote -v</code> and ask a coach</td>
    </tr>
  </tbody>
</table>

<blockquote><p><strong>Important:</strong> Students with an existing project should not delete their project folder or clone another copy. Changing the Git remote does not affect Android Studio, Java files, Gradle configuration, local branches, or robot code.</p></blockquote><hr><h1>Option A: Migrate an Existing Setup</h1><p>These steps are only for students who previously cloned:</p><pre><code class="language-text">https://github.com/decagonatorftc/FtcRobotController
</code></pre><h2>Step 1: Open Git Bash</h2><p>Open the existing <code inline="">FtcRobotController</code> folder.</p><p>Right-click inside the folder and select:</p><pre><code class="language-text">Open Git Bash here
</code></pre><p>Verify that Git Bash is opened inside the correct repository:</p><pre><code class="language-bash">git rev-parse --show-toplevel
</code></pre><p>The command should display the location of your existing <code inline="">FtcRobotController</code> project.</p><hr><h2>Step 2: Check Your Current Work</h2><p>Run:</p><pre><code class="language-bash">git status
</code></pre><p>Check your current branch:</p><pre><code class="language-bash">git branch --show-current
</code></pre><p>Write down the branch name.</p><p>A student branch should look similar to:</p><pre><code class="language-text">feature/student_name_feature_name
</code></pre><p>Example:</p><pre><code class="language-text">feature/arun_motor_test
</code></pre><p>Do not delete, reset, or clean any files during this migration.</p><hr><h2>Step 3: Check the Current Remote</h2><p>Run:</p><pre><code class="language-bash">git remote -v
</code></pre><p>If the result contains the old location:</p><pre><code class="language-text">origin  https://github.com/decagonatorftc/FtcRobotController.git
</code></pre><p>continue with the migration.</p><p>If it already contains:</p><pre><code class="language-text">origin  https://github.com/DecagonatorFTC-26/FtcRobotController.git
</code></pre><p>your migration is already complete. Skip to <a href="https://chatgpt.com/c/6aa60ca1-c324-83ea-bdd5-37949ed0a09e#final-verification">Final Verification</a>.</p><hr><h2>Step 4: Preserve the Old Repository</h2><p>Rename the old <code inline="">origin</code> remote to <code inline="">legacy</code>:</p><pre><code class="language-bash">git remote rename origin legacy
</code></pre><p>This does not change any local files or branches. It only renames the saved GitHub connection.</p><p>Verify:</p><pre><code class="language-bash">git remote -v
</code></pre><p>Expected result:</p><pre><code class="language-text">legacy  https://github.com/decagonatorftc/FtcRobotController.git (fetch)
legacy  https://github.com/decagonatorftc/FtcRobotController.git (push)
</code></pre><hr><h2>Step 5: Add the Organization Repository</h2><p>Add the new organization repository as <code inline="">origin</code>:</p><pre><code class="language-bash">git remote add origin https://github.com/DecagonatorFTC-26/FtcRobotController.git
</code></pre><p>Verify the new URL:</p><pre><code class="language-bash">git remote get-url origin
</code></pre><p>Expected result:</p><pre><code class="language-text">https://github.com/DecagonatorFTC-26/FtcRobotController.git
</code></pre><p>Check all configured remotes:</p><pre><code class="language-bash">git remote -v
</code></pre><p>Expected result:</p><pre><code class="language-text">legacy  https://github.com/decagonatorftc/FtcRobotController.git (fetch)
legacy  https://github.com/decagonatorftc/FtcRobotController.git (push)
origin  https://github.com/DecagonatorFTC-26/FtcRobotController.git (fetch)
origin  https://github.com/DecagonatorFTC-26/FtcRobotController.git (push)
</code></pre><p>If <code inline="">upstream</code> was previously configured, it may also appear:</p><pre><code class="language-text">upstream  https://github.com/FIRST-Tech-Challenge/FtcRobotController.git
</code></pre><hr><h2>Step 6: Fetch Organization Branches</h2><p>Run:</p><pre><code class="language-bash">git fetch origin --prune
</code></pre><p>This downloads branch information from the organization repository. It does not merge code or change local files.</p><p>View the available remote branches:</p><pre><code class="language-bash">git branch -r
</code></pre><p>You should see:</p><pre><code class="language-text">origin/master
origin/integration
origin/competition
</code></pre><hr><h2>Step 7: Migrate Your Feature Branch</h2><p>Check your current branch:</p><pre><code class="language-bash">git branch --show-current
</code></pre><p>Make sure you are on your own feature branch.</p><p>Example:</p><pre><code class="language-text">feature/arun_motor_test
</code></pre><p>Push the current feature branch to the organization repository:</p><pre><code class="language-bash">git push -u origin HEAD
</code></pre><p>The <code inline="">-u</code> option connects your local feature branch to the new organization repository.</p><p>This command does not merge your code into <code inline="">integration</code>.</p><p>Verify the tracking configuration:</p><pre><code class="language-bash">git branch -vv
</code></pre><p>Your current branch should show something similar to:</p><pre><code class="language-text">feature/arun_motor_test [origin/feature/arun_motor_test]
</code></pre><p>The important part is:</p><pre><code class="language-text">origin/feature/...
</code></pre><hr><h2>Step 8: Connect Your Local Integration Branch</h2><p>Only perform this step when <code inline="">git status</code> shows that it is safe to switch branches.</p><p>Switch to <code inline="">integration</code>:</p><pre><code class="language-bash">git switch integration
</code></pre><p>Connect the local branch to the organization branch:</p><pre><code class="language-bash">git branch --set-upstream-to=origin/integration
</code></pre><p>Safely download the latest integration code:</p><pre><code class="language-bash">git pull --ff-only origin integration
</code></pre><p>If Git reports that a fast-forward is not possible, stop and ask a coach. Do not force the pull.</p><p>Return to your feature branch:</p><pre><code class="language-bash">git switch feature/student_name_feature_name
</code></pre><p>Replace <code inline="">student_name_feature_name</code> with your actual branch name.</p><hr><h1>Option B: Clone the New Repository</h1><p>Use these steps only if you have not cloned the FTC project before.</p><h2>Step 1: Select a Parent Folder</h2><p>Open Git Bash in the folder where you want to store the project.</p><p>Do not create an empty <code inline="">FtcRobotController</code> folder manually. The clone command will create it.</p><h2>Step 2: Clone the Organization Repository</h2><pre><code class="language-bash">git clone https://github.com/DecagonatorFTC-26/FtcRobotController.git
</code></pre><p>Enter the project:</p><pre><code class="language-bash">cd FtcRobotController
</code></pre><h2>Step 3: Verify the Origin</h2><pre><code class="language-bash">git remote -v
</code></pre><p>Expected result:</p><pre><code class="language-text">origin  https://github.com/DecagonatorFTC-26/FtcRobotController.git (fetch)
origin  https://github.com/DecagonatorFTC-26/FtcRobotController.git (push)
</code></pre><h2>Step 4: Create Your Feature Branch</h2><p>Start from the latest <code inline="">integration</code> branch:</p><pre><code class="language-bash">git switch integration
git pull --ff-only origin integration
</code></pre><p>Create your feature branch:</p><pre><code class="language-bash">git switch -c feature/student_name_feature_name
</code></pre><p>Example:</p><pre><code class="language-bash">git switch -c feature/arun_motor_test
</code></pre><p>Push the new branch:</p><pre><code class="language-bash">git push -u origin HEAD
</code></pre><hr><h1>Final Verification</h1><p>Every student must run:</p><pre><code class="language-bash">git remote get-url origin
git branch --show-current
git branch -vv
git status
</code></pre><p>Confirm all the following:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">origin</code> points to <code inline="">DecagonatorFTC-26/FtcRobotController</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The current working branch begins with <code inline="">feature/</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The feature branch tracks <code inline="">origin/feature/...</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> All local Java files are still present</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Android Studio opens the same project</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The feature branch appears in the organization repository</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> No unexpected files were changed or deleted</p></li></ul><p>Organization branches can be viewed here:</p><p><a href="https://github.com/DecagonatorFTC-26/FtcRobotController/branches">DECAGONATOR Repository Branches</a></p><hr><h1>Normal Student Workflow After Migration</h1><p>Start new work from <code inline="">integration</code>:</p><pre><code class="language-bash">git switch integration
git pull --ff-only origin integration
git switch -c feature/student_name_feature_name
</code></pre><p>After completing the code change:</p><pre><code class="language-bash">git status
git add .
git commit -m "Describe the completed change"
git push -u origin HEAD
</code></pre><p>Create a pull request using:</p><pre><code class="language-text">Base branch: integration
Compare branch: feature/student_name_feature_name
</code></pre><p>A coach must review and approve the pull request before it can be merged.</p><hr><h1>Troubleshooting</h1><h2>Error: <code inline="">remote origin already exists</code></h2><p>Check the current remote:</p><pre><code class="language-bash">git remote -v
</code></pre><p>If <code inline="">origin</code> already points to the organization repository, no action is required.</p><p>If <code inline="">origin</code> still points to the previous repository, update it:</p><pre><code class="language-bash">git remote set-url origin https://github.com/DecagonatorFTC-26/FtcRobotController.git
</code></pre><p>Verify:</p><pre><code class="language-bash">git remote get-url origin
</code></pre><hr><h2>Error: <code inline="">remote legacy already exists</code></h2><p>Do not run the rename command again.</p><p>Check the existing remotes:</p><pre><code class="language-bash">git remote -v
</code></pre><p>If <code inline="">legacy</code> points to the old repository and <code inline="">origin</code> points to the organization repository, the migration is already configured correctly.</p><hr><h2>Error: <code inline="">403</code> or <code inline="">permission denied</code></h2><p>Confirm that:</p><ol><li><p>You accepted the invitation to the <code inline="">DecagonatorFTC-26</code> organization.</p></li><li><p>You are a member of the <code inline="">FTC-students</code> team.</p></li><li><p>You are signing in with your own GitHub account.</p></li><li><p>The <code inline="">FTC-students</code> team has Write access to the repository.</p></li></ol><p>Check your commit identity:</p><pre><code class="language-bash">git config user.name
git config user.email
</code></pre><p>If it is incorrect, update it:</p><pre><code class="language-bash">git config user.name "Your GitHub Name"
git config user.email "your-github-email@example.com"
</code></pre><p>If Windows continues using the old shared GitHub account, remove the old <code inline="">github.com</code> entry from <strong>Windows Credential Manager</strong> and try the push again.</p><hr><h2>Error when pulling <code inline="">integration</code></h2><p>If this command fails:</p><pre><code class="language-bash">git pull --ff-only origin integration
</code></pre><p>do not use force, reset, rebase, or delete commands.</p><p>Run:</p><pre><code class="language-bash">git status
git branch -vv
</code></pre><p>Save the output and ask a coach for assistance.</p><hr><h1>Temporary Legacy Remote</h1><p>Students who migrated from the old repository will temporarily have:</p><pre><code class="language-text">legacy
</code></pre><p>Do not remove it until a coach confirms that all student branches have been migrated successfully.</p><p>After coach confirmation, it can be removed with:</p><pre><code class="language-bash">git remote remove legacy
</code></pre><p>Removing the <code inline="">legacy</code> remote does not delete local branches or local files.</p></body></html><!--EndFragment-->
</body>
</html># Repository Setup and Migration

This page explains how students should connect their local FTC Robot Controller project to the new DECAGONATOR organization repository.

## Repository Locations

### Current organization repository

```text
https://github.com/DecagonatorFTC-26/FtcRobotController
```

This is the repository all students must use going forward.

### Previous repository

```text
https://github.com/decagonatorftc/FtcRobotController
```

The previous repository is maintained temporarily only to help existing students migrate their work.

---

## Which Instructions Should I Follow?

| Your situation                                      | Follow                                                                   |
| --------------------------------------------------- | ------------------------------------------------------------------------ |
| You already cloned the old repository               | [[Option A: Migrate Existing Setup](https://chatgpt.com/c/6aa60ca1-c324-83ea-bdd5-37949ed0a09e#option-a-migrate-an-existing-setup)](#option-a-migrate-an-existing-setup)  |
| You have not installed or cloned the project yet    | [[Option B: Clone the New Repository](https://chatgpt.com/c/6aa60ca1-c324-83ea-bdd5-37949ed0a09e#option-b-clone-the-new-repository)](#option-b-clone-the-new-repository) |
| Your `origin` already points to `DecagonatorFTC-26` | No migration is required                                                 |
| You are unsure                                      | Run `git remote -v` and ask a coach                                      |

> **Important:** Students with an existing project should not delete their project folder or clone another copy. Changing the Git remote does not affect Android Studio, Java files, Gradle configuration, local branches, or robot code.

---

# Option A: Migrate an Existing Setup

These steps are only for students who previously cloned:

```text
https://github.com/decagonatorftc/FtcRobotController
```

## Step 1: Open Git Bash

Open the existing `FtcRobotController` folder.

Right-click inside the folder and select:

```text
Open Git Bash here
```

Verify that Git Bash is opened inside the correct repository:

```bash
git rev-parse --show-toplevel
```

The command should display the location of your existing `FtcRobotController` project.

---

## Step 2: Check Your Current Work

Run:

```bash
git status
```

Check your current branch:

```bash
git branch --show-current
```

Write down the branch name.

A student branch should look similar to:

```text
feature/student_name_feature_name
```

Example:

```text
feature/arun_motor_test
```

Do not delete, reset, or clean any files during this migration.

---

## Step 3: Check the Current Remote

Run:

```bash
git remote -v
```

If the result contains the old location:

```text
origin  https://github.com/decagonatorftc/FtcRobotController.git
```

continue with the migration.

If it already contains:

```text
origin  https://github.com/DecagonatorFTC-26/FtcRobotController.git
```

your migration is already complete. Skip to [[Final Verification](https://chatgpt.com/c/6aa60ca1-c324-83ea-bdd5-37949ed0a09e#final-verification)](#final-verification).

---

## Step 4: Preserve the Old Repository

Rename the old `origin` remote to `legacy`:

```bash
git remote rename origin legacy
```

This does not change any local files or branches. It only renames the saved GitHub connection.

Verify:

```bash
git remote -v
```

Expected result:

```text
legacy  https://github.com/decagonatorftc/FtcRobotController.git (fetch)
legacy  https://github.com/decagonatorftc/FtcRobotController.git (push)
```

---

## Step 5: Add the Organization Repository

Add the new organization repository as `origin`:

```bash
git remote add origin https://github.com/DecagonatorFTC-26/FtcRobotController.git
```

Verify the new URL:

```bash
git remote get-url origin
```

Expected result:

```text
https://github.com/DecagonatorFTC-26/FtcRobotController.git
```

Check all configured remotes:

```bash
git remote -v
```

Expected result:

```text
legacy  https://github.com/decagonatorftc/FtcRobotController.git (fetch)
legacy  https://github.com/decagonatorftc/FtcRobotController.git (push)
origin  https://github.com/DecagonatorFTC-26/FtcRobotController.git (fetch)
origin  https://github.com/DecagonatorFTC-26/FtcRobotController.git (push)
```

If `upstream` was previously configured, it may also appear:

```text
upstream  https://github.com/FIRST-Tech-Challenge/FtcRobotController.git
```

---

## Step 6: Fetch Organization Branches

Run:

```bash
git fetch origin --prune
```

This downloads branch information from the organization repository. It does not merge code or change local files.

View the available remote branches:

```bash
git branch -r
```

You should see:

```text
origin/master
origin/integration
origin/competition
```

---

## Step 7: Migrate Your Feature Branch

Check your current branch:

```bash
git branch --show-current
```

Make sure you are on your own feature branch.

Example:

```text
feature/arun_motor_test
```

Push the current feature branch to the organization repository:

```bash
git push -u origin HEAD
```

The `-u` option connects your local feature branch to the new organization repository.

This command does not merge your code into `integration`.

Verify the tracking configuration:

```bash
git branch -vv
```

Your current branch should show something similar to:

```text
feature/arun_motor_test [origin/feature/arun_motor_test]
```

The important part is:

```text
origin/feature/...
```

---

## Step 8: Connect Your Local Integration Branch

Only perform this step when `git status` shows that it is safe to switch branches.

Switch to `integration`:

```bash
git switch integration
```

Connect the local branch to the organization branch:

```bash
git branch --set-upstream-to=origin/integration
```

Safely download the latest integration code:

```bash
git pull --ff-only origin integration
```

If Git reports that a fast-forward is not possible, stop and ask a coach. Do not force the pull.

Return to your feature branch:

```bash
git switch feature/student_name_feature_name
```

Replace `student_name_feature_name` with your actual branch name.

---

# Option B: Clone the New Repository

Use these steps only if you have not cloned the FTC project before.

## Step 1: Select a Parent Folder

Open Git Bash in the folder where you want to store the project.

Do not create an empty `FtcRobotController` folder manually. The clone command will create it.

## Step 2: Clone the Organization Repository

```bash
git clone https://github.com/DecagonatorFTC-26/FtcRobotController.git
```

Enter the project:

```bash
cd FtcRobotController
```

## Step 3: Verify the Origin

```bash
git remote -v
```

Expected result:

```text
origin  https://github.com/DecagonatorFTC-26/FtcRobotController.git (fetch)
origin  https://github.com/DecagonatorFTC-26/FtcRobotController.git (push)
```

## Step 4: Create Your Feature Branch

Start from the latest `integration` branch:

```bash
git switch integration
git pull --ff-only origin integration
```

Create your feature branch:

```bash
git switch -c feature/student_name_feature_name
```

Example:

```bash
git switch -c feature/arun_motor_test
```

Push the new branch:

```bash
git push -u origin HEAD
```

---

# Final Verification

Every student must run:

```bash
git remote get-url origin
git branch --show-current
git branch -vv
git status
```

Confirm all the following:

* [ ] `origin` points to `DecagonatorFTC-26/FtcRobotController`
* [ ] The current working branch begins with `feature/`
* [ ] The feature branch tracks `origin/feature/...`
* [ ] All local Java files are still present
* [ ] Android Studio opens the same project
* [ ] The feature branch appears in the organization repository
* [ ] No unexpected files were changed or deleted

Organization branches can be viewed here:

[[DECAGONATOR Repository Branches](https://github.com/DecagonatorFTC-26/FtcRobotController/branches)](https://github.com/DecagonatorFTC-26/FtcRobotController/branches)

---

# Normal Student Workflow After Migration

Start new work from `integration`:

```bash
git switch integration
git pull --ff-only origin integration
git switch -c feature/student_name_feature_name
```

After completing the code change:

```bash
git status
git add .
git commit -m "Describe the completed change"
git push -u origin HEAD
```

Create a pull request using:

```text
Base branch: integration
Compare branch: feature/student_name_feature_name
```

A coach must review and approve the pull request before it can be merged.

---

# Troubleshooting

## Error: `remote origin already exists`

Check the current remote:

```bash
git remote -v
```

If `origin` already points to the organization repository, no action is required.

If `origin` still points to the previous repository, update it:

```bash
git remote set-url origin https://github.com/DecagonatorFTC-26/FtcRobotController.git
```

Verify:

```bash
git remote get-url origin
```

---

## Error: `remote legacy already exists`

Do not run the rename command again.

Check the existing remotes:

```bash
git remote -v
```

If `legacy` points to the old repository and `origin` points to the organization repository, the migration is already configured correctly.

---

## Error: `403` or `permission denied`

Confirm that:

1. You accepted the invitation to the `DecagonatorFTC-26` organization.
2. You are a member of the `FTC-students` team.
3. You are signing in with your own GitHub account.
4. The `FTC-students` team has Write access to the repository.

Check your commit identity:

```bash
git config user.name
git config user.email
```

If it is incorrect, update it:

```bash
git config user.name "Your GitHub Name"
git config user.email "your-github-email@example.com"
```

If Windows continues using the old shared GitHub account, remove the old `github.com` entry from **Windows Credential Manager** and try the push again.

---

## Error when pulling `integration`

If this command fails:

```bash
git pull --ff-only origin integration
```

do not use force, reset, rebase, or delete commands.

Run:

```bash
git status
git branch -vv
```

Save the output and ask a coach for assistance.

---

# Temporary Legacy Remote

Students who migrated from the old repository will temporarily have:

```text
legacy
```

Do not remove it until a coach confirms that all student branches have been migrated successfully.

After coach confirmation, it can be removed with:

```bash
git remote remove legacy
```

Removing the `legacy` remote does not delete local branches or local files.