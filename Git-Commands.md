# Git Commands

This page contains the most frequently used Git commands to help you manage your repositories efficiently.

## Basic Git Commands

These are the fundamental Git commands to initialize a project, track changes, and push updates to GitHub.

### 1. Initializing a New Git Repository

Before you can start tracking files with Git, you need to initialize a new Git repository in the folder where you want to keep your project.

**Step 1: Navigate to your project folder:**
```bash
cd /path/to/your/project
```

**Step 2: Initialize a new Git repository:**
```bash
git init
```
This creates a new `.git` directory in your project folder, marking it as a Git repository. Now, you can start adding and tracking files with Git.

---

### 2. Checking the Status

Before staging any changes, it's helpful to check the current status of your repository.

**Command to check status:**
```bash
git status
```
This shows which files have been modified and which files are staged for commit.

---

### 3. Staging Changes

Once you've made changes to files, you'll need to stage them before committing.

**Command to stage all changes:**
```bash
git add .
```
This stages all modified files in the repository. If you only want to stage specific files, you can specify the filename:
```bash
git add <file>
```

---

### 4. Committing Changes

Once your changes are staged, you can commit them to the repository's history.

**Command to commit changes:**
```bash
git commit -m "Your commit message"
```
For example:
```bash
git commit -m "Fix login bug"
```

---

### 5. Pushing Changes to Remote Repository

If you're working with a remote repository (like GitHub), you can push your changes to the remote server.

**Step 1: Add a remote repository (if not already done):**
```bash
git remote add origin https://github.com/yourusername/your-repository.git
```

**Step 2: Push changes to the remote repository:**
```bash
git push origin main
```
This pushes your commits to the `main` branch of the remote repository. Replace `main` with your branch name if you're using a different branch.

---

### 6. Pulling Changes from Remote Repository

To get the latest changes from the remote repository and merge them with your local project, use the `git pull` command.

**Command to pull changes:**
```bash
git pull origin main
```
This pulls changes from the remote `main` branch and merges them into your local project.

---

### Quick Copy-Paste Git Commands

Here are some of the most common Git commands that you can copy-paste into your terminal:

```bash
cd /path/to/your/project
git init
```

```bash
git status
```

```bash
git add .
```

```bash
git commit -m "Your commit message"
```

```bash
git remote add origin https://github.com/yourusername/your-repository.git
git push origin main
```

```bash
git pull origin main
```

---

## Advanced Git Commands

These commands are used for more complex Git workflows such as merging, branching, and working with pull requests.

### 1. Merging Branches

When working with multiple branches, you might want to merge the changes from one branch into another.

**Command to merge a branch into the current branch:**
```bash
git merge <branch-name>
```
For example:
```bash
git merge feature-branch
```
This merges the `feature-branch` into your current branch. If there are any conflicts, Git will notify you and you'll need to resolve them.

---

### 2. Creating and Switching Branches

You can create new branches to work on different features or fixes without affecting the `main` branch.

**Command to create a new branch:**
```bash
git branch <branch-name>
```

**Command to switch to a different branch:**
```bash
git checkout <branch-name>
```

**Command to create and switch to a new branch:**
```bash
git checkout -b <branch-name>
```

---

### 3. Pull Requests on GitHub

When you're ready to merge your changes into the main branch, it's common to use **Pull Requests** on GitHub. This allows you to review and discuss changes before they are merged.

**Creating a Pull Request:**
1. Push your changes to a separate branch.
2. Go to your GitHub repository and click the "New Pull Request" button.
3. Select your branch and the branch you want to merge into (usually `main`).
4. Add a title and description, then click "Create Pull Request."

---

### 4. Resolving Merge Conflicts

If there are conflicts between branches, Git will not automatically merge them and you’ll need to resolve the conflicts manually.

**Steps to resolve merge conflicts:**
1. Git will mark the conflicted areas in the affected files. Open the file and look for conflict markers (`<<<<<<`, `======`, `>>>>>>`).
2. Manually edit the file to keep the desired changes and remove the conflict markers.
3. After resolving conflicts, stage the changes:
```bash
git add <file>
```
4. Complete the merge:
```bash
git commit
```
---

### 5. Staging Changes (Including Deleting Files)

If you delete a file from your project directory, Git will detect that change, and you need to stage it for commit.

**Command to stage deleted files:**
```bash
git rm <file>
```
For example, if you delete `old_file.txt`, you can run:
```bash
git rm old_file.txt
```
This stages the deletion of `old_file.txt`. If you want to remove a file from Git tracking but keep it in your directory, use:
```bash
git rm --cached <file>
```

Once you've staged the deleted files, you can commit and push the changes just like you would with added or modified files.

---

**Command to commit the deletion:**
```bash
git commit -m "Remove old_file.txt"
```

**Command to push the changes to the remote repository:**
```bash
git push origin main
```

---

### Handling File Deletions in Git

When you delete a file in your local directory and commit those changes, Git will remove the file from both your local repository and the remote repository (after pushing the changes). If you accidentally delete a file, you can restore it by checking out the file from a previous commit.

**Command to restore a deleted file:**
```bash
git checkout -- <file>
```

For example, if you deleted `important_file.txt` by mistake, you can restore it with:
```bash
git checkout -- important_file.txt
```
This will bring the file back from the last commit where it existed.

---

### Quick Copy-Paste Advanced Git Commands

Here are some advanced Git commands that you can copy-paste:

```bash
git merge <branch-name>
```

```bash
git branch <branch-name>
```

```bash
git checkout <branch-name>
```

```bash
git checkout -b <branch-name>
```

---

For more detailed information on Git, visit the [Git Documentation](https://git-scm.com/doc).
