## Overview
GitLab Flow is a branching strategy designed to merge the best features of **Git Flow** and **GitHub Flow**. It provides flexibility and structure to the DevOps pipeline, enabling efficient collaboration and continuous integration, with a focus on rapid feature delivery while maintaining stability in the main branch.

## GitLab Flow in Practice 🌱

### Branching Strategy: How It Works
In GitLab Flow:
- **Main Branch (main)**: Holds the production-ready code. It’s the stable branch where all changes eventually land.
- **Feature Branches**: These are used to develop new features or tasks independently, without affecting the stability of the main branch.
- **Merge Requests (MRs)**: After feature development and testing, feature branches are merged back into the main branch via merge requests.

GitLab Flow is especially suited for teams that need both flexibility in feature development and structure in release management. The following steps outline how GitLab Flow supports a smooth and efficient workflow.


### Git Merge Command: Integrating Changes 🔀

The **git merge** command is at the core of GitLab Flow, allowing for smooth integration of feature branches into the main codebase. Here’s how to use the `git merge` command in GitLab Flow:

1. **Checkout the main branch**:
    ```bash
    git checkout main
    ```

2. **Pull the latest changes from main**:
    ```bash
    git pull origin main
    ```

3. **Merge the feature branch**:
    ```bash
    git merge feature/my-feature
    ```

4. **Push the merged code**:
    ```bash
    git push origin main
    ```

## GitLab Flow Demo Video 🎥

[![GitLab Flow Demo](https://github.com/MariferVL/devops-lab-gitlabflow/blob/main/git-image.gif?raw=true)](https://drive.google.com/file/d/1Oeam4i8CL3T9MV3eORyanJ3MthzAYCFW/view?usp=sharing)

<div style="text-align: center;">
  <a href="https://drive.google.com/file/d/1Oeam4i8CL3T9MV3eORyanJ3MthzAYCFW/view?usp=sharing" target="_blank">GitLab Flow Demo</a>
</div>


## GitLab Flow: Environment Branches Diagram 🖼️


<p align="center">
    <br>
    <img src="https://gitlab.cn/docs/14.0/ee/topics/img/gitlab_flow_environment_branches.png" alt="GitLab Flow Environment Branches" width="330" />
</p>

This diagram visualizes how GitLab Flow manages code deployment across different environments. It shows how commits flow downstream from the main branch to staging, pre-production, and production branches through merge requests. This ensures that each environment is tested before code is deployed to production.

The GitLab Flow workflow supports efficient testing and deployment strategies, where code changes are integrated in multiple stages, ensuring stability and reducing conflicts.

---

## Benefits of GitLab Flow 🚀

### Increased Flexibility
GitLab Flow offers the best of both worlds—flexibility and stability. Feature development can proceed independently, allowing teams to work in parallel without interrupting the main branch.

### Streamlined Collaboration
GitLab Flow fosters efficient collaboration through Merge Requests, enabling teams to review, discuss, and test code before merging.

### Continuous Delivery
This strategy supports continuous integration and delivery by ensuring that changes are merged frequently into the main branch, allowing for faster deployments.


---

## Additional Resources 🔗

- [GitLab Flow Documentation](https://docs.gitlab.co.jp/ee/topics/gitlab_flow.html)
- [Git Merge Command Documentation](https://git-scm.com/docs/git-merge)

