# Week 10: DevOps & AWS Developer Tools
Git, CodeCommit, CI/CD, CodeBuild, CodeDeploy, CodePipeline

Notes:
- Pull code from Git → AWS CodeCommit
- Push code from CodeCommit → Git
- Manage CodeCommit repository branches
- Understand CI/CD fundamentals
- Compare CI/CD paradigms
- Utilize common DevOps tools
- Design automation pipelines

## 📚 Topic Overview

### 2.1 Working With Code Repositories

#### Git & CodeCommit Fundamentals
- **Git**: Distributed version control, local-first
- **CodeCommit**: AWS-managed Git service
- **Pull**: fetch + merge (remote → local)
- **Push**: upload local commits → remote

#### Essential Git Commands

git clone <repo-url>
git config --local user.name "Name"
git config --local user.email "Email"
git add <file>
git commit -m "message"
git push -u origin main
git pull
git log
git branch
git checkout <branch>
git fetch origin

### 2.2 Branching Strategy

#### Benefits
- Enables parallel development
- Maintains main branch stability
- Structures change management

#### Workflow Example
# Create branch
git checkout -b MyNewBranch <commit-id>

# Push to CodeCommit
git push origin MyNewBranch

# Fetch in new environment
git fetch origin
git checkout MyNewBranch

## 🔄 CI/CD Concepts

### Goals
- Automate integration & deployment
- Minimize human error
- Accelerate delivery
- Enhance team collaboration

### CI (Continuous Integration)
Frequent code merges with automated validation

### CD Comparison
| Model | Trigger | Characteristic |
|-------|----------|----------------|
| Continuous Delivery | Manual approval | Deployment-ready |
| Continuous Deployment | Automated | No human gates |

### Pipeline Stages
1. **Code**: Developer commits
2. **Build**: Compile & package
3. **Test**: Multiple testing layers
4. **Release**: Version artifacts
5. **Deploy**: Environment deployment
6. **Monitor**: Health tracking

## 🛠️ AWS Developer Tools

### 4.1 AWS CodeCommit
- Source control service
- Version management
- Event triggers
- Pipeline integration

### 4.2 AWS CodeBuild
- Build automation
- Test execution
- Parallel processing
- CloudWatch logging

### 4.3 AWS CodeDeploy

Features:
- Multiple deployment targets
- AppSpec configuration
- Deployment strategies
- Automatic rollbacks

### 4.4 AWS CodePipeline

graph LR
    A[CodeCommit] --> B[CodeBuild]
    B --> C[CodeDeploy]
    C --> D[Production]

### 4.5 AWS X-Ray
- Request tracing
- Performance analysis
- Microservice debugging

### 4.6 Amazon CloudWatch
- Monitoring platform
- Metrics collection
- Pipeline insights
- Alerting system

# 🚀 Git Command Reference Guide

## 🛠️ Setup & Configuration

# Initial setup of Git identity
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Repository setup
git init                    # 📁 Create new Git repo
git clone <url>            # 📥 Clone existing repo


## 📋 Basic Operations

# Core commands
git status                # 📊 Show working tree status
git add <file>           # ➕ Stage file for commit
git add .                # ➕ Stage all changes
git commit -m "<msg>"    # 💾 Record changes
git push                 # ⬆️ Upload to remote
git pull                # ⬇️ Download from remote


## 🌿 Branch Management

# Branch operations
git branch                # 📝 List branches
git branch <name>        # ✨ Create branch
git checkout <branch>    # 🔄 Switch branches
git checkout -b <name>   # 🆕 Create & switch
git merge <branch>       # 🔗 Merge branches
git branch -d <branch>   # 🗑️ Delete branch


## 👀 Inspection & Comparison

# View changes
git log                  # 📜 View history
git log --oneline       # 📜 Compact history
git diff                # 🔍 Show changes
git diff --staged       # 🔍 Show staged changes
git show <commit>       # 📖 Show commit details

## ↩️ Change Management

# Undo operations
git restore <file>      # ⏪ Discard changes
git reset <file>        # ❌ Unstage changes
git reset --hard HEAD   # ⚠️ Reset everything
git revert <commit>     # ↩️ Undo commit

## 🌐 Remote Operations

# Remote repository commands
git remote -v           # 📡 List remotes
git fetch              # 📥 Get remote changes
git push origin <branch># ⬆️ Upload branch
git pull origin <branch># ⬇️ Download branch

## 📦 Stash Operations

# Temporary storage
git stash              # 💼 Save changes
git stash list         # 📋 List saves
git stash pop         # 📤 Apply & remove
git stash apply       # 📥 Apply & keep


## 🎯 Best Practices
- ✍️ Write clear commit messages
- 🔄 Pull before pushing
- 🌿 Use feature branches
- 🎯 Keep commits focused
- 📝 Document significant changes

## 🔄 Common Workflows

# Feature development
git checkout -b feature/new-feature
git add .
git commit -m "✨ Add new feature"
git push origin feature/new-feature

# Sync with main
git checkout main
git pull
git checkout feature/new-feature
git merge main

# Complete feature
git checkout main
git merge feature/new-feature
git push

## 🔧 Advanced Operations

# History modification
git rebase -i HEAD~3   # 📝 Interactive rebase
git commit --amend     # ✏️ Edit last commit
git cherry-pick <hash> # 🍒 Copy commit

# Debugging tools
git bisect start      # 🔍 Find bugs
git blame <file>      # 👤 Show authors
git reflog            # 📜 Reference log

## 🏷️ Release Management

# Tags and versions
git tag                # 📋 List tags
git tag -a v1.0 -m    # 🏷️ Create tag
git push --tags       # ⬆️ Upload tags


### 📚 Additional Resources
AWS Documentation
[AWS Developer Tools Documentation](https://aws.amazon.com/developer/tools/)
[AWS CI/CD Best Practices](https://aws.amazon.com/devops/continuous-integration/)
[CodeDeploy User Guide](https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html)
[CodeDeploy Security Guide](https://docs.aws.amazon.com/codedeploy/latest/userguide/security.html)
[CodeDeploy Best Practices](https://docs.aws.amazon.com/codedeploy/latest/userguide/best-practices.html)
Git & GitHub Resources
[Git Official Documentation](https://git-scm.com/doc)
[GitHub Learning Guides](https://guides.github.com/)
[Git Cheat Sheet (PDF)](https://education.github.com/git-cheat-sheet-education.pdf)
