# Project 1: Build and Version a DevOps Documentation Repository

## 1. Project Overview

This project involved creating, organising, documenting, version-controlling, and publishing a technical knowledge repository using Git and GitHub.

The objective was to develop practical Git skills while building a reusable knowledge base covering Linux, Networking, Git, Docker, and Amazon Web Services (AWS).

The project was implemented using Windows, Git Bash, Git, and GitHub.

**GitHub Repository:** https://github.com/feezman/devops-documentation

**Local Repository:** `/c/gitrepos/devops-documentation`

**Primary Branch:** `main`

## 2. Project Objectives

The objectives were to:

1. Create and initialise a local Git repository.
2. Organise technical documentation into separate directories.
3. Create and maintain Markdown documentation files.
4. Configure a `.gitignore` file.
5. Track and manage file changes using Git.
6. Understand the Git staging area and commit process.
7. Create meaningful commit messages.
8. Connect a local repository to GitHub.
9. Push local commits to a remote repository.
10. Verify repository synchronisation and branch tracking.

## 3. Project Implementation

### Phase 1: Create the project directory

Created the project directory:

```bash
mkdir devops-documentation
cd devops-documentation
```

Initialised the repository:

```bash
git init
```

**What was implemented:**

A local Git repository was created to manage the project documentation and track future changes.

**Lesson learned:**

`git init` creates the hidden `.git` directory, which stores the repository's version-control information, including commits, branches, and configuration.

### Phase 2: Create the repository structure

Created the following directory structure:

```text
devops-documentation/
├── README.md
├── .gitignore
├── PROJECT-1-IMPLEMENTATION-AND-LESSONS-LEARNED.md
├── linux/
│   └── linux-commands.md
├── networking/
│   └── networking-basics.md
├── git/
│   └── git-commands.md
├── docker/
│   └── docker-notes.md
└── aws/
    └── aws-services.md
```

**What was implemented:**

The repository was divided into logical sections to make technical information easier to maintain and locate.

**Lesson learned:**

A well-organised repository improves readability, maintainability, collaboration, and future expansion.

### Phase 3: Configure Git ignore rules

Created `.gitignore` with the following rules:

```gitignore
*.log
*.tmp
.env
backup/
```

**What was implemented:**

The rules instruct Git to ignore:

- Files ending in `.log`.
- Files ending in `.tmp`.
- Files named `.env`.
- The `backup/` directory.

**Lesson learned:**

Not every file in a project should be committed.

Git ignore rules help prevent temporary files, local environment configuration, and sensitive configuration files from being accidentally tracked.

A `.gitignore` rule is not a substitute for checking whether a file is already tracked. Previously tracked files remain tracked until they are explicitly removed from the index.

### Phase 4: Create technical documentation

Five technical documentation files were created.

#### 4.1 Linux documentation

File: `linux/linux-commands.md`

Topics covered:

- File and directory management.
- User and group administration.
- System monitoring.
- File permissions.
- Linux networking commands.
- Package management.
Commands documented include:

```bash
pwd
cp
chmod
chown
df -h
free -h
ip addr
ip route
```

**Lesson learned:**

Linux command-line knowledge is essential for managing servers, troubleshooting systems, and automating infrastructure operations.

#### 4.2 Networking documentation

File: `networking/networking-basics.md`

Topics covered:

- IP addressing.
- MAC addresses.
- Common networking protocols.
- Network troubleshooting.

Commands documented include:

```bash
ip addr
ip route
ping
traceroute
nslookup
dig
ss -tulnp
curl
```

**Lesson learned:**

Networking knowledge is fundamental to cloud and DevOps engineering. Engineers must understand IP addressing, routing, DNS, connectivity, and service availability to troubleshoot infrastructure effectively.

#### 4.3 Git documentation

File: `git/git-commands.md`

Topics covered:

- Repository initialisation.
- Tracking changes.
- Staging and committing.
- Viewing commit history.
- Branch management.
- Remote repository management.

Commands documented include:

```bash
git init
git status
git add
git commit
git diff
git log
git branch
git switch
git merge
git remote
git push
git pull
git fetch
```

**Lesson learned:**

Git provides version control and allows engineers to track changes, maintain project history, collaborate, and recover earlier versions of their work.

#### 4.4 Docker documentation

File: `docker/docker-notes.md`

Topics covered:

- Docker images.
- Containers.
- Dockerfiles.
- Docker Hub.
- Volumes.
- Networks.
- Container management.
- Port mapping.

Commands documented include:

```bash
docker images
docker pull nginx
docker run
docker ps
docker stop
docker start
docker logs
docker exec
docker rm
```

A practical Docker example was documented:

```bash
docker run -d --name web-server -p 8080:80 nginx
```

**Lesson learned:**

Docker provides application containerisation, allowing applications and their dependencies to run in consistent, isolated environments.

The port mapping example demonstrates how a service running inside a container can be exposed through a host port.

#### 4.5 AWS documentation

File: `aws/aws-services.md`

AWS services documented include:

- EC2 – Compute.
- S3 – Object storage.
- VPC – Networking.
- IAM – Identity and access management.
- RDS – Managed databases.
- Route 53 – DNS.
- CloudWatch – Monitoring.
- Lambda – Serverless computing.
- EBS – Block storage.
- Elastic Load Balancing – Traffic distribution.

AWS CLI commands documented include:

```bash
aws --version
aws configure
aws sts get-caller-identity
aws s3 ls
aws ec2 describe-instances
aws ec2 describe-regions
aws iam list-users
```

**Lesson learned:**

Cloud engineers use AWS services and the AWS CLI to manage infrastructure, inspect resources, automate operations, and monitor cloud environments.

AWS credentials and secret keys must never be committed to a public Git repository.

### Phase 5: Stage and commit the initial project

Checked repository status:

```bash
git status
```

Staged the project files:

```bash
git add .
```

Checked staged changes:

```bash
git diff --cached --check
```

Created the initial commit:

```bash
git commit -m "Initial DevOps documentation structure"
```

Initial commit:

`d88cef7`

**What was implemented:**

The initial repository structure, README, `.gitignore`, and five technical documentation files were recorded in Git.

**Lesson learned:**

Git uses three important areas:

1. Working directory – where files are created and modified.
2. Staging area – where changes are prepared for a commit.
3. Repository – where committed snapshots are stored.

The `git add` command stages changes, while `git commit` records them in the repository.

### Phase 6: Update documentation and create additional commits

Four separate documentation updates were committed after the initial commit.

| Commit ID | Commit message | Documentation |
|---|---|---|
| `0cffd6c` | Add Linux file management examples | Linux |
| `12eee1a` | Add practical network troubleshooting commands | Networking |
| `c364445` | Add practical Docker container management commands | Docker |
| `d0d07c7` | Add practical AWS CLI examples | AWS |

Each update followed this workflow:

```bash
git status
git diff
git add filename
git status
git commit -m "Meaningful commit message"
```

**Lesson learned:**

It is good practice to make focused commits that represent a logical unit of work.

For example, a Linux documentation update should be committed separately from a Docker documentation update.

This makes project history easier to understand and review.

**Commit-count clarification:**

The completed repository currently has five commits in total: one initial commit and four subsequent documentation updates.

The Git command reference was included in the initial commit, so it did not receive a separate follow-up commit.

### Phase 7: Verify Git history

Used:

```bash
git log --oneline
```

This displayed the commit history in a compact format.

**Lesson learned:**

Git commit history provides a record of project development and helps engineers identify when and why changes were introduced.

### Phase 8: Create the GitHub repository

Created a public GitHub repository:

`feezman/devops-documentation`

Repository URL:

https://github.com/feezman/devops-documentation

The GitHub repository was created without an additional README, `.gitignore`, or licence because those files already existed locally.

**Lesson learned:**

A local Git repository and a GitHub repository are separate until a remote connection is configured.

### Phase 9: Connect the local repository to GitHub

Added the remote repository:

```bash
git remote add origin https://github.com/feezman/devops-documentation.git
```

Verified the connection:

```bash
git remote -v
```

**Lesson learned:**

The remote name `origin` is a conventional name for the primary remote repository.

The remote allows local Git commits to be uploaded to GitHub.

### Phase 10: Rename the branch

Renamed the local branch:

```bash
git branch -M main
```

Verified:

```bash
git branch
```

**Lesson learned:**

Git branches allow engineers to organise development work.

The `main` branch is commonly used as the primary branch of a repository.

### Phase 11: Push the project to GitHub

Uploaded the local repository:

```bash
git push -u origin main
```

GitHub confirmed:

```text
[new branch] main -> main
branch 'main' set up to track 'origin/main'
```

**Lesson learned:**

`git push` uploads local commits to a remote repository.

The `-u` option configures upstream tracking. This allows future pushes to use:

```bash
git push
```

instead of specifying the remote and branch every time.

### Phase 12: Final verification

Executed:

```bash
git status
git log --oneline --decorate
git branch -vv
```

The final repository status confirmed:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

The branch verification confirmed:

```text
* main d0d07c7 [origin/main] Add practical AWS CLI examples
```

**Lesson learned:**

A clean working tree and an up-to-date remote-tracking branch indicate that the local repository has no uncommitted changes and is synchronised with GitHub.

## 5. Challenges Encountered and Lessons Learned

### 5.1 Line-ending warnings

During staging, Git displayed warnings such as:

```text
LF will be replaced by CRLF the next time Git touches it
```

**What it means:**

- LF is the common line-ending format on Linux and Unix.
- CRLF is the common line-ending format on Windows.

**Lesson learned:**

Git can handle different line-ending conventions. These warnings did not prevent staging, committing, or pushing the project.

For future cross-platform projects, line-ending behaviour should be configured consistently.

### 5.2 Understanding untracked, modified, and staged files

During the project, Git displayed different file states.

| Git state | Meaning |
|---|---|
| Untracked | Git has not started tracking the file |
| Modified | A tracked file has changed |
| Staged | A change is prepared for the next commit |
| Committed | The change has been recorded in Git history |

**Lesson learned:**

`git status` should be used regularly to understand the state of the working directory and staging area.

### 5.3 Credential manager warning

During the GitHub push, the following warning appeared:

```text
git: 'credential-manager-core' is not a git command.
```

Despite the warning, the push succeeded.

**Lesson learned:**

Git credential-helper configuration can produce warnings if a configured helper is unavailable.

The warning did not prevent this upload, but the credential-helper configuration should be investigated and corrected separately.

### 5.4 Understanding local and remote repositories

The project began as a local repository and was later connected to GitHub.

**Lesson learned:**

Local commits are not automatically published to GitHub. A remote must be configured, and commits must be pushed.

## 6. Important Git Commands Learned

| Command | Purpose |
|---|---|
| `git init` | Initialise a repository |
| `git status` | Check repository status |
| `git add` | Stage changes |
| `git commit` | Record changes |
| `git diff` | Inspect unstaged changes |
| `git diff --cached` | Inspect staged changes |
| `git log --oneline` | View compact commit history |
| `git remote -v` | Display remote repositories |
| `git remote add origin URL` | Add a remote |
| `git branch` | Display branches |
| `git branch -M main` | Rename the current branch |
| `git push -u origin main` | Push and configure upstream tracking |
| `git push` | Push subsequent commits |
| `git pull` | Fetch and integrate remote changes |
| `git fetch` | Download remote updates without integrating them |

## 7. Overall Skills and Learning Outcomes

At the end of this project, the following practical skills were developed:

1. Creating and initialising a Git repository.
2. Organising a technical documentation repository.
3. Writing and maintaining Markdown documentation.
4. Configuring `.gitignore`.
5. Understanding working directories and staging areas.
6. Tracking file modifications.
7. Creating meaningful commits.
8. Reviewing commit history.
9. Connecting local Git repositories to GitHub.
10. Managing the primary branch.
11. Publishing repositories to GitHub.
12. Verifying local and remote synchronisation.

## 8. Practical Knowledge Applied to DevOps

The skills developed in this project are relevant to real DevOps workflows.

Examples include:

- Maintaining Linux administration documentation.
- Version-controlling network configuration files.
- Managing Dockerfiles and container deployment instructions.
- Maintaining AWS infrastructure documentation.
- Tracking changes to automation scripts.
- Collaborating with other engineers through GitHub.

Git and GitHub are foundational tools for managing code, infrastructure configuration, automation, and collaborative engineering work.

## 9. Project Conclusion

Project 1 successfully established a structured DevOps documentation repository using Git and GitHub.

The repository contains technical documentation covering Linux, Networking, Git, Docker, and AWS.

The project provided practical experience in repository creation, file organisation, staging, committing, branch management, remote configuration, and publishing to GitHub.

The completed project is available publicly at:

https://github.com/feezman/devops-documentation

**Project Status:** Completed.
