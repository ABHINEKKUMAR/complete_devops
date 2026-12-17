
# Practice Assignments — Introduction to Linux

## 1. Introduction

These assignments are designed to help students develop
practical Linux skills through independent learning.

The objective is not to obtain marks or grades.
The objective is to understand Linux, practise commands,
solve problems and develop confidence in using the
terminal.

!!! tip "Learning Approach"
    Attempt every exercise independently before
    referring to the solutions. If you encounter an
    error, investigate and try to solve it.

---

## 2. Prerequisites

Before starting these assignments, complete:

- [Linux Theory](theory.md)
- [Linux Commands](commands.md)
- [Practical Implementation](practical.md)
- [Real-World Examples](examples.md)
- [Troubleshooting](troubleshooting.md)

### Recommended Environment

- Ubuntu Linux.
- Linux virtual machine, WSL or dedicated lab environment.
- Access to a terminal.
- Bash shell.
- A regular user account.

### Practice Workspace

Create a dedicated directory:

```bash
mkdir -p ~/devops-assignments/chapter-01

cd ~/devops-assignments/chapter-01
```

Perform all file modification exercises inside this
directory unless otherwise instructed.

---

## 3. Assignment 01 — Conceptual Understanding

### Objective

Understand the fundamental concepts of Linux.

Answer the following questions in your own words:

1. What is an operating system?
2. What is Linux?
3. What is the difference between Linux and Unix?
4. What is the Linux kernel?
5. What is a shell?
6. What is the difference between a shell and a terminal?
7. What is a Linux distribution?
8. Name five Linux distributions.
9. Why is Linux popular for server administration?
10. Why do DevOps engineers use Linux?
11. What is the difference between GUI and CLI?
12. What is an open-source operating system?
13. What is the root user?
14. What is the difference between an absolute path
    and a relative path?
15. What is the purpose of the PATH environment variable?

### Learning Outcome

You should be able to explain basic Linux concepts
without depending entirely on memorized definitions.

---

## 4. Assignment 02 — Exploring Your Linux Environment

### Difficulty: Beginner

### Objective

Become familiar with the Linux terminal.

Find the following information using Linux commands:

1. Current username.
2. Current working directory.
3. System hostname.
4. Current date and time.
5. Linux distribution.
6. Linux kernel version.
7. System architecture.
8. Current shell information.
9. Home directory location.
10. System uptime.

### Expected Deliverable

Create a file named `environment-report.txt`
containing the information you collected.

### Bonus Challenge

Generate the report using command output redirection
instead of manually copying the results.

---

## 5. Assignment 03 — File and Directory Management

### Difficulty: Beginner

### Objective

Understand basic filesystem operations.

Create the following directory structure:

```text
company/
├── development/
│   ├── frontend/
│   └── backend/
├── operations/
│   ├── scripts/
│   └── logs/
└── backup/
```

### Tasks

1. Create all required directories.
2. Create a file named `app.txt` inside `frontend`.
3. Create a file named `server.txt` inside `backend`.
4. Add meaningful text to both files.
5. Display their contents.
6. Copy both files into the backup directory.
7. Rename the backed-up `app.txt` to `app-v1.txt`.
8. Display all files in the company directory.
9. Create a hidden file named `.environment`.
10. List the hidden files.

### Constraint

Complete the entire exercise using the terminal,
without creating files through the graphical file manager.

---

## 6. Assignment 04 — Understanding File Paths

### Difficulty: Beginner

Using the directory structure created previously:

1. Navigate to the frontend directory.
2. Display your current working directory.
3. Navigate to the backend directory using a relative path.
4. Navigate to the backup directory using an absolute path.
5. Return to the previous working directory.
6. Return to your home directory.
7. Navigate directly to the assignment workspace.
8. Explain the purpose of:

    - `.`
    - `..`
    - `~`
    - `/`
    - `-` when used with `cd`

### Learning Outcome

You should understand how Linux resolves file and
directory paths.

---

## 7. Assignment 05 — Text Processing and Searching

### Difficulty: Beginner to Intermediate

### Objective

Learn to inspect and filter application information.

Create a file named `application.log` containing:

```text
INFO Application started
INFO User login successful
WARNING High memory usage
ERROR Database connection failed
INFO Retrying database connection
ERROR Request timed out
INFO Database connection restored
WARNING Disk utilization increased
ERROR Invalid request received
INFO Application running normally
```

### Tasks

1. Display the complete file.
2. Display the first three lines.
3. Display the last three lines.
4. Find all ERROR messages.
5. Find all WARNING messages.
6. Count the total number of lines.
7. Count the ERROR messages.
8. Display error messages with line numbers.
9. Save error messages into `errors.log`.
10. Save warnings into `warnings.log`.
11. Search for the word database without case sensitivity.
12. Combine the error and warning files into a new
    file named `incident-summary.log`.

### Expected Verification

The original file contains:

- 10 log entries.
- 3 ERROR messages.
- 2 WARNING messages.
- 5 INFO messages.

Try to verify these values using Linux commands.

---

## 8. Assignment 06 — File Permissions

### Difficulty: Beginner to Intermediate

Create three files:

```text
public.txt
private.txt
deploy.sh
```

### Tasks

1. Inspect the default permissions of each file.
2. Configure `public.txt` so that:

    - Owner can read and write.
    - Group can read.
    - Others can read.

3. Configure `private.txt` so that only its owner
   can read and write.
4. Configure `deploy.sh` so that its owner can
   read, write and execute it, with no access
   for group or others.
5. Verify the resulting permissions.
6. Express each permission using numeric notation.
7. Explain the meaning of read, write and execute.
8. Explain why giving everyone full permissions
   is generally unsafe.

### Expected Permission Patterns

```text
public.txt   -rw-r--r--
private.txt  -rw-------
deploy.sh    -rwx------
```

!!! warning
    Do not practise permission changes on operating
    system files or production configurations.

---

## 9. Assignment 07 — System Resource Monitoring

### Difficulty: Intermediate

### Scenario

You are working as a junior DevOps engineer.
Your manager asks you to inspect a Linux server.

### Tasks

Find and record:

1. Total physical memory.
2. Available memory.
3. Swap utilization.
4. Filesystem disk utilization.
5. Available disk capacity.
6. System uptime.
7. Number of processing units available.
8. Current system load averages.
9. Running processes.
10. Processes consuming the most CPU and memory.

### Analysis Questions

- Does low free memory always indicate a problem?
- What can happen when a filesystem becomes full?
- What is the difference between system load
  and CPU utilization?
- Why should system resource usage be monitored?

### Expected Deliverable

Create a file named `system-analysis.md`
containing the results and your observations.

---

## 10. Assignment 08 — Process Management

### Difficulty: Intermediate

### Objective

Understand the lifecycle of a Linux process.

Start a temporary practice process:

```bash
sleep 300 &
```

### Tasks

1. Identify the process ID.
2. Verify that the process is running.
3. Understand its parent process ID.
4. Determine which user owns the process.
5. List background jobs in the current shell.
6. Bring the practice job into the foreground.
7. Suspend the practice process.
8. Resume it in the background.
9. Terminate only your practice process.
10. Verify that the process has stopped.

### Conceptual Questions

- What is a process?
- What is a PID?
- What is a PPID?
- What is a foreground process?
- What is a background process?
- What is the difference between suspending
  and terminating a process?

!!! warning
    Do not terminate unrelated system processes.

---

## 11. Assignment 09 — Backup and Recovery

### Difficulty: Intermediate

### Scenario

You are responsible for updating an application
configuration file.

Create a file named `app.conf` containing:

```text
APP_NAME=DevOpsAcademy
PORT=8080
MODE=development
LOG_LEVEL=INFO
```

### Tasks

1. Create a backup directory.
2. Copy the configuration into the backup directory.
3. Include a timestamp in the backup filename.
4. Modify the original configuration.
5. Change the port from 8080 to 9090.
6. Change the mode from development to production.
7. Compare the original and modified configurations.
8. Identify all changed settings.
9. Restore the original configuration.
10. Verify that the restored file matches the backup.

### Learning Outcome

Understand the importance of preserving existing
configurations before making changes.

---

## 12. Assignment 10 — Shell Script Development

### Difficulty: Intermediate

### Objective

Develop your first independent system information script.

Create a script named `system-info.sh`.

The script should display:

- Report date and time.
- Current hostname.
- Current username.
- Linux distribution.
- Kernel version.
- Current working directory.
- Memory utilization.
- Disk utilization.
- System uptime.

### Requirements

1. Include an appropriate Bash shebang.
2. Add meaningful comments.
3. Use command substitution where needed.
4. Organize the output into readable sections.
5. Make the script executable.
6. Execute the script.
7. Save its output into a report file.
8. Use a timestamp in the report filename.

### Expected Output Format

```text
====================================
       SYSTEM INFORMATION REPORT
====================================

Date:
Hostname:
Username:
Operating System:
Kernel Version:

---------- MEMORY USAGE ----------

---------- DISK USAGE ------------

---------- SYSTEM UPTIME ----------

====================================
         REPORT COMPLETED
====================================
```

The actual values must be collected automatically
from your Linux environment.

---

## 13. Assignment 11 — Troubleshooting Challenges

### Difficulty: Intermediate

For every challenge, document:

- Error message.
- Possible cause.
- Diagnostic commands.
- Solution.
- Verification.

### Challenge A — Command Not Found

Execute an intentionally incorrect command.

Identify why the command failed and explain how to
verify whether a command is installed.

### Challenge B — Permission Denied

Create a valid Bash script without execute permission.

Attempt to run it, investigate the error and correct it.

### Challenge C — Missing File

Attempt to read a file that does not exist in the
current directory.

Investigate the current path and resolve the problem.

### Challenge D — Directory Already Exists

Create a directory and attempt to create it again.

Find a command option that allows directory creation
without an error when it already exists.

### Challenge E — Directory Not Empty

Create a practice directory containing one file.

Attempt to remove the directory using `rmdir`.

Inspect the contents and remove only the known
practice file before removing the directory.

### Challenge F — Port Already in Use

Start a local Python HTTP server on port 8080,
bound to the loopback interface.

Attempt to start another server using the same
address and port.

Investigate the conflict.

Resolve it using another port or by stopping your
first practice server.

### Challenge G — Incorrect Configuration

Create two sample configuration files containing
different port numbers.

Identify the changed configuration using an
appropriate comparison command.

---

## 14. Assignment 12 — Real-World DevOps Scenarios

### Difficulty: Intermediate

### Scenario 1 — Application Not Responding

A user reports that an application is not responding.

Explain how you would investigate:

- Server uptime.
- Available memory.
- Disk capacity.
- Running processes.
- Listening ports.
- Application logs.

Do not restart the application without collecting
relevant diagnostic information.

### Scenario 2 — Application Deployment

A developer provides source files and configuration
files for a new application.

Design an appropriate directory structure for:

- Source code.
- Configuration.
- Logs.
- Scripts.
- Backups.
- Reports.

Explain why separating these components is useful.

### Scenario 3 — Disk Utilization Alert

A monitoring system reports that a filesystem is
approaching its capacity limit.

Identify the commands you would use to:

- Examine filesystem utilization.
- Check inode availability.
- Investigate directory sizes.
- Identify large files.

Explain why random deletion is not an appropriate
first response.

### Scenario 4 — Application Errors

You receive a log file containing hundreds of entries.

Explain how you would:

- Extract errors.
- Count errors.
- Display recent errors.
- Search for database connection failures.
- Generate an incident summary.

### Scenario 5 — Configuration Change Failure

An application stops functioning after a configuration
change.

Explain how you would:

- Identify recent changes.
- Compare configuration files.
- Validate the configuration.
- Restore an approved backup when necessary.
- Verify that the application has recovered.

---

## 15. Capstone Mini Project — Linux Administration Toolkit

### Difficulty: Intermediate to Challenge

### Project Objective

Build a small collection of Bash scripts that assist
with fundamental Linux administration tasks.

### Required Directory Structure

```text
linux-admin-toolkit/
├── README.md
├── scripts/
│   ├── system-info.sh
│   ├── disk-report.sh
│   ├── memory-report.sh
│   ├── process-report.sh
│   ├── log-analyzer.sh
│   └── backup-config.sh
├── config/
│   └── app.conf
├── logs/
│   └── application.log
├── reports/
├── backups/
└── screenshots/
```

### Module 01 — System Information

Develop a script that collects hostname, username,
operating system, kernel and uptime.

### Module 02 — Disk Report

Develop a script that displays filesystem utilization
and the size of the project directories.

### Module 03 — Memory Report

Develop a script that collects total, available
and used memory information.

### Module 04 — Process Report

Develop a script that lists the leading CPU-intensive
and memory-intensive processes.

### Module 05 — Log Analyzer

Develop a script that:

- Reads the sample application log.
- Counts ERROR messages.
- Counts WARNING messages.
- Extracts error details.
- Saves an analysis report.

### Module 06 — Configuration Backup

Develop a script that:

- Checks whether the sample configuration exists.
- Creates the backup directory if required.
- Generates a timestamped backup.
- Reports whether the backup was successful.

### Project Requirements

- Scripts must execute correctly on your Linux environment.
- Use meaningful filenames.
- Include useful comments.
- Avoid unnecessary root privileges.
- Do not modify unrelated system files.
- Generate readable reports.
- Handle missing input files appropriately.
- Document the complete execution process.

### Optional Advanced Challenges

After completing the basic project, try to:

1. Create a menu-driven administration script.
2. Combine individual reports into a single report.
3. Accept a log filename as a command-line argument.
4. Add basic error handling.
5. Add configurable resource warning thresholds.
6. Store reports with timestamps.
7. Create a Git repository for the project.
8. Add installation and usage instructions.

These challenges are optional and may require concepts
from the upcoming Bash scripting chapters.

---

## 16. Practice Documentation

Maintain your own learning records while completing
the exercises.

Recommended learning repository structure:

```text
my-devops-journey/
└── linux/
    └── chapter-01/
        ├── README.md
        ├── conceptual-answers.md
        ├── commands.md
        ├── troubleshooting.md
        ├── scripts/
        ├── reports/
        ├── screenshots/
        └── projects/
            └── linux-admin-toolkit/
```

### What to Document

- Commands executed.
- Actual command output.
- Errors encountered.
- How the errors were resolved.
- Concepts understood.
- Questions that require further investigation.

Do not include passwords, API keys or confidential
system information in a public GitHub repository.

---

## 17. Self-Assessment Checklist

### Linux Fundamentals

- [ ] I understand the role of the Linux kernel.
- [ ] I understand the difference between a terminal and shell.
- [ ] I can identify my Linux distribution.
- [ ] I understand absolute and relative paths.

### Command-Line Skills

- [ ] I can navigate directories independently.
- [ ] I can create and manage files.
- [ ] I can copy and rename files.
- [ ] I can search and filter text.
- [ ] I can use output redirection.
- [ ] I can configure basic file permissions.

### System Administration

- [ ] I can examine memory utilization.
- [ ] I can examine disk utilization.
- [ ] I can inspect running processes.
- [ ] I can create configuration backups.
- [ ] I can analyse sample application logs.

### Troubleshooting

- [ ] I can investigate missing commands.
- [ ] I can diagnose permission errors.
- [ ] I can investigate missing files.
- [ ] I can resolve a practice port conflict.
- [ ] I can document an error and its solution.

### Automation

- [ ] I can create a basic Bash script.
- [ ] I can make a script executable.
- [ ] I can generate automated reports.
- [ ] I can develop the Linux administration toolkit.

---

## 18. Learning Guidelines

- Understand every command before executing it.
- Attempt the exercises independently.
- Experiment inside a safe practice environment.
- Learn from errors instead of avoiding them.
- Maintain a record of your progress.
- Repeat difficult exercises until you understand them.
- Explore alternative commands and implementations.
- Review solutions only after attempting the exercises.

!!! success "Completion Criteria"
    You have completed this chapter's practice when
    you can explain and perform the fundamental Linux
    tasks independently.

    There are no marks or grades. Focus on understanding,
    confidence and practical engineering skills.

---

## 19. Solutions

After attempting the assignments, compare your
implementation with the reference solutions.

Continue to [Assignment Solutions](solutions.md).
