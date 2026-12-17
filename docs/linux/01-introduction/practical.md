
# Practical Implementation — Introduction to Linux

## 1. Learning Objectives

After completing this practical session, students will be able to:

- Interact with the Linux terminal.
- Identify Linux operating system information.
- Understand the current user and working directory.
- Create files and directories.
- Perform basic file operations.
- Examine system resources.
- Execute a basic shell script.

## 2. Prerequisites

- A Linux operating system, preferably Ubuntu.
- Access to a terminal.
- A regular user account.

!!! note
    Windows users can use WSL or a Linux virtual machine.
    macOS users should use a Linux virtual machine or
    container for Linux-specific exercises.

## 3. Lab 01 — Understanding the Environment

Execute the following commands:

```bash
whoami
hostname
pwd
date
uname -a
cat /etc/os-release
```

| Command | Purpose |
| --- | --- |
| `whoami` | Display current username |
| `hostname` | Display system hostname |
| `pwd` | Display current working directory |
| `date` | Display system date and time |
| `uname -a` | Display kernel information |
| `cat /etc/os-release` | Identify Linux distribution |

### Expected Result

Students should be able to identify their username,
hostname, Linux distribution and kernel version.

## 4. Lab 02 — Creating a Workspace

```bash
mkdir -p ~/devops-labs/chapter-01
cd ~/devops-labs/chapter-01
pwd
ls -la
```

### Expected Result

A dedicated practice directory is created inside the
user's home directory.

## 5. Lab 03 — File and Directory Operations

```bash
mkdir -p notes scripts logs
touch notes/introduction.txt
ls -l
ls -l notes
```

Write content into a file:

```bash
echo "My DevOps learning journey begins here." > notes/introduction.txt
cat notes/introduction.txt
```

Append additional content:

```bash
echo "Chapter 01: Linux Introduction" >> notes/introduction.txt
cat notes/introduction.txt
```

!!! info
    The `>` operator overwrites a file.
    The `>>` operator appends content.

## 6. Lab 04 — Copying and Moving Files

```bash
cp notes/introduction.txt notes/backup.txt
mv notes/backup.txt notes/introduction-backup.txt
ls -l notes
```

### Expected Result

The notes directory should contain:

```text
introduction.txt
introduction-backup.txt
```

## 7. Lab 05 — Searching and Reading Files

```bash
cat notes/introduction.txt
head -n 1 notes/introduction.txt
tail -n 1 notes/introduction.txt
wc -l notes/introduction.txt
grep "Linux" notes/introduction.txt
find . -type f
```

### Student Task

- Count the number of lines in the file.
- Search for the word Linux.
- Display all files inside the practice directory.

## 8. Lab 06 — Understanding System Resources

```bash
uptime
free -h
df -h
lsblk
ps
```

| Command | Purpose |
| --- | --- |
| `uptime` | System running time and load |
| `free -h` | Memory utilization |
| `df -h` | Filesystem disk usage |
| `lsblk` | Block storage devices |
| `ps` | Process information |

!!! note
    Commands such as `free` and `lsblk` are Linux-specific
    and may not be available directly on macOS.

## 9. Lab 07 — Understanding Permissions

```bash
touch notes/permissions.txt
ls -l notes/permissions.txt

chmod 644 notes/permissions.txt

ls -l notes/permissions.txt
```

Expected permission:

```text
-rw-r--r--
```

- Owner: Read and write.
- Group: Read.
- Others: Read.

## 10. Lab 08 — Your First Shell Script

Create a shell script:

```bash
nano scripts/system-info.sh
```

Add the following code:

```bash
#!/bin/bash

echo "===== System Information ====="

echo "Current User: $(whoami)"
echo "Hostname: $(hostname)"
echo "Current Directory: $(pwd)"
echo "Date: $(date)"
echo "Kernel: $(uname -r)"

echo "===== Report Completed ====="
```

Save and exit the editor.

Make the script executable:

```bash
chmod +x scripts/system-info.sh
```

Execute the script:

```bash
./scripts/system-info.sh
```

## 11. Lab 09 — Generate a System Report

Redirect the script output into a log file:

```bash
./scripts/system-info.sh > logs/system-report.txt
```

Verify the report:

```bash
cat logs/system-report.txt
```

## 12. Expected Final Directory Structure

```text
chapter-01/
├── notes/
│   ├── introduction.txt
│   ├── introduction-backup.txt
│   └── permissions.txt
├── scripts/
│   └── system-info.sh
└── logs/
    └── system-report.txt
```

## 13. Practical Completion Checklist

- [ ] Identified Linux distribution.
- [ ] Identified current user and hostname.
- [ ] Created files and directories.
- [ ] Practiced copying and moving files.
- [ ] Searched file contents.
- [ ] Examined system resources.
- [ ] Understood basic file permissions.
- [ ] Created and executed a shell script.
- [ ] Generated a system information report.

## 14. Summary

In this practical session, we learned how to interact
with a Linux system, manage files, examine system
information and execute a basic automation script.

These skills form the foundation of Linux
administration and DevOps engineering.

## Next Step

Continue with [Real-World Examples](examples.md).
