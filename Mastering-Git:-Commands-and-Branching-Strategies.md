

### **Git and Version Control** 📌

- **Git**: A distributed version control system to track code changes.
- **Platforms**: GitHub, GitLab, Bitbucket - Platforms to host remote repositories and collaborate on projects.
- **Git Configuration**:
  ```bash
  git config --global user.name "Your Name"
  git config --global user.email "youremail@example.com"
  ```

### **Initialize and Clone a Repository** 🌱

- **Initialize a local repository**:
  ```bash
  git init
  ```
- **Clone a remote repository**:
  ```bash
  git clone URL
  ```

### **Basic Git Workflow** 🔄

- **Add a file to staging**:
  ```bash
  git add file.txt
  ```
- **Commit changes**:
  ```bash
  git commit -m "Message"
  ```
- **Push changes to the remote repository**:
  ```bash
  git push origin main
  ```
- **Pull changes from the remote repository**:
  ```bash
  git pull origin main
  ```

### **Review Changes** 🔍

- **Check modified files**:
  ```bash
  git status
  ```
- **View differences before committing**:
  ```bash
  git diff
  ```

### **Branching Commands** 🌿

- **Create and switch branches**:
  ```bash
  git branch new-branch
  git checkout new-branch  # Old method
  git switch new-branch    # New method
  ```

- **Merge branches**:
  ```bash
  git checkout main
  git merge new-branch
  ```

  - **Fast-forward**: ➡️ Direct merge if there are no conflicting changes.
  - **Three-way Merge**: ➡️ A merge commit is created if there are changes in both branches.

- **Rebase**: ➡️ Move commits from one branch onto another for a cleaner history.
  ```bash
  git checkout new-branch
  git rebase main
  ```

- **Cherry-pick**: 🍒 Apply a specific commit to another branch.
  ```bash
  git checkout main
  git cherry-pick <commit-hash>
  ```

- **Reset vs. Revert**:
  ```bash
  git reset --hard HEAD~1   # Remove last commit and changes
  git revert HEAD           # Create a new commit that reverts the previous one
  ```

- **Manage tags**: 🏷️
  ```bash
  git tag v1.0
  git tag -a v1.0 -m "Version 1.0"
  git push origin v1.0
  ```

- **Stashing**: 📦 Temporarily save changes without committing.
  ```bash
  git stash
  git stash pop
  ```

### **Branching Strategies** 📚

- **Git Flow**:
  - **Main Branch**: The stable production branch.
  - **Develop Branch**: The main development branch.
  - **Feature Branches**: For developing new features.
  - **Release Branches**: For preparing releases.
  - **Hotfix Branches**: For quick fixes to production.

- **GitHub Flow**:
  - **Main Branch**: The production-ready branch.
  - **Feature Branches**: Created from the main branch for new features and bug fixes.
  - Merge changes back into the main branch via pull requests.

- **GitLab Flow**:
  - **Main Branch**: The stable production branch.
  - **Environment Branches**: For different environments like staging, pre-production, and production.
  - Use of merge requests to merge changes from feature branches into environment branches.

- **Trunk-based Development**:
  - **Main Branch**: The only long-lived branch.
  - **Feature Flags**: Used to enable or disable features in the main branch.
  - Short-lived feature branches merged back into the main branch frequently.

Each strategy has its own advantages and is suitable for different types of projects and team dynamics. Detailed guides and examples for each strategy can be found in their respective documentation.

### **Collaboration and Workflows** 🤝

- **Configure a remote repository**:
  ```bash
  git remote add origin URL
  git remote -v
  ```

- **Pull vs Fetch**:
  ```bash
  git fetch  # Fetch changes from the remote repository (without merging)
  git pull   # Fetch and merge changes from the remote repository
  ```

- **Resolve merge conflicts**:
  If there are conflicts when doing a `git merge`:
  1. ✏️ Edit the files with conflicts.
  2. ✔️ Mark conflicts resolved with `git add file`.
  3. 📝 Commit with `git commit -m "Conflict resolved"`.

### **CI/CD Integration and Automation** ⚙️

- **Git in DevOps environments (GitOps)**: A strategy that uses Git as the single source of truth for infrastructure and deployments.
- **CI/CD Integration**:
  - GitHub Actions: CI/CD in GitHub
  - GitLab CI/CD: Automated pipelines in GitLab
  - Jenkins: Automation with Git

- **Webhooks and triggers**: Enable automatic actions on push or merge events.

### **Git Security** 🔒

- **Best Practices**:
  - 🚫 Do not upload credentials to Git (`.gitignore`, environment variables).
  - 🛡️ Sign commits with GPG for authenticity.
    ```bash
    git config --global commit.gpgsign true
    ```

- **Auditing and Debugging**:
  ```bash
  git blame file.txt        # See who changed each line
  git log --patch           # View history with changes
  git bisect start          # Identify the commit that introduced a bug
  ```

- **Optimization and Debugging**:
  ```bash
  git log --oneline --graph  # Visualize commit history
  git reflog                 # View recent actions in Git
  git fsck                   # Check repository integrity
  ```

- **Interactive Rebase (`git rebase -i`)**: Modify commits before merging.
  ```bash
  git rebase -i HEAD~3  # Edit the last 3 commits
  ```

  Options in interactive rebase:
  - `pick`: ✔️ Keep the commit.
  - `edit`: ✏️ Modify the commit.
  - `squash`: 📦 Combine commits into one.
  - `drop`: ❌ Remove a commit.

### **Final Tips** 💡

- Use `git log --oneline --graph` to visualize the commit history.
- Before merging, use `git fetch` and `git diff origin/main` to review changes.
- Avoid `git push --force` in shared repos to prevent overwriting others' changes.
- Use `git stash` before switching branches if you have uncommitted changes.
