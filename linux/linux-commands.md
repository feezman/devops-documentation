# Linux Command Reference

## 1. Introduction

Linux is an open-source operating system widely used in servers, cloud infrastructure, and DevOps environments.

## 2. File and Directory Management

| Command | Description |
|---|---|
| `pwd` | Display current directory |
| `ls -la` | List files, including hidden files |
| `cd` | Change directory |
| `mkdir` | Create directories |
| `touch` | Create files |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `find` | Search for files |

## 3. User Management

| Command | Description |
|---|---|
| `whoami` | Display current user |
| `id` | Display user and group IDs |
| `useradd` | Create a user |
| `usermod` | Modify a user |
| `passwd` | Change password |
| `groupadd` | Create a group |

## 4. System Monitoring

| Command | Description |
|---|---|
| `top` | Monitor running processes |
| `free -h` | Display memory usage |
| `df -h` | Display disk space |
| `uptime` | Display system uptime |
| `ps aux` | Display running processes |

## 5. Permissions

| Command | Description |
|---|---|
| `chmod` | Change file permissions |
| `chown` | Change file ownership |
| `chgrp` | Change group ownership |

## 6. Networking

| Command | Description |
|---|---|
| `ip addr` | Display IP addresses |
| `ip route` | Display routing table |
| `ping` | Test connectivity |
| `ss -tulnp` | Display listening ports |
| `hostname` | Display system hostname |

## 7. Package Management

For CentOS/RHEL:

- `dnf install package_name`
- `dnf update`
- `dnf remove package_name`

For Ubuntu/Debian:

- `apt update`
- `apt install package_name`
- `apt upgrade`

## 8. Practical Learning

These commands are useful for Linux administration, server troubleshooting, cloud infrastructure management, and DevOps automation.

## 9. File Management Examples

### Create a directory
mkdir devops-lab

### Create a file
touch notes.txt

### Copy a file
cp notes.txt backup.txt

### Rename a file
mv notes.txt linux-notes.txt

### Remove a file
rm backup.txt

### Search for files
find /var/log -name "*.log"

