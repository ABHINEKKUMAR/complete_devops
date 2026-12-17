
# Assignment Solutions — Introduction to Linux

## 1. Introduction

This section contains reference solutions for the
Linux Introduction practice assignments.

!!! tip "Learn Independently"
    Attempt every exercise before reviewing its solution.
    There may be multiple correct ways to solve a problem.
    Understand the approach instead of memorizing commands.

!!! note
    The following solutions are intended for Ubuntu or
    similar Linux environments using Bash. Actual command
    outputs depend on your operating system and hardware.

## 2. Prepare the Practice Environment

```bash
mkdir -p ~/devops-assignments/chapter-01

cd ~/devops-assignments/chapter-01
```

---

## 3. Solution 01 — Conceptual Understanding

### 1. What is an operating system?

An operating system manages computer hardware,
software resources, applications and user interaction.

Examples include Linux, Windows and macOS.

### 2. What is Linux?

Linux is an open-source operating system kernel.
Complete Linux distributions combine the kernel with
utilities, libraries and other software.

### 3. Linux versus Unix

| Linux | Unix |
| --- | --- |
| Unix-like operating system kernel | Family of operating systems |
| Open-source kernel | Licensing varies by implementation |
| Used in servers, desktops and cloud systems | Common in enterprise and specialized environments |

### 4. What is the Linux kernel?

The kernel manages:

- CPU scheduling.
- Memory.
- Hardware devices.
- Processes.
- Filesystem access.
- Network communication.

### 5. What is a shell?

A shell is a command interpreter that accepts commands
and executes them.

Examples:

- Bash
- Zsh
- Fish
- Dash

### 6. Terminal versus Shell

The terminal provides an interface for interacting
with command-line applications.

The shell interprets commands entered by the user.

```mermaid
flowchart LR
    A[User] --> B[Terminal]
    B --> C[Shell]
    C --> D[Application or Command]
    D --> E[Linux Kernel]
    E --> F[Hardware]
```

### 7. What is a Linux distribution?

A Linux distribution combines the Linux kernel
with system utilities, libraries, package management
and application software.

### 8. Examples of Linux distributions

- Ubuntu
- Debian
- Fedora
- Rocky Linux
- Arch Linux

### 9. Why is Linux popular for servers?

- Stability.
- Automation capabilities.
- Flexible configuration.
- Large software ecosystem.
- Remote administration.
- Open-source development.

### 10. Why do DevOps engineers use Linux?

Linux is commonly used for:

- Cloud infrastructure.
- Application deployment.
- Containers.
- Automation.
- CI/CD pipelines.
- Server monitoring.

### 11. GUI versus CLI

| GUI | CLI |
| --- | --- |
| Graphical User Interface | Command Line Interface |
| Uses graphical elements | Uses text commands |
| Suitable for visual interaction | Suitable for scripting and automation |

### 12. What is open-source software?

Software whose source code is available under a
license that permits activities such as inspection,
modification and redistribution, subject to its terms.

### 13. What is the root user?

Root is the traditional privileged Linux account
with user ID 0 and extensive administrative authority.

Regular users should use elevated privileges
only when required and authorized.

### 14. Absolute versus Relative Path

Absolute path starts at the filesystem root:

```text
/home/student/documents/report.txt
```

Relative path is interpreted from the current location:

```text
documents/report.txt
```

### 15. What is PATH?

PATH is an environment variable containing directories
that the shell searches for executable commands.

View it using:

```bash
echo "$PATH"
```

---

## 4. Solution 02 — Exploring the Linux Environment

### Commands

| Requirement | Command |
| --- | --- |
| Current username | `whoami` |
| Working directory | `pwd` |
| Hostname | `hostname` |
| Date and time | `date` |
| Linux distribution | `cat /etc/os-release` |
| Kernel version | `uname -r` |
| Architecture | `uname -m` |
| Configured login shell | `echo "$SHELL"` |
| Current Bash process | `ps -p $$ -o comm=` |
| Home directory | `echo "$HOME"` |
| Uptime | `uptime` |

### Generate the Environment Report

```bash
{
    echo "===== ENVIRONMENT REPORT ====="

    echo "Username: $(whoami)"
    echo "Working Directory: $(pwd)"
    echo "Hostname: $(hostname)"
    echo "Date: $(date)"
    echo "Kernel: $(uname -r)"
    echo "Architecture: $(uname -m)"
    echo "Login Shell: $SHELL"
    echo "Home Directory: $HOME"

    echo
    echo "Operating System:"
    cat /etc/os-release

    echo
    echo "System Uptime:"
    uptime

} > environment-report.txt
```

### Verification

```bash
cat environment-report.txt
```

### Explanation

The braces group multiple commands together.

The `>` operator redirects their combined standard
output into the report file.

---

## 5. Solution 03 — File and Directory Management

### Create the Required Directories

```bash
cd ~/devops-assignments/chapter-01

mkdir -p company/development/{frontend,backend}

mkdir -p company/operations/{scripts,logs}

mkdir -p company/backup
```

### Create the Application Files

```bash
touch company/development/frontend/app.txt

touch company/development/backend/server.txt
```

### Write Content

```bash
echo "Frontend Application" \
> company/development/frontend/app.txt

echo "Backend Server" \
> company/development/backend/server.txt
```

### Display Content

```bash
cat company/development/frontend/app.txt

cat company/development/backend/server.txt
```

### Copy Files into the Backup Directory

```bash
cp company/development/frontend/app.txt company/backup/

cp company/development/backend/server.txt company/backup/
```

### Rename the Backup File

```bash
mv company/backup/app.txt company/backup/app-v1.txt
```

### Create a Hidden File

```bash
touch company/.environment
```

### Verify the Result

```bash
find company -type f

ls -la company
```

### Expected Directory Structure

```text
company/
├── .environment
├── development/
│   ├── frontend/
│   │   └── app.txt
│   └── backend/
│       └── server.txt
├── operations/
│   ├── scripts/
│   └── logs/
└── backup/
    ├── app-v1.txt
    └── server.txt
```

---

## 6. Solution 04 — Understanding File Paths

Navigate to the frontend directory:

```bash
cd ~/devops-assignments/chapter-01/company/development/frontend
```

Check the current location:

```bash
pwd
```

Navigate to the backend using a relative path:

```bash
cd ../backend
```

Navigate to the backup using an absolute path:

```bash
cd "$HOME/devops-assignments/chapter-01/company/backup"
```

Return to the previous directory:

```bash
cd -
```

Return to the home directory:

```bash
cd ~
```

Return to the assignment workspace:

```bash
cd ~/devops-assignments/chapter-01
```

### Path Symbols

| Symbol | Meaning |
| --- | --- |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Home directory |
| `/` | Filesystem root |
| `cd -` | Previous working directory |

---

## 7. Solution 05 — Text Processing and Searching

### Create the Sample Log File

```bash
cd ~/devops-assignments/chapter-01

cat > application.log <<'EOF'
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
EOF
```

### Read the Complete File

```bash
cat application.log
```

### Display the First Three Lines

```bash
head -n 3 application.log
```

### Display the Last Three Lines

```bash
tail -n 3 application.log
```

### Extract ERROR Messages

```bash
grep "^ERROR" application.log
```

Expected output:

```text
ERROR Database connection failed
ERROR Request timed out
ERROR Invalid request received
```

### Extract WARNING Messages

```bash
grep "^WARNING" application.log
```

Expected output:

```text
WARNING High memory usage
WARNING Disk utilization increased
```

### Count Total Lines

```bash
wc -l application.log
```

Expected count:

```text
10
```

### Count Errors, Warnings and Information Messages

```bash
grep -c "^ERROR" application.log

grep -c "^WARNING" application.log

grep -c "^INFO" application.log
```

Expected counts:

```text
3
2
5
```

### Display Errors with Line Numbers

```bash
grep -n "^ERROR" application.log
```

Expected output:

```text
4:ERROR Database connection failed
6:ERROR Request timed out
9:ERROR Invalid request received
```

### Save Errors and Warnings Separately

```bash
grep "^ERROR" application.log > errors.log

grep "^WARNING" application.log > warnings.log
```

### Perform Case-Insensitive Search

```bash
grep -i "database" application.log
```

### Combine the Files

```bash
cat errors.log warnings.log > incident-summary.log
```

### Verify the Summary

```bash
cat incident-summary.log

wc -l incident-summary.log
```

Expected total: five lines.

### Alternative Approach

To preserve the original event order:

```bash
grep -E "^(ERROR|WARNING)" application.log
```

---

## 8. Solution 06 — File Permissions

### Create the Files

```bash
cd ~/devops-assignments/chapter-01

touch public.txt private.txt deploy.sh
```

### Check Existing Permissions

```bash
ls -l public.txt private.txt deploy.sh
```

### Apply Required Permissions

```bash
chmod 644 public.txt

chmod 600 private.txt

chmod 700 deploy.sh
```

### Verify

```bash
ls -l public.txt private.txt deploy.sh
```

Expected permission patterns:

```text
-rw-r--r-- public.txt
-rw------- private.txt
-rwx------ deploy.sh
```

### Numeric Permission Values

| Permission | Value |
| --- | --- |
| Read | 4 |
| Write | 2 |
| Execute | 1 |
| No access | 0 |

### Understanding the Values

| File | Owner | Group | Others | Numeric |
| --- | --- | --- | --- | --- |
| public.txt | rw- | r-- | r-- | 644 |
| private.txt | rw- | --- | --- | 600 |
| deploy.sh | rwx | --- | --- | 700 |

Permissions should follow the principle of least
privilege.

An executable script also needs valid contents and
an appropriate interpreter.

---

## 9. Solution 07 — System Resource Monitoring

### Check Memory

```bash
free -h
```

Examine the total, used, available and swap values.

### Check Disk Utilization

```bash
df -h
```

### Check Inodes

```bash
df -i
```

### Check System Uptime and Load

```bash
uptime
```

### Check Available Processing Units

```bash
nproc
```

### Inspect Processes

```bash
ps aux
```

### Identify CPU-Intensive Processes

```bash
ps aux --sort=-%cpu | head -n 11
```

### Identify Memory-Intensive Processes

```bash
ps aux --sort=-%mem | head -n 11
```

Each command displays the header and up to ten
process entries.

### Generate the System Analysis Report

```bash
{
    echo "# System Analysis"

    echo
    echo "## Memory Information"
    echo '```'
    free -h
    echo '```'

    echo
    echo "## Disk Information"
    echo '```'
    df -h
    echo '```'

    echo
    echo "## System Uptime"
    echo '```'
    uptime
    echo '```'

    echo
    echo "## Available Processing Units"
    nproc

    echo
    echo "## CPU-Intensive Processes"
    echo '```'
    ps aux --sort=-%cpu | head -n 11
    echo '```'

    echo
    echo "## Memory-Intensive Processes"
    echo '```'
    ps aux --sort=-%mem | head -n 11
    echo '```'

} > system-analysis.md
```

### Conceptual Answers

Low free memory does not always mean a problem,
because Linux uses RAM for caches.

A full filesystem can prevent applications from
writing files or storing logs.

CPU utilization measures processor activity.
Load average describes system demand over time,
including certain tasks waiting on I/O.

---

## 10. Solution 08 — Process Management

Perform this exercise in an interactive Bash terminal.

### Start a Background Process

```bash
sleep 300 &
```

Store its process ID:

```bash
demo_pid=$!
```

### Display the PID

```bash
echo "$demo_pid"
```

### Inspect Process Information

```bash
ps -p "$demo_pid" -o pid,ppid,user,stat,comm
```

### Display Background Jobs

```bash
jobs -l
```

### Bring the Job into the Foreground

Identify the job number from `jobs -l`.

If the practice process is job 1:

```bash
fg %1
```

### Suspend the Process

Press:

```text
Ctrl + Z
```

### Resume in the Background

```bash
bg %1
```

Replace `%1` with the actual job number if different.

### Verify the Process

```bash
ps -p "$demo_pid"
```

### Terminate the Practice Process

```bash
kill "$demo_pid"
```

### Verify Termination

```bash
ps -p "$demo_pid"
```

The process entry should disappear after termination.

### Conceptual Answers

| Term | Explanation |
| --- | --- |
| Process | Running instance of a program |
| PID | Process identifier |
| PPID | Parent process identifier |
| Foreground | Job occupying terminal interaction |
| Background | Job running without blocking the shell |
| Suspend | Temporarily stop execution |
| Terminate | End process execution |

---

## 11. Solution 09 — Backup and Recovery

### Create Configuration

```bash
cd ~/devops-assignments/chapter-01

cat > app.conf <<'EOF'
APP_NAME=DevOpsAcademy
PORT=8080
MODE=development
LOG_LEVEL=INFO
EOF
```

### Create Backup Directory

```bash
mkdir -p backups
```

### Generate a Timestamped Backup

```bash
backup_file="backups/app.conf.$(date +%Y%m%d-%H%M%S).bak"

cp app.conf "$backup_file"
```

### Modify the Configuration

```bash
cat > app.conf <<'EOF'
APP_NAME=DevOpsAcademy
PORT=9090
MODE=production
LOG_LEVEL=INFO
EOF
```

### Compare the Files

```bash
diff -u "$backup_file" app.conf
```

The relevant differences should be:

```diff
-PORT=8080
-MODE=development
+PORT=9090
+MODE=production
```

### Restore the Original Configuration

```bash
cp "$backup_file" app.conf
```

### Verify Restoration

```bash
diff "$backup_file" app.conf
```

No output indicates that the file contents match.

### Optional Integrity Verification

```bash
sha256sum "$backup_file" app.conf
```

Both files should have the same checksum.

---

## 12. Solution 10 — Shell Script Development

### Create the Script

```bash
nano system-info.sh
```

Add the following:

```bash
#!/bin/bash

# Display basic Linux system information.

echo "===================================="
echo "       SYSTEM INFORMATION REPORT"
echo "===================================="

echo "Date: $(date)"
echo "Hostname: $(hostname)"
echo "Username: $(whoami)"
echo "Kernel Version: $(uname -r)"
echo "Architecture: $(uname -m)"
echo "Current Directory: $(pwd)"

echo
echo "---------- OPERATING SYSTEM ----------"
cat /etc/os-release

echo
echo "---------- MEMORY USAGE --------------"
free -h

echo
echo "---------- DISK USAGE ----------------"
df -h

echo
echo "---------- SYSTEM UPTIME -------------"
uptime

echo
echo "===================================="
echo "         REPORT COMPLETED"
echo "===================================="
```

### Validate Script Syntax

```bash
bash -n system-info.sh
```

### Make the Script Executable

```bash
chmod u+x system-info.sh
```

### Execute the Script

```bash
./system-info.sh
```

### Generate a Timestamped Report

```bash
mkdir -p reports

./system-info.sh > "reports/system-$(date +%Y%m%d-%H%M%S).txt"
```

### Verify the Reports

```bash
ls -lh reports
```

---

## 13. Solution 11 — Troubleshooting Challenges

### Challenge A — Command Not Found

Execute:

```bash
nonexistentcommand123
```

Possible output:

```text
command not found
```

Diagnosis:

```bash
command -v nonexistentcommand123

echo "$PATH"
```

Explanation:

The shell cannot locate the requested executable
or command.

Verify spelling and installation before attempting
to install additional software.

### Challenge B — Permission Denied

```bash
printf '#!/bin/bash\necho "Success"\n' > test.sh

chmod 600 test.sh

./test.sh
```

Diagnosis:

```bash
ls -l test.sh
```

Solution:

```bash
chmod u+x test.sh

./test.sh
```

Expected output:

```text
Success
```

### Challenge C — Missing File

```bash
cat practice-missing-file.txt
```

Diagnosis:

```bash
pwd

ls -la
```

Create the expected sample file:

```bash
echo "Practice Report" > practice-missing-file.txt

cat practice-missing-file.txt
```

### Challenge D — Directory Already Exists

```bash
mkdir -p demo-directory

mkdir demo-directory
```

Solution:

```bash
mkdir -p demo-directory
```

The `-p` option permits a directory that already exists.

### Challenge E — Directory Not Empty

```bash
mkdir -p removal-practice

touch removal-practice/temp.txt

rmdir removal-practice
```

Diagnosis:

```bash
ls -la removal-practice
```

Solution:

```bash
rm -i removal-practice/temp.txt

rmdir removal-practice
```

Confirm removal of the known practice file.

### Challenge F — Port Already in Use

In Terminal 1:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

In Terminal 2:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

The second server cannot bind to the occupied port.

Diagnosis:

```bash
ss -ltnp
```

If lsof is installed:

```bash
lsof -nP -iTCP:8080 -sTCP:LISTEN
```

Solution:

```bash
python3 -m http.server 8081 --bind 127.0.0.1
```

Alternatively, stop the first practice server using
Ctrl+C and reuse port 8080.

Stop both practice servers when finished.

### Challenge G — Configuration Difference

```bash
echo "PORT=8080" > old.conf

echo "PORT=9090" > new.conf

diff -u old.conf new.conf
```

Expected difference:

```diff
-PORT=8080
+PORT=9090
```

---

## 14. Solution 12 — Real-World DevOps Scenarios

### Scenario 1 — Application Not Responding

Recommended investigation:

```bash
uptime

free -h

df -h

ps aux

ss -ltnp
```

Inspect relevant application logs.

If the application is managed by systemd, inspect
the service status and its journal.

Compare the evidence with expected application
behaviour before applying a solution.

### Scenario 2 — Application Deployment

```bash
mkdir -p deployment/{code,config,logs,scripts,backup,reports}
```

Each directory separates a specific responsibility.

```text
deployment/
├── code/
├── config/
├── logs/
├── scripts/
├── backup/
└── reports/
```

### Scenario 3 — Disk Utilization Alert

```bash
df -h

df -i

du -sh ~/devops-assignments/chapter-01

du -ah ~/devops-assignments/chapter-01 | sort -rh | head -n 10
```

Determine whether the problem is capacity,
inode exhaustion or another storage limitation.

Follow approved retention and cleanup procedures.

### Scenario 4 — Application Errors

```bash
grep "^ERROR" application.log

grep -c "^ERROR" application.log

grep "^ERROR" application.log | tail -n 5

grep -i "database connection failed" application.log

grep -E "^(ERROR|WARNING)" application.log \
> incident-summary.log
```

### Scenario 5 — Configuration Change Failure

Compare the known-good and modified configurations:

```bash
diff -u "$backup_file" app.conf
```

Recommended procedure:

1. Collect error messages and recent change records.
2. Identify configuration differences.
3. Validate syntax using application-specific tools.
4. Restore the approved backup if required.
5. Restart or reload the application if necessary.
6. Verify application functionality.
7. Document the incident.

---

## 15. Capstone Project — Linux Administration Toolkit

### Project Objective

Develop reusable Bash scripts for basic system
administration, monitoring, log analysis and backups.

### Project Architecture

```mermaid
flowchart TD
    A[Linux Admin Toolkit] --> B[System Information]
    A --> C[Disk Monitoring]
    A --> D[Memory Monitoring]
    A --> E[Process Monitoring]
    A --> F[Log Analysis]
    A --> G[Configuration Backup]
    B --> H[Reports]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> I[Backups]
```

### Step 1 — Create Project Structure

```bash
cd ~/devops-assignments/chapter-01

mkdir -p linux-admin-toolkit/{scripts,config,logs,reports,backups,screenshots}

cd linux-admin-toolkit

touch README.md
```

### Step 2 — Create Sample Configuration

```bash
cat > config/app.conf <<'EOF'
APP_NAME=DevOpsAcademy
PORT=8080
MODE=development
LOG_LEVEL=INFO
EOF
```

### Step 3 — Create Sample Application Logs

```bash
cat > logs/application.log <<'EOF'
INFO Application started
WARNING High memory usage
ERROR Database connection failed
INFO Retrying connection
ERROR Request timed out
INFO Application recovered
EOF
```

---

## 16. Module 01 — System Information Script

File: `scripts/system-info.sh`

```bash
#!/bin/bash
set -eu

echo "===== SYSTEM INFORMATION ====="

echo "Date: $(date)"
echo "Hostname: $(hostname)"
echo "Username: $(whoami)"
echo "Kernel: $(uname -r)"
echo "Architecture: $(uname -m)"

echo
echo "Operating System:"
cat /etc/os-release

echo
echo "System Uptime:"
uptime
```

### Purpose

Collect basic operating system and machine information.

---

## 17. Module 02 — Disk Monitoring Script

File: `scripts/disk-report.sh`

```bash
#!/bin/bash
set -eu

PROJECT_DIR="$(cd "$(dirname "$0")/.." && pwd)"

echo "===== DISK REPORT ====="
echo "Generated: $(date)"

echo
echo "Filesystem Usage:"
df -h

echo
echo "Inode Usage:"
df -i

echo
echo "Project Directory Size:"
du -sh "$PROJECT_DIR"

echo
echo "Project Subdirectory Sizes:"
du -sh "$PROJECT_DIR"/*
```

### Purpose

Monitor storage capacity and project disk usage.

---

## 18. Module 03 — Memory Monitoring Script

File: `scripts/memory-report.sh`

```bash
#!/bin/bash
set -eu

echo "===== MEMORY REPORT ====="
echo "Generated: $(date)"

echo
free -h
```

### Purpose

Display physical memory and swap utilization.

---

## 19. Module 04 — Process Monitoring Script

File: `scripts/process-report.sh`

```bash
#!/bin/bash
set -eu

echo "===== PROCESS REPORT ====="
echo "Generated: $(date)"

echo
echo "Top CPU-Intensive Processes:"
ps aux --sort=-%cpu | head -n 11

echo
echo "Top Memory-Intensive Processes:"
ps aux --sort=-%mem | head -n 11
```

### Purpose

Identify processes with higher resource consumption.

---

## 20. Module 05 — Log Analyzer

File: `scripts/log-analyzer.sh`

```bash
#!/bin/bash
set -eu

PROJECT_DIR="$(cd "$(dirname "$0")/.." && pwd)"

LOG_FILE="${1:-$PROJECT_DIR/logs/application.log}"

if [ ! -f "$LOG_FILE" ] || [ ! -r "$LOG_FILE" ]; then
    echo "Error: Log file is missing or unreadable." >&2
    echo "$LOG_FILE" >&2
    exit 1
fi

ERROR_COUNT=$(awk '/^ERROR/ {n++} END {print n+0}' "$LOG_FILE")

WARNING_COUNT=$(awk '/^WARNING/ {n++} END {print n+0}' "$LOG_FILE")

INFO_COUNT=$(awk '/^INFO/ {n++} END {print n+0}' "$LOG_FILE")

echo "===== LOG ANALYSIS REPORT ====="
echo "Generated: $(date)"
echo "Log File: $LOG_FILE"

echo
echo "Errors: $ERROR_COUNT"
echo "Warnings: $WARNING_COUNT"
echo "Information: $INFO_COUNT"

echo
echo "Error Details:"
awk '/^ERROR/' "$LOG_FILE"

echo
echo "Warning Details:"
awk '/^WARNING/' "$LOG_FILE"
```

### Expected Counts

```text
Errors: 2
Warnings: 1
Information: 3
```

### Additional Feature

The script accepts an optional log filename:

```bash
./scripts/log-analyzer.sh logs/application.log
```

---

## 21. Module 06 — Configuration Backup

File: `scripts/backup-config.sh`

```bash
#!/bin/bash
set -eu

PROJECT_DIR="$(cd "$(dirname "$0")/.." && pwd)"

CONFIG_FILE="$PROJECT_DIR/config/app.conf"
BACKUP_DIR="$PROJECT_DIR/backups"

if [ ! -f "$CONFIG_FILE" ] || [ ! -r "$CONFIG_FILE" ]; then
    echo "Error: Configuration file is missing or unreadable." >&2
    exit 1
fi

# Restrict permissions on newly created backup files.
umask 077

mkdir -p "$BACKUP_DIR"

TIMESTAMP=$(date +%Y%m%d-%H%M%S-%N)

BACKUP_FILE="$BACKUP_DIR/app.conf.$TIMESTAMP.bak"

cp -- "$CONFIG_FILE" "$BACKUP_FILE"

echo "Configuration backup completed."
echo "Backup location: $BACKUP_FILE"

echo
echo "Backup checksum:"
sha256sum "$BACKUP_FILE"
```

### Purpose

Create uniquely named configuration backups without
modifying the original configuration.

This script uses GNU/Linux date syntax.

---

## 22. Optional Module — Administration Menu

File: `scripts/admin-toolkit.sh`

```bash
#!/bin/bash

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"

while true
do
    echo
    echo "================================"
    echo "    LINUX ADMIN TOOLKIT"
    echo "================================"
    echo "1. System Information"
    echo "2. Disk Report"
    echo "3. Memory Report"
    echo "4. Process Report"
    echo "5. Log Analysis"
    echo "6. Configuration Backup"
    echo "7. Exit"

    if ! read -r -p "Select an option: " choice; then
        break
    fi

    case "$choice" in

        1)
            bash "$SCRIPT_DIR/system-info.sh"
            ;;

        2)
            bash "$SCRIPT_DIR/disk-report.sh"
            ;;

        3)
            bash "$SCRIPT_DIR/memory-report.sh"
            ;;

        4)
            bash "$SCRIPT_DIR/process-report.sh"
            ;;

        5)
            bash "$SCRIPT_DIR/log-analyzer.sh"
            ;;

        6)
            bash "$SCRIPT_DIR/backup-config.sh"
            ;;

        7)
            echo "Exiting Linux Admin Toolkit."
            break
            ;;

        *)
            echo "Invalid selection. Please try again."
            ;;

    esac

done
```

### Explanation

- `while` repeats the menu.
- `read` collects user input.
- `case` selects the required operation.
- `break` exits the loop.
- `SCRIPT_DIR` allows scripts to be located reliably.

---

## 23. Execute the Complete Toolkit

From the project root:

```bash
chmod u+x scripts/*.sh
```

Validate script syntax:

```bash
for script in scripts/*.sh
do
    bash -n "$script" || break
done
```

Execute individual modules:

```bash
./scripts/system-info.sh

./scripts/disk-report.sh

./scripts/memory-report.sh

./scripts/process-report.sh

./scripts/log-analyzer.sh

./scripts/backup-config.sh
```

Execute the menu:

```bash
./scripts/admin-toolkit.sh
```

---

## 24. Generate Automated Reports

Create a combined system report:

```bash
mkdir -p reports

{
    ./scripts/system-info.sh &&
    ./scripts/disk-report.sh &&
    ./scripts/memory-report.sh &&
    ./scripts/process-report.sh &&
    ./scripts/log-analyzer.sh

} > "reports/complete-report-$(date +%Y%m%d-%H%M%S).txt"
```

Verify:

```bash
ls -lh reports

ls -lh backups
```

A failed script may leave an incomplete report.
Review the command exit status and report contents.

---

## 25. Project Testing

### Test 1 — System Information

```bash
./scripts/system-info.sh
```

Verify that the system information is displayed.

### Test 2 — Disk and Memory Reports

```bash
./scripts/disk-report.sh

./scripts/memory-report.sh
```

Verify that resource information is returned.

### Test 3 — Valid Log Input

```bash
./scripts/log-analyzer.sh
```

Expected error count: 2.

Expected warning count: 1.

### Test 4 — Missing Log Input

```bash
./scripts/log-analyzer.sh logs/missing.log
```

Expected result:

```text
Error: Log file is missing or unreadable.
```

Verify the exit status immediately afterward:

```bash
echo $?
```

Expected exit status:

```text
1
```

### Test 5 — Empty Log File

```bash
touch logs/empty.log

./scripts/log-analyzer.sh logs/empty.log
```

Expected result:

```text
Errors: 0
Warnings: 0
Information: 0
```

### Test 6 — Configuration Backup

```bash
./scripts/backup-config.sh

ls -lh backups
```

Verify that the backup exists.

Compare the original with one of the generated
backup files using `diff` or `sha256sum`.

### Test 7 — Invalid Menu Input

```bash
./scripts/admin-toolkit.sh
```

Enter an invalid option such as 9.

The script should report an invalid selection
and display the menu again.

Choose 7 to exit.

---

## 26. Final Project Structure

```text
linux-admin-toolkit/
├── README.md
├── scripts/
│   ├── system-info.sh
│   ├── disk-report.sh
│   ├── memory-report.sh
│   ├── process-report.sh
│   ├── log-analyzer.sh
│   ├── backup-config.sh
│   └── admin-toolkit.sh
├── config/
│   └── app.conf
├── logs/
│   ├── application.log
│   └── empty.log
├── reports/
│   └── complete-report-TIMESTAMP.txt
├── backups/
│   └── app.conf.TIMESTAMP.bak
└── screenshots/
```

---

## 27. Project README Guidelines

The README should contain:

1. Project name.
2. Project objective.
3. Prerequisites.
4. Directory structure.
5. Description of each script.
6. Execution instructions.
7. Sample outputs.
8. Verification procedures.
9. Known limitations.
10. Possible future improvements.

Never publish confidential logs, credentials or
sensitive system reports in a public repository.

---

## 28. Future Project Improvements

After learning advanced Linux and Bash concepts,
extend the project with:

- Automated scheduling using Cron.
- Configurable resource thresholds.
- Disk usage alerts.
- Memory usage alerts.
- Report retention.
- Centralized logging.
- Automated tests.
- Container-based environments.
- CI/CD validation.
- Monitoring integrations.

The current toolkit is a learning implementation,
not a complete production monitoring system.

---

## 29. Final Self-Assessment

- [ ] I can solve basic Linux command exercises.
- [ ] I can manage files and directories.
- [ ] I can understand file permissions.
- [ ] I can inspect resource utilization.
- [ ] I can work with background processes.
- [ ] I can analyse application logs.
- [ ] I can create and restore backups.
- [ ] I can investigate common Linux errors.
- [ ] I can write basic Bash scripts.
- [ ] I can execute and explain the administration toolkit.
- [ ] I can document my practical work independently.

---

## 30. Conclusion

Completing these exercises provides a foundation
for Linux administration and DevOps engineering.

Continue practising until you can solve these problems
independently without referring to the solutions.

## Next Step

Continue with the [Knowledge Check and Quiz](quiz.md).
