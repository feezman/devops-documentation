# Git Command Reference

## 1. Introduction

Git is a distributed version control system used to track changes in files and coordinate software development.

Git is widely used in DevOps workflows for source code management, collaboration, and version control.

## 2. Git Repository Management

| Command | Description |
|---|---|
| `git init` | Initialises a new Git repository |
| `git clone URL` | Clones an existing repository |
| `git status` | Displays the working tree status |
| `git config --list` | Displays Git configuration |

## 3. Tracking Changes

| Command | Description |
|---|---|
| `git add filename` | Stages a specific file |
| `git add .` | Stages changes in the current directory |
| `git commit -m "message"` | Saves staged changes |
| `git diff` | Displays unstaged changes |
| `git diff --cached` | Displays staged changes |

## 4. Viewing History

| Command | Description |
|---|---|
| `git log` | Displays commit history |
| `git log --oneline` | Displays a compact commit history |
| `git show` | Displays details of a commit |

## 5. Branch Management

| Command | Description |
|---|---|
| `git branch` | Lists local branches |
| `git branch branch-name` | Creates a branch |
| `git switch branch-name` | Switches to a branch |
| `git switch -c branch-name` | Creates and switches to a branch |
| `git merge branch-name` | Merges a branch into the current branch |

## 6. Remote Repository Management

| Command | Description |
|---|---|
| `git remote -v` | Displays remote repositories |
| `git remote add origin URL` | Adds a remote repository |
| `git push` | Uploads commits to a remote repository |
| `git pull` | Fetches and integrates remote changes |
| `git fetch` | Downloads remote updates without integrating them |

## 7. Practical Learning

Git helps DevOps engineers manage infrastructure code, application code, configuration files, automation scripts, and collaborative development workflows.
