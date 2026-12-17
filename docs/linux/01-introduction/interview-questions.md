
# Interview Questions — Introduction to Linux

## 1. Introduction

This section helps students prepare for Linux,
DevOps, cloud engineering and system administration
interviews.

The objective is to develop conceptual understanding
and practical problem-solving abilities.

!!! tip "Interview Preparation"
    Answer each question in your own words before
    reviewing the reference answer. Wherever possible,
    demonstrate your answer using Linux commands.

---

## 2. Linux Fundamentals

### Q1. What is Linux?

Linux is an open-source operating system kernel.

Complete Linux distributions combine the kernel,
system utilities, libraries and application software.

Linux is widely used in servers, cloud infrastructure,
embedded systems and DevOps environments.

### Q2. Who created Linux?

Linus Torvalds started developing the Linux kernel
in 1991.

Today, it is maintained through contributions from
developers and organizations worldwide.

### Q3. What are the main features of Linux?

- Open-source kernel.
- Multitasking.
- Multi-user support.
- Security and permission management.
- Command-line automation.
- Networking capabilities.
- Hardware portability.
- Flexible configuration.

### Q4. What is the difference between Linux and Windows?

| Linux | Windows |
| --- | --- |
| Open-source kernel | Proprietary operating system |
| Multiple distributions | Microsoft-managed editions |
| Strong shell-based automation | PowerShell and other automation tools |
| Widely used in server infrastructure | Used in desktop and enterprise environments |
| Highly customizable | More centralized product experience |

Both operating systems support graphical interfaces,
networking and application development.

### Q5. What is the difference between Linux and Unix?

Linux is a Unix-like operating system kernel.

Unix refers to an operating system family with
historical origins and formal specifications.

Linux was developed independently and is not
simply a copy of the original Unix source code.

### Q6. What is a Linux distribution?

A Linux distribution combines:

- Linux kernel.
- System libraries.
- System utilities.
- Package manager.
- Application software.

Examples:

- Ubuntu.
- Debian.
- Fedora.
- Rocky Linux.
- Arch Linux.

### Q7. What is GNU/Linux?

GNU/Linux describes operating systems that combine
the Linux kernel with GNU utilities and other software.

Linux provides kernel functionality.

GNU tools provide many essential user-space programs
in common Linux distributions.

### Q8. Why is Linux popular in DevOps?

Linux provides:

- Powerful command-line tools.
- Automation capabilities.
- Remote server administration.
- Container and cloud ecosystem support.
- Flexible configuration management.
- A large open-source software ecosystem.

Many infrastructure and DevOps tools are designed
to operate effectively in Linux environments.

### Q9. Can Linux run without a graphical interface?

Yes.

Linux can operate through a command-line environment
without a desktop interface.

Production servers frequently run without a GUI
because graphical interfaces are unnecessary for
many server workloads.

### Q10. What is open-source software?

Open-source software makes source code available
under licenses that permit activities such as
inspection, modification and redistribution,
subject to license conditions.

---

## 3. Linux Architecture

### Q11. Explain Linux architecture.

```mermaid
flowchart TD
    A[Users] --> B[Applications]
    A --> C[Shell and Commands]
    B --> D[System Libraries]
    C --> D
    D --> E[System Call Interface]
    E --> F[Linux Kernel]
    F --> G[Hardware]
```

The kernel manages hardware and system resources.

System libraries provide reusable interfaces.

Applications and shell commands operate primarily
in user space.

### Q12. What is a kernel?

The kernel is the core component of an
operating system.

Its responsibilities include:

- Process scheduling.
- Memory management.
- Device management.
- Filesystem operations.
- Networking.
- Resource allocation.

### Q13. What is the difference between the kernel and shell?

| Kernel | Shell |
| --- | --- |
| Core operating system component | Command interpreter |
| Manages system resources | Interprets commands |
| Runs with kernel privileges | Generally operates in user space |
| Manages hardware access | Starts programs and executes commands |

### Q14. What is user space?

User space is the environment where applications,
shells and ordinary programs execute.

Applications request protected operating system
operations through system calls and related interfaces.

### Q15. What is kernel space?

Kernel space is the privileged execution environment
used by the kernel.

The kernel can perform protected operations and
manage access to system resources.

### Q16. What is a system call?

A system call is a mechanism through which a
user-space program requests a service from the kernel.

Examples include:

- Opening a file.
- Reading data.
- Creating a process.
- Establishing a network connection.

### Q17. Is Linux a monolithic or microkernel architecture?

Linux uses a monolithic kernel architecture
with support for loadable kernel modules.

Many operating system services execute in kernel space.

Loadable modules allow functionality to be added
or removed under appropriate conditions.

### Q18. What are system libraries?

System libraries provide reusable functions and
interfaces for applications.

For example, the C standard library provides
functions for file operations, memory allocation
and many operating system interactions.

---

## 4. Shell and Terminal

### Q19. What is a shell?

A shell is a command interpreter that processes
user commands, executes programs and supports
scripting and automation.

### Q20. What are some common Linux shells?

- Bash.
- Zsh.
- Fish.
- Dash.
- KornShell.

### Q21. What is the difference between a terminal and a shell?

A terminal provides the interface through which
users interact with command-line applications.

A shell interprets commands and controls execution.

### Q22. How do you identify the configured login shell?

```bash
echo "$SHELL"
```

In an interactive shell, inspect the current shell
process using:

```bash
ps -p $$ -o comm=
```

The SHELL variable does not necessarily identify
the currently executing shell.

### Q23. What is Bash?

Bash stands for Bourne Again Shell.

It supports:

- Variables.
- Conditional statements.
- Loops.
- Functions.
- Pipelines.
- Command substitution.
- Shell scripting.

### Q24. What is CLI?

CLI stands for Command Line Interface.

It allows users to interact with a system by
entering text-based commands.

### Q25. What is the difference between CLI and GUI?

| CLI | GUI |
| --- | --- |
| Text-based interaction | Graphical interaction |
| Suitable for scripting | Suitable for visual tasks |
| Easy to automate commands | Convenient for interactive use |
| Often preferred for remote administration | Often preferred for desktop applications |

### Q26. What is the PATH variable?

PATH contains directories searched by the shell
when locating executable commands.

```bash
echo "$PATH"
```

To locate a command:

```bash
command -v python3
```

### Q27. What is the difference between a shell built-in and an external command?

Shell built-ins are implemented inside the shell.

Examples in Bash:

- cd
- export
- read

External commands are separate executable programs.

Examples:

- grep
- ls
- cat

Use `type` to investigate how a command is resolved:

```bash
type cd

type ls
```

### Q28. What is a shell script?

A shell script is a text file containing commands
that a shell can execute.

Example:

```bash
#!/bin/bash

echo "Hello DevOps"
```

Shell scripts are commonly used for automation,
report generation, deployment and administration.

---

## 5. Basic Linux Commands

### Q29. How do you identify the current user?

```bash
whoami
```

For additional user and group information:

```bash
id
```

### Q30. How do you identify the Linux distribution?

```bash
cat /etc/os-release
```

### Q31. How do you check the kernel version?

```bash
uname -r
```

For broader kernel and machine information:

```bash
uname -a
```

### Q32. How do you check the hostname?

```bash
hostname
```

### Q33. How do you display the current working directory?

```bash
pwd
```

### Q34. How do you list hidden files?

```bash
ls -la
```

The `-a` option includes hidden entries.

The `-l` option displays detailed file information.

### Q35. What is the difference between touch and mkdir?

The touch command updates file timestamps or creates
an empty file if it does not exist.

```bash
touch report.txt
```

The mkdir command creates directories.

```bash
mkdir reports
```

### Q36. How do you create nested directories?

```bash
mkdir -p company/development/backend
```

### Q37. What is the difference between cp and mv?

The cp command copies files or directories.

```bash
cp source.txt backup.txt
```

The mv command moves or renames files.

```bash
mv old.txt new.txt
```

### Q38. What is the difference between rm and rmdir?

The rm command removes files and can remove
directories with appropriate options.

The rmdir command removes empty directories.

```bash
rmdir empty-directory
```

Always verify the target before removing files.

### Q39. What is the difference between absolute and relative paths?

An absolute path starts at the filesystem root.

```text
/home/student/documents/report.txt
```

A relative path is interpreted from the
current working directory.

```text
documents/report.txt
```

### Q40. Explain common directory navigation commands.

| Command | Purpose |
| --- | --- |
| `cd ..` | Go to the parent directory |
| `cd ~` | Go to the home directory |
| `cd /` | Go to the filesystem root |
| `cd -` | Return to the previous working directory |
| `pwd` | Display the current working directory |

### Q41. What is the difference between cat and less?

cat writes file contents to standard output.

```bash
cat application.log
```

less provides an interactive viewer for navigating
through text.

```bash
less application.log
```

Press `q` to exit less.

### Q42. How do you display the first and last lines of a file?

```bash
head -n 5 application.log

tail -n 5 application.log
```

### Q43. How do you monitor application logs continuously?

```bash
tail -f application.log
```

The command follows newly appended content.

Press Ctrl+C to stop monitoring.

### Q44. How do you search for text inside a file?

```bash
grep "ERROR" application.log
```

Case-insensitive search:

```bash
grep -i "error" application.log
```

Search with line numbers:

```bash
grep -n "ERROR" application.log
```

### Q45. How do you count the number of lines in a file?

```bash
wc -l application.log
```

The `-l` option counts newline characters.

### Q46. What is the difference between find and grep?

find searches filesystem entries based on conditions
such as name, type and permissions.

```bash
find . -type f -name "*.log"
```

grep searches text for matching patterns.

```bash
grep "ERROR" application.log
```

---

## 6. Redirection and Pipes

### Q47. What is standard input, output and error?

| Stream | File Descriptor | Purpose |
| --- | --- | --- |
| stdin | 0 | Standard input |
| stdout | 1 | Standard output |
| stderr | 2 | Standard error |

### Q48. What is the difference between > and >>?

The `>` operator redirects output and normally
overwrites the destination file.

```bash
echo "Linux" > notes.txt
```

The `>>` operator appends output.

```bash
echo "DevOps" >> notes.txt
```

### Q49. What is a pipe?

A pipe connects the standard output of one command
to the standard input of another.

```bash
grep "ERROR" application.log | wc -l
```

This counts the lines matching ERROR.

### Q50. How do you redirect error messages?

```bash
cat missing-file.txt 2> errors.log
```

To redirect standard output and standard error
to the same file:

```bash
command > combined.log 2>&1
```

Replace `command` with the actual program.

### Q51. What is the difference between a pipe and redirection?

A pipe connects commands.

Redirection changes where a command reads input
or writes output.

```bash
cat application.log | grep "ERROR"
```

```bash
grep "ERROR" application.log > errors.log
```

### Q52. What is command substitution?

Command substitution executes a command and
substitutes its standard output.

```bash
echo "Current user: $(whoami)"
```

---

## 7. Users and Permissions

### Q53. What is the root user?

Root is the traditional privileged Linux account
with user ID 0.

It has extensive administrative authority,
subject to applicable system security controls.

### Q54. What is sudo?

sudo executes a command as another user according to
configured authorization policies.

It commonly allows authorized users to perform
administrative tasks.

```bash
sudo -l
```

This shows privileges available under sudo policy.

### Q55. What is the difference between sudo and su?

sudo executes commands as another user according
to authorization policy.

su switches user identity, commonly starting
a shell for the target user.

### Q56. Explain Linux file permissions.

Basic Unix-style permissions are assigned to:

- File owner.
- File group.
- Others.

| Permission | Symbol | Numeric Value |
| --- | --- | --- |
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |

### Q57. Explain chmod 755.

```text
rwxr-xr-x
```

- Owner: Read, write and execute.
- Group: Read and execute.
- Others: Read and execute.

### Q58. Explain chmod 644, 600 and 700.

| Permission | Owner | Group | Others |
| --- | --- | --- | --- |
| 644 | rw- | r-- | r-- |
| 600 | rw- | --- | --- |
| 700 | rwx | --- | --- |

### Q59. What is the difference between chmod and chown?

chmod changes permission bits.

chown changes file ownership.

Changing ownership may require administrative
authorization.

### Q60. Why should chmod 777 not be used as a universal fix?

It grants read, write and execute permission
to all three permission categories.

Unnecessary write or execution access can expose
files and applications to misuse.

Apply only the permissions required for the task.

---

## 8. System Monitoring

### Q61. How do you check memory utilization?

```bash
free -h
```

Inspect total, available, used and swap memory.

### Q62. How do you check disk utilization?

```bash
df -h
```

Check inode utilization:

```bash
df -i
```

### Q63. What is the difference between df and du?

df reports filesystem capacity and usage.

du estimates storage used by files and directories.

```bash
du -sh ~/devops-assignments
```

### Q64. How do you check CPU information?

```bash
lscpu
```

To display the processing units available to
the current process:

```bash
nproc
```

### Q65. What is a load average?

Linux load averages describe system demand over
approximately 1, 5 and 15 minute intervals.

They account for runnable tasks and certain tasks
in uninterruptible sleep.

Use:

```bash
uptime
```

### Q66. Is load average the same as CPU utilization?

No.

Load average reflects demand on the system.

CPU utilization measures CPU time spent performing
work or in other activity categories.

High load may also involve storage I/O waits.

### Q67. Why does Linux show low free memory?

Linux uses memory for buffers and caches.

Low free memory alone does not indicate a problem.

Check the available memory value, swap activity
and actual application performance.

### Q68. How do you identify resource-intensive processes?

```bash
top
```

For CPU-intensive processes:

```bash
ps aux --sort=-%cpu | head -n 11
```

For memory-intensive processes:

```bash
ps aux --sort=-%mem | head -n 11
```

These examples use Linux procps utilities.

---

## 9. Process Management

### Q69. What is a process?

A process is a running instance of a program.

It has an execution state, process identifier,
memory resources and associated operating system
information.

### Q70. What are PID and PPID?

PID stands for Process Identifier.

PPID stands for Parent Process Identifier.

```bash
ps -eo pid,ppid,comm
```

### Q71. What is the difference between a program and a process?

A program is executable code or instructions.

A process is an executing instance of a program.

Multiple processes can originate from the same program.

### Q72. What is a background process?

A background job runs without occupying the
shell's foreground interaction.

```bash
sleep 60 &
```

### Q73. What is the difference between ps and top?

ps provides a snapshot of process information.

top provides an interactive, periodically updated
view of process activity.

### Q74. What is the difference between kill and kill -9?

By default, kill sends SIGTERM, requesting
process termination.

kill -9 sends SIGKILL, which cannot be caught
or ignored by the target process.

SIGKILL does not allow normal application cleanup.

Use graceful termination whenever possible.

### Q75. What is a zombie process?

A zombie is a terminated process whose parent
has not yet collected its termination status.

The process is no longer executing, but its
process table entry remains temporarily.

---

## 10. Scenario-Based Interview Questions

### Q76. A command returns "command not found". How do you troubleshoot it?

1. Verify spelling.
2. Check command availability.
3. Inspect PATH.
4. Check operating system compatibility.
5. Identify whether a required package is missing.

Commands:

```bash
command -v curl

echo "$PATH"

type curl
```

### Q77. A shell script returns "permission denied". What do you do?

Inspect the script permissions:

```bash
ls -l script.sh
```

If appropriate and authorized:

```bash
chmod u+x script.sh
```

Verify the result:

```bash
./script.sh
```

Also investigate parent-directory permissions
and filesystem execution restrictions when necessary.

### Q78. A server is running slowly. What is your approach?

Start by collecting evidence.

```bash
uptime

free -h

df -h

top
```

Investigate:

- Resource utilization.
- Application logs.
- Network connectivity.
- Recent deployment changes.
- Dependencies and database performance.

Do not assume the first abnormal metric is the
root cause.

### Q79. An application cannot write logs. What would you check?

- Disk capacity.
- Inode capacity.
- File permissions.
- Directory ownership and access.
- Application runtime identity.
- Read-only filesystem conditions.
- Application configuration.

Diagnostic commands:

```bash
df -h

df -i

ls -ld logs

ls -l logs
```

### Q80. How would you investigate a port conflict?

Check listening TCP sockets:

```bash
ss -ltnp
```

If available:

```bash
lsof -nP -iTCP:8080 -sTCP:LISTEN
```

Identify the process using the port.

Use another port or arrange to stop the existing
service if appropriate and authorized.

### Q81. A configuration change caused an application failure. What do you do?

1. Collect error logs.
2. Identify the recent configuration change.
3. Compare with the known-good configuration.
4. Validate configuration syntax.
5. Restore the approved backup if required.
6. Verify application functionality.
7. Document the incident.

Compare files using:

```bash
diff -u old.conf new.conf
```

### Q82. How do you investigate a disk-space alert?

```bash
df -h

df -i
```

Inspect relevant directories:

```bash
du -sh ~/devops-assignments/*
```

Determine whether the cause is large files,
inode exhaustion, backups or excessive logs.

Follow approved cleanup and retention procedures.

### Q83. How do you investigate application log errors?

```bash
grep -in "error" application.log

grep -ic "error" application.log

tail -n 20 application.log
```

Correlate relevant error messages with application
behaviour and other available evidence.

### Q84. What would you check before restarting an application?

- Reason for the restart.
- Application logs.
- Existing connections and workloads.
- Potential downtime.
- Configuration validity.
- Required authorization.
- Recovery or rollback procedure.

Restarting an application without investigating
may temporarily hide the underlying problem.

### Q85. How would you investigate a DNS or connectivity problem?

```bash
ip addr

ip route

getent hosts example.com

curl -I --connect-timeout 5 https://example.com
```

Check network interfaces, routing, DNS resolution
and application-level connectivity separately.

Networking will be covered in detail in later modules.

---

## 11. Practical Interview Challenges

### Q86. Create the following directory structure using one command.

```text
project/
├── config/
├── logs/
└── scripts/
```

??? success "Reference Solution"
    ```bash
    mkdir -p project/{config,logs,scripts}
    ```

    This solution uses Bash brace expansion.

### Q87. Find all log files inside the project directory.

??? success "Reference Solution"
    ```bash
    find project -type f -name "*.log"
    ```

### Q88. Count all lines containing ERROR.

??? success "Reference Solution"
    ```bash
    grep -c "ERROR" application.log
    ```

### Q89. Display the last five matching error messages.

??? success "Reference Solution"
    ```bash
    grep "ERROR" application.log | tail -n 5
    ```

### Q90. Create a timestamped backup of a configuration file.

??? success "Reference Solution"
    ```bash
    cp app.conf "app.conf.$(date +%Y%m%d-%H%M%S).bak"
    ```

### Q91. Create a private file that only the owner can access.

??? success "Reference Solution"
    ```bash
    touch private.txt

    chmod 600 private.txt
    ```

### Q92. Generate a basic Linux server health report.

??? success "Reference Solution"
    ```bash
    {
        echo "Hostname: $(hostname)"
        echo "Date: $(date)"
        uptime
        free -h
        df -h
    } > server-health.txt
    ```

### Q93. How do you check whether a Bash script contains syntax errors?

??? success "Reference Solution"
    ```bash
    bash -n script.sh
    ```

    Syntax validation does not guarantee that the
    script will execute successfully.

### Q94. Extract application errors and store them separately.

??? success "Reference Solution"
    ```bash
    grep "ERROR" application.log > errors.log
    ```

### Q95. Find the most resource-intensive processes.

??? success "Reference Solution"
    ```bash
    ps aux --sort=-%cpu | head -n 11

    ps aux --sort=-%mem | head -n 11
    ```

---

## 12. DevOps Engineering Questions

### Q96. How is Linux used in CI/CD?

Linux environments are frequently used to execute:

- Source code checkout.
- Application builds.
- Automated tests.
- Container image creation.
- Deployment scripts.
- Infrastructure automation.

### Q97. How is Linux related to Docker?

Docker uses operating system capabilities, including
Linux namespaces and control groups for Linux
containers, to support process isolation and
resource management.

Linux containers normally share the kernel of
their host environment instead of having a separate
guest kernel for every container.

### Q98. How is Linux related to cloud computing?

Many cloud virtual machines run Linux.

DevOps engineers use Linux to manage applications,
networking, automation, containers, monitoring
and remote administration.

### Q99. What tasks does a Linux-based DevOps engineer perform?

Common responsibilities include:

- Infrastructure configuration.
- Application deployment.
- System monitoring.
- Log analysis.
- Process and service administration.
- Automation.
- CI/CD troubleshooting.
- Incident investigation.
- Configuration and security management.

### Q100. How would you approach an unfamiliar production issue?

A professional approach is:

1. Understand the symptoms and business impact.
2. Collect relevant evidence.
3. Examine recent deployments or changes.
4. Form and test a hypothesis.
5. Communicate findings to the responsible team.
6. Implement an authorized solution.
7. Verify recovery.
8. Document the root cause and preventive actions.

The goal is not simply to memorize commands,
but to solve problems systematically.

---

## 13. Interview Preparation Projects

Be prepared to explain the Linux Administration
Toolkit developed in this chapter.

### Possible Interview Follow-Up Questions

1. Why did you develop the toolkit?
2. What problems does it solve?
3. How does the log analyzer work?
4. How do the scripts handle missing files?
5. How are backups named?
6. How do you verify a backup?
7. How would you implement logging?
8. How would you automate execution?
9. How would you test the scripts?
10. How would you improve the project for production?

Refer to:

- [Practical Implementation](practical.md)
- [Real-World Examples](examples.md)
- [Troubleshooting](troubleshooting.md)
- [Practice Assignments](assignment.md)
- [Assignment Solutions](solutions.md)

---

## 14. Interview Readiness Checklist

- [ ] I can explain Linux fundamentals.
- [ ] I understand Linux architecture.
- [ ] I understand the kernel and shell.
- [ ] I can navigate the filesystem.
- [ ] I can manage files and directories.
- [ ] I understand permissions.
- [ ] I can explain pipes and redirection.
- [ ] I can analyse sample logs.
- [ ] I can inspect system resources.
- [ ] I understand process management basics.
- [ ] I can investigate common Linux errors.
- [ ] I can explain basic shell scripting.
- [ ] I can demonstrate my Linux administration project.
- [ ] I can explain how Linux is used in DevOps.

!!! success "Chapter Completion"
    You have reached the end of Chapter 01:
    Introduction to Linux.

    Continue practising until you can explain these
    concepts and execute the relevant commands
    independently.

    The upcoming chapters will explore each topic
    in greater depth.
