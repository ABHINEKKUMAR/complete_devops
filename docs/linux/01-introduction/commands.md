# Essential Linux Commands

!!! abstract "Chapter Information"
    - **Module:** Linux Fundamentals
    - **Chapter:** 01
    - **Difficulty:** Beginner
    - **Estimated Practice Time:** 60–90 Minutes
    - **Environment:** Ubuntu or RHEL

## 1. Introduction

Linux commands allow users and administrators to interact
with the operating system through a command-line interface.

DevOps engineers use commands to manage servers, deploy
applications, monitor resources and troubleshoot problems.

## 2. General Command Syntax

```bash
command [options] [arguments]
```

| Component | Meaning |
|---|---|
| Command | Operation to perform |
| Options | Modify command behaviour |
| Arguments | Specify the target or input |

Example:

```bash
ls -l /home
```

- `ls` is the command.
- `-l` is the option.
- `/home` is the argument.

!!! note
    Linux commands and file names are case-sensitive.

---

## 3. whoami — Identify Current User

### Purpose

Displays the effective username of the current user.

### Syntax

```bash
whoami
```

### Example Output

```text
devstudent
```

### Real-World Usage

Before performing administrative operations, a DevOps
engineer checks which user account is currently active.

---

## 4. hostname — Identify the Machine

### Purpose

Displays the hostname of the computer or server.

### Syntax

```bash
hostname
```

### Example Output

```text
devops-server01
```

### Real-World Usage

Engineers managing multiple servers use this command
to confirm that they are working on the correct machine.

!!! warning
    Always verify the hostname before performing
    changes on production servers.

---

## 5. uname — System Information

### Purpose

Displays operating system kernel information.

### Syntax

```bash
uname [options]
```

### Common Options

| Command | Description |
|---|---|
| `uname` | Kernel name |
| `uname -a` | All available system information |
| `uname -r` | Kernel release |
| `uname -m` | Machine architecture |
| `uname -s` | Kernel name |
| `uname -n` | Network node hostname |

### Examples

```bash
uname
uname -r
uname -m
uname -a
```

### Example Output

```text
Linux
```

Architecture output may be:

```text
x86_64
```

Or:

```text
aarch64
```

### Real-World Usage

Before installing software, engineers check the kernel
version and processor architecture for compatibility.

---

## 6. Identify the Linux Distribution

### Purpose

Identifies the installed Linux distribution and version.

### Command

```bash
cat /etc/os-release
```

### Example Output

```text
NAME="Ubuntu"
VERSION="24.04 LTS (Noble Numbat)"
ID=ubuntu
VERSION_ID="24.04"
```

### RHEL Alternative

```bash
cat /etc/redhat-release
```

### macOS Alternative

```bash
sw_vers
```

!!! note
    The /etc/os-release file is available on most modern
    Linux distributions. It is not a standard macOS file.

### Real-World Usage

Identifying the operating system helps engineers select
the correct package manager, installation instructions
and security patches.

---

## 7. uptime — System Running Time

### Purpose

Displays how long the system has been running,
the number of logged-in users and load averages.

### Syntax

```bash
uptime
```

### Example Output

```text
10:30:25 up 5 days, 2 users, load average: 0.20, 0.35, 0.40
```

### Understanding the Output

| Field | Meaning |
|---|---|
| 10:30:25 | Current time |
| up 5 days | System running duration |
| 2 users | Logged-in user sessions |
| 0.20 | One-minute load average |
| 0.35 | Five-minute load average |
| 0.40 | Fifteen-minute load average |

### Linux Options

```bash
uptime -p
uptime -s
```

- `-p`: Displays uptime in a readable format.
- `-s`: Displays system startup time.

### Real-World Usage

Engineers use uptime to check whether a server has
recently restarted and to investigate system load.

!!! note
    Load average is not CPU utilization percentage.

---

## 8. pwd — Print Working Directory

### Purpose

Displays the current working directory.

### Syntax

```bash
pwd
```

### Example Output

```text
/home/devstudent
```

### Real-World Usage

Before creating, moving or deleting files, engineers
verify their current directory.

---

## 9. ls — List Files and Directories

### Purpose

Displays the contents of a directory.

### Syntax

```bash
ls [options] [path]
```

### Common Options

| Command | Description |
|---|---|
| `ls` | List visible files |
| `ls -l` | Detailed listing |
| `ls -a` | Include hidden files |
| `ls -h` | Human-readable file sizes with long listing |
| `ls -lh` | Detailed listing with readable sizes |
| `ls -la` | Detailed listing including hidden files |
| `ls -lt` | Sort by modification time |
| `ls -ltr` | Oldest modified files first |
| `ls -R` | Recursive directory listing |

### Examples

```bash
ls
ls -l
ls -la
ls -lh
ls /etc
ls /var/log
```

### Example Output

```text
drwxr-xr-x 2 devstudent devstudent 4096 Dec 16 10:00 documents
-rw-r--r-- 1 devstudent devstudent  120 Dec 16 10:05 notes.txt
```

### Understanding Long Listing

| Field | Meaning |
|---|---|
| `d` | Directory |
| `-` | Regular file |
| `rwx` | Read, write and execute permissions |
| `devstudent` | Owner |
| `devstudent` | Group |
| `4096` | Size in bytes |
| `Dec 16 10:00` | Modification date and time |
| `documents` | File or directory name |

File permissions will be covered in a dedicated chapter.

---

## 10. date — System Date and Time

### Purpose

Displays the current system date and time.

### Examples

```bash
date
date "+%Y-%m-%d"
date "+%H:%M:%S"
date "+%Y-%m-%d %H:%M:%S"
date -u
```

### Formatting Options

| Symbol | Meaning |
|---|---|
| `%Y` | Four-digit year |
| `%m` | Month |
| `%d` | Day |
| `%H` | Hour |
| `%M` | Minute |
| `%S` | Second |

### Real-World Usage

System timestamps are important for log analysis,
monitoring, backups and incident investigation.

---

## 11. arch — System Architecture

### Purpose

Displays the machine architecture.

### Syntax

```bash
arch
```

### Possible Outputs

```text
x86_64
```

```text
aarch64
```

### Alternative

```bash
uname -m
```

### Real-World Usage

Engineers must select software packages and container
images compatible with the target architecture.

---

## 12. id — User and Group Information

### Purpose

Displays user ID, group ID and group memberships.

### Syntax

```bash
id [username]
```

### Examples

```bash
id
id root
id -u
id -g
id -Gn
```

### Example Output

```text
uid=1000(devstudent) gid=1000(devstudent) groups=1000(devstudent),27(sudo)
```

### Understanding the Output

| Field | Meaning |
|---|---|
| UID | User identification number |
| GID | Primary group identification number |
| Groups | Group memberships |

### Real-World Usage

Used when investigating user access, permissions
and application service accounts.

---

## 13. clear — Clear Terminal Screen

### Purpose

Clears the visible terminal screen.

```bash
clear
```

### Keyboard Shortcut

```text
Ctrl + L
```

!!! note
    Clearing the terminal does not delete command history
    or remove files.

---

## 14. echo — Display Text

### Purpose

Displays text or variable values.

### Examples

```bash
echo "Welcome to Linux"
echo "Complete DevOps Academy"
echo "$USER"
echo "$HOME"
echo "$SHELL"
echo "$PATH"
```

### Real-World Usage

Used in shell scripts, debugging, environment
inspection and automation.

!!! warning
    Never display passwords, access tokens or other
    sensitive environment variables in shared logs.

---

## 15. history — Command History

### Purpose

Displays previously executed shell commands.

### Examples for Bash

```bash
history
history 10
history | grep uname
```

### Real-World Usage

Engineers use command history to recall previous
operations and investigate troubleshooting steps.

!!! warning
    Command history is not a complete security audit log.
    Avoid entering secrets directly into commands.

---

## 16. man — Manual Pages

### Purpose

Displays command documentation.

### Examples

```bash
man ls
man uname
man pwd
man date
```

### Navigation

| Key | Action |
|---|---|
| Space | Next page |
| b | Previous page |
| /word | Search for a word |
| n | Next search result |
| q | Exit manual |

### Real-World Usage

Professional engineers consult documentation
to understand unfamiliar command options.

---

## 17. help and --help

### External Command Help

Many GNU/Linux commands support:

```bash
ls --help
uname --help
date --help
```

### Bash Built-in Help

```bash
help cd
help echo
help history
```

!!! note
    The help command is a Bash built-in.
    GNU --help options may differ from macOS utilities.

---

## 18. type — Identify Command Type

### Purpose

Determines how a shell interprets a command.

### Examples

```bash
type ls
type cd
type echo
type pwd
```

### Example Output

```text
cd is a shell builtin
```

### Command Types

- Shell built-in
- External executable
- Alias
- Shell function
- Reserved word

---

## 19. which and command -v

### Purpose

Helps locate commands.

```bash
which python3
which git
command -v bash
command -v python3
```

### Example Output

```text
/usr/bin/git
```

### Real-World Usage

Used to verify installed tools and troubleshoot
PATH configuration problems.

The command -v method is generally preferred
in portable shell scripts.

---

## 20. Basic Command Reference

| Command | Purpose |
|---|---|
| `whoami` | Current effective user |
| `hostname` | Machine name |
| `uname -a` | Kernel and system information |
| `uname -r` | Kernel release |
| `uname -m` | Machine architecture |
| `cat /etc/os-release` | Linux distribution |
| `uptime` | System running time |
| `pwd` | Current directory |
| `ls -la` | Detailed directory listing |
| `date` | System date and time |
| `arch` | Machine architecture |
| `id` | User and group information |
| `clear` | Clear terminal |
| `echo` | Display text |
| `history` | Previous commands |
| `man` | Manual documentation |
| `help` | Bash built-in documentation |
| `type` | Command type |
| `command -v` | Command availability |

---

## 21. Linux and macOS Compatibility

| Command | Ubuntu | RHEL | macOS |
|---|---|---|---|
| whoami | Yes | Yes | Yes |
| hostname | Yes | Yes | Yes |
| uname | Yes | Yes | Yes |
| cat /etc/os-release | Yes | Yes | No |
| uptime | Yes | Yes | Yes |
| uptime -p | Yes | Yes | No |
| pwd | Yes | Yes | Yes |
| ls | Yes | Yes | Yes |
| date | Yes | Yes | Yes |
| id | Yes | Yes | Yes |
| arch | Yes | Yes | Yes |
| clear | Yes | Yes | Yes |
| echo | Yes | Yes | Yes |
| history | Shell dependent | Shell dependent | Shell dependent |
| man | If installed | If installed | Yes |
| help | Bash | Bash | Bash only |
| type | Yes | Yes | Yes |

!!! important
    macOS is not Linux. Students should use an Ubuntu
    or RHEL virtual machine for Linux-specific exercises.

---

## 22. Practical System Identification

Execute the following commands on a Linux machine.

```bash
echo "===== SYSTEM INFORMATION ====="

echo "Current User:"
whoami

echo "Hostname:"
hostname

echo "Operating System:"
cat /etc/os-release

echo "Kernel Version:"
uname -r

echo "Architecture:"
uname -m

echo "System Uptime:"
uptime

echo "Current Directory:"
pwd

echo "Current Date:"
date

echo "User Information:"
id

echo "===== CHECK COMPLETED ====="
```

### Expected Result

Students should be able to identify:

- Current user
- Server hostname
- Linux distribution
- Operating system version
- Kernel version
- CPU architecture
- System uptime
- Current directory
- User and group information

---

## 23. Common Errors and Solutions

| Error | Possible Reason | Solution |
|---|---|---|
| Command not found | Incorrect spelling or missing package | Verify command and installation |
| Permission denied | Insufficient access or incorrect execution | Check permissions and command usage |
| No such file or directory | Incorrect path | Verify using pwd and ls |
| Invalid option | Unsupported command option | Consult man or help |
| Unexpected output | Different OS or shell | Identify environment |

!!! warning "Production Safety"
    Do not use sudo simply because a command fails.
    Understand the error before changing permissions
    or escalating privileges.

---

## 24. Best Practices

- Verify the hostname before administrative work.
- Check the current user before privileged operations.
- Identify the operating system before installing software.
- Read command documentation before using unfamiliar options.
- Verify the working directory before modifying files.
- Practice on dedicated virtual machines.
- Never experiment directly on production servers.
- Never expose credentials in terminal output.

---

## 25. Further Reading

- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/)
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [Red Hat Documentation](https://docs.redhat.com/)

---

!!! success "Next Step"
    Continue to [Hands-on Practical](practical.md)
    to apply these commands in a real Linux environment.
