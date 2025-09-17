# Git & GitHub

# 📚 Ultimate Git & GitHub Guide for DevOps Engineers

## 📌 Table of Contents

1. [Introduction](https://github.com/ahsaan-uddin/Git-Github/tree/main?tab=readme-ov-file#-introduction)
2. [Why Git & GitHub are Important for DevOps](https://github.com/ahsaan-uddin/Git-Github/tree/main?tab=readme-ov-file#-why-git--github-are-important-for-devops)
3. [Basic Git Concepts](https://github.com/ahsaan-uddin/Git-Github/tree/main?tab=readme-ov-file#-basic-git-concepts)
4. [Git Installation & Setup](https://github.com/ahsaan-uddin/Git-Github/tree/main?tab=readme-ov-file#-git-installation--setup)
5. [Basic Git Commands](https://github.com/ahsaan-uddin/Git-Github/tree/main?tab=readme-ov-file#-basic-git-commands)
6. [Branching & Merging](https://github.com/ahsaan-uddin/Git-Github/tree/main?tab=readme-ov-file#-branching--merging)
7. [Working with GitHub](https://github.com/ahsaan-uddin/Git-Github/tree/main?tab=readme-ov-file#-working-with-github)
8. [Git in Real DevOps Projects](https://github.com/ahsaan-uddin/Git-Github/tree/main?tab=readme-ov-file#-git-in-real-devops-projects)
9. [Advanced Git Commands](https://github.com/ahsaan-uddin/Git-Github/tree/main?tab=readme-ov-file#-advanced-git-commands)
10. [Best Practices for DevOps Engineers](https://github.com/ahsaan-uddin/Git-Github/tree/main?tab=readme-ov-file#-best-practices-for-devops-engineers)
11. [References](https://github.com/ahsaan-uddin/Git-Github/tree/main?tab=readme-ov-file#-references)

---

## 📖 Introduction

**Git** is a distributed version control system used to track changes in source code during software development.

**GitHub** is a cloud-based hosting service for Git repositories, enabling collaboration, code review, and CI/CD integrations.

---

## 💡 Why Git & GitHub are Important for DevOps

In DevOps, Git and GitHub are critical because:

- **Source Control** – Track and manage code changes.
- **Collaboration** – Multiple engineers can work together on the same codebase.
- **CI/CD Integration** – Trigger automated pipelines on code push.
- **Infrastructure as Code (IaC)** – Store Terraform, Ansible, Kubernetes manifests.
- **Audit & Rollback** – View history and revert changes when needed.

---

## 🧠 Basic Git Concepts

- **Repository (Repo)** – A directory containing your project files and history.
- **Commit** – A snapshot of your changes.
- **Branch** – A parallel version of your project.
- **Merge** – Combining changes from different branches.
- **Clone** – Copying a repository to your local machine.
- **Push/Pull** – Sending or receiving changes from a remote repository.
- **HEAD** – Pointer to the current commit.

---

## 💻 Git Installation & Setup

### Install Git

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install git -y

# CentOS/RHEL
sudo yum install git -y

# macOS (Homebrew)
brew install git

# Windows
# Download installer from <https://git-scm.com/downloads>
```

### Configure Git (One-Time Setup)

```bash

git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Check config
git config --list
```

---

## 📜 Basic Git Commands

### Create a New Repository

```bash
mkdir myproject
cd myproject
git init
```

### Clone an Existing Repository

```bash
git clone https://github.com/user/repo.git
```

### Stage & Commit Changes

```bash
git add file.txt             # Stage a file
git add .                    # Stage all changes
git commit -m "Commit message"
```

### View Status & History

```bash
git status                   # Show current changes
git log                      # Show commit history
git log --oneline --graph    # Pretty commit graph
```

### Push & Pull Changes

```bash
git push origin main         # Push local commits to remote
git pull origin main         # Fetch & merge latest changes
```

---

## 🌿 Branching & Merging

### Create & Switch Branches

```bash
git branch feature/login     # Create branch
git checkout feature/login   # Switch to branch
git checkout -b bugfix/ui    # Create & switch
```

### Merge Branches

```bash
git checkout main
git merge feature/login
```

### Delete Branches

```bash
git branch -d feature/login        # Delete local branch
git push origin --delete feature/login  # Delete remote branch
```

---

## ☁ Working with GitHub

### Create a Repository on GitHub

1. Go to [GitHub](https://github.com/)
2. Click **New Repository**
3. Name your repo, choose **Public/Private**, click **Create**

### Link Local Repo to GitHub

```bash
git remote add origin https://github.com/user/repo.git
git branch -M main
git push -u origin main
```

### Fork & Pull Request Workflow

1. **Fork** the repo to your account.
2. Clone your fork locally.
3. Make changes and push to your fork.
4. Create a **Pull Request** to the original repo.

---

## 🛠 Git in Real DevOps Projects

- **Store Terraform code** – version-controlled infrastructure.
- **Store Kubernetes manifests** – GitOps workflows.
- **Automated pipelines** – GitHub Actions/Jenkins triggers on push.
- **Secrets management** – Store encrypted credentials with GitHub Actions.

---

## 🚀 Advanced Git Commands

### Undo & Revert Changes

```bash
git restore file.txt              # Undo unstaged changes
git reset --hard HEAD~1           # Remove last commit
git revert <commit-id>            # Create a commit that undoes changes
```

### Stash Changes

```bash
git stash                         # Save uncommitted changes
git stash pop                     # Reapply stashed changes
```

### Rebase

```bash
git checkout feature/login
git rebase main                   # Apply commits on top of main
```

---

## 📏 Best Practices for DevOps Engineers

- Always **create feature branches** instead of committing to `main`.
- Write **meaningful commit messages**.
- **Pull before pushing** to avoid conflicts.
- Use `.gitignore` to avoid committing sensitive or unnecessary files.
- Tag releases for deployments:

```bash
git tag -a v1.0 -m "Release 1.0"
git push origin v1.0
```

- Use **Signed Commits** for better security:

```bash
git commit -S -m "Signed commit"
```

---

## 📚 References

- [Git Official Docs](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com/)
- [Pro Git Book](https://git-scm.com/book/en/v2)
