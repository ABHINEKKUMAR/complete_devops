
# Knowledge Check — Introduction to Linux

## 1. Introduction

This knowledge check helps you evaluate your
understanding of Linux fundamentals.

There are no marks, grades or time restrictions.

Attempt each question independently before expanding
the answer. If you find a question difficult, revisit
the corresponding theory or practical section.

## Quiz Categories

- Linux fundamentals.
- Linux architecture.
- Command-line knowledge.
- Command output prediction.
- File permissions.
- System administration.
- Troubleshooting scenarios.
- Shell scripting.
- Real-world DevOps situations.

---

## 2. Linux Fundamentals

### Question 1 — What exactly is Linux?

- A. A programming language
- B. An operating system kernel
- C. A database management system
- D. A web server

??? success "Show Answer and Explanation"
    **Correct answer: B**

    Linux is an open-source operating system kernel.

    Linux distributions combine the kernel with
    utilities, libraries and other software to provide
    a usable operating system.

---

### Question 2 — Which is a Linux distribution?

- A. Ubuntu
- B. PostgreSQL
- C. Git
- D. Nginx

??? success "Show Answer and Explanation"
    **Correct answer: A — Ubuntu**

    Ubuntu is a Linux distribution.

    PostgreSQL is a database, Git is a version control
    system and Nginx is a web server and reverse proxy.

---

### Question 3 — What is the primary responsibility of the kernel?

- A. Designing webpages
- B. Managing hardware and system resources
- C. Editing documents
- D. Managing Git repositories

??? success "Show Answer and Explanation"
    **Correct answer: B**

    The kernel manages CPU scheduling, memory,
    processes, devices and other system resources.

---

### Question 4 — What is a shell?

- A. A hardware component
- B. A command interpreter
- C. A storage device
- D. A network protocol

??? success "Show Answer and Explanation"
    **Correct answer: B**

    A shell interprets user commands and executes
    them or starts the appropriate programs.

    Bash, Zsh and Fish are examples.

---

### Question 5 — What is the difference between a terminal and a shell?

??? success "Show Answer and Explanation"
    A terminal provides an interface for interacting
    with command-line applications.

    A shell interprets commands entered through
    that interface.

---

### Question 6 — Why is Linux commonly used in DevOps?

??? success "Show Answer and Explanation"
    Linux provides powerful automation capabilities,
    command-line tools, remote administration,
    flexible configuration and a large ecosystem.

    It is widely used in cloud infrastructure,
    containers, application servers and CI/CD systems.

---

### Question 7 — What is the root user?

- A. A regular application user
- B. A privileged administrative user
- C. A Linux directory
- D. A background process

??? success "Show Answer and Explanation"
    **Correct answer: B**

    The root user traditionally has user ID 0
    and extensive administrative authority.

    Privileged access should only be used when
    required and authorized.

---

## 3. Linux Architecture

### Question 8 — Arrange these components logically

- Hardware
- Shell
- User
- Kernel
- Application

??? success "Show Answer and Explanation"
    One common command-line interaction is:

    ```mermaid
    flowchart TD
        A[User] --> B[Terminal and Shell]
        B --> C[Application or Command]
        C --> D[Linux Kernel]
        D --> E[Hardware]
    ```

    The kernel manages access to system resources.

    Shell built-in commands may execute directly
    within the shell.

---

### Question 9 — What is a Linux distribution?

??? success "Show Answer and Explanation"
    A Linux distribution combines the Linux kernel,
    system utilities, libraries, package management
    and application software.

    Examples include Ubuntu, Debian, Fedora,
    Rocky Linux and Arch Linux.

---

### Question 10 — Is Linux case-sensitive?

??? success "Show Answer and Explanation"
    Linux commands and typical Linux filesystems
    are case-sensitive.

    For example:

    ```text
    report.txt
    Report.txt
    REPORT.txt
    ```

    These can represent three different files on a
    case-sensitive filesystem.

---

## 4. Basic Linux Commands

### Question 11 — Which command displays the current username?

- A. pwd
- B. whoami
- C. hostname
- D. uptime

??? success "Show Answer and Explanation"
    **Correct answer: B**

    ```bash
    whoami
    ```

---

### Question 12 — Which command displays the current directory?

- A. cd
- B. ls
- C. pwd
- D. cat

??? success "Show Answer and Explanation"
    **Correct answer: C**

    ```bash
    pwd
    ```

    PWD means print working directory.

---

### Question 13 — How can you display hidden files?

??? success "Show Answer and Explanation"
    ```bash
    ls -la
    ```

    The `-a` option includes hidden entries.

    The `-l` option displays detailed information.

---

### Question 14 — Which command identifies the kernel release?

??? success "Show Answer and Explanation"
    ```bash
    uname -r
    ```

    To identify the Linux distribution:

    ```bash
    cat /etc/os-release
    ```

    These commands provide different information.

---

### Question 15 — What is the difference between cp and mv?

??? success "Show Answer and Explanation"
    `cp` copies files or directories.

    ```bash
    cp source.txt backup.txt
    ```

    `mv` moves or renames files.

    ```bash
    mv old.txt new.txt
    ```

---

### Question 16 — What does mkdir -p do?

??? success "Show Answer and Explanation"
    It creates missing parent directories and
    succeeds if the requested directory already exists.

    ```bash
    mkdir -p project/src/backend
    ```

---

### Question 17 — What is the difference between an absolute path and a relative path?

??? success "Show Answer and Explanation"
    An absolute path begins from the filesystem root.

    ```text
    /home/student/project
    ```

    A relative path is interpreted from the
    current working directory.

    ```text
    project
    ```

---

### Question 18 — What does cd - do?

??? success "Show Answer and Explanation"
    It changes the current directory to the
    previous working directory.

---

## 5. Predict the Command Output

### Question 19

What will be displayed?

```bash
echo "Linux is powerful"
```

??? success "Show Answer and Explanation"
    ```text
    Linux is powerful
    ```

    The echo command displays its arguments.

---

### Question 20

Predict the contents of `practice.txt`.

```bash
echo "Linux" > practice.txt

echo "DevOps" >> practice.txt

cat practice.txt
```

??? success "Show Answer and Explanation"
    ```text
    Linux
    DevOps
    ```

    The first command writes the file.

    The second command appends content.

---

### Question 21

Predict the contents of `practice.txt`.

```bash
echo "Linux" > practice.txt

echo "Docker" > practice.txt

cat practice.txt
```

??? success "Show Answer and Explanation"
    ```text
    Docker
    ```

    The second redirection overwrites the existing
    file contents.

---

### Question 22

What does the following command return?

```bash
printf 'Linux\nDocker\nKubernetes\n' > tools.txt

wc -l tools.txt
```

??? success "Show Answer and Explanation"
    The line count is:

    ```text
    3 tools.txt
    ```

    The `-l` option counts newline characters.

---

### Question 23

Predict the output:

```bash
printf 'Linux\nDocker\nKubernetes\n' > tools.txt

head -n 2 tools.txt
```

??? success "Show Answer and Explanation"
    ```text
    Linux
    Docker
    ```

---

### Question 24

Predict the output:

```bash
tail -n 1 tools.txt
```

Assume the file was created in Question 23.

??? success "Show Answer and Explanation"
    ```text
    Kubernetes
    ```

---

### Question 25

Predict the output:

```bash
printf 'INFO Started\nERROR Failed\nINFO Stopped\n' > app.log

grep "ERROR" app.log
```

??? success "Show Answer and Explanation"
    ```text
    ERROR Failed
    ```

    grep displays lines matching the supplied pattern.

---

### Question 26

What is the output?

```bash
printf 'ERROR First\nINFO Started\nERROR Second\n' > app.log

grep -c "ERROR" app.log
```

??? success "Show Answer and Explanation"
    ```text
    2
    ```

    The `-c` option counts matching lines.

---

### Question 27

What is the output?

```bash
printf 'devops\nlinux\ndocker\n' | sort
```

??? success "Show Answer and Explanation"
    ```text
    devops
    docker
    linux
    ```

    The pipe sends the output of printf to sort.

---

## 6. File Permissions

### Question 28 — What are the numeric permission values?

??? success "Show Answer and Explanation"
    | Permission | Value |
    | --- | --- |
    | Read | 4 |
    | Write | 2 |
    | Execute | 1 |
    | No access | 0 |

---

### Question 29 — What does chmod 644 mean?

??? success "Show Answer and Explanation"
    ```text
    rw-r--r--
    ```

    - Owner: Read and write.
    - Group: Read.
    - Others: Read.

---

### Question 30 — What does chmod 700 mean?

??? success "Show Answer and Explanation"
    ```text
    rwx------
    ```

    - Owner: Read, write and execute.
    - Group: No access.
    - Others: No access.

---

### Question 31 — Which permission allows only the owner to read and write a file?

- A. 777
- B. 644
- C. 600
- D. 755

??? success "Show Answer and Explanation"
    **Correct answer: C — 600**

    ```bash
    chmod 600 private.txt
    ```

---

### Question 32 — Should chmod 777 be used to solve every permission error?

??? success "Show Answer and Explanation"
    No.

    It grants read, write and execute permission
    to the owner, group and others.

    Permissions should follow the principle of least
    privilege. Grant only the access required.

---

## 7. System Administration

### Question 33 — Which command displays memory utilization?

- A. df -h
- B. free -h
- C. pwd
- D. hostname

??? success "Show Answer and Explanation"
    **Correct answer: B**

    ```bash
    free -h
    ```

---

### Question 34 — What is the difference between df and du?

??? success "Show Answer and Explanation"
    `df` displays filesystem capacity and utilization.

    ```bash
    df -h
    ```

    `du` estimates disk usage for files and directories.

    ```bash
    du -sh project/
    ```

---

### Question 35 — Which command displays running processes interactively?

??? success "Show Answer and Explanation"
    ```bash
    top
    ```

    Press `q` to exit.

---

### Question 36 — What is a PID?

??? success "Show Answer and Explanation"
    PID means Process Identifier.

    Linux uses process identifiers to distinguish
    processes within a process namespace.

---

### Question 37 — What does uptime display?

??? success "Show Answer and Explanation"
    The uptime command displays system running time,
    logged-in user information and load averages.

    ```bash
    uptime
    ```

---

### Question 38 — Does low free memory always indicate a problem?

??? success "Show Answer and Explanation"
    No.

    Linux uses RAM for caches to improve performance.

    Examine available memory, swap activity and
    application performance before diagnosing a problem.

---

## 8. Troubleshooting Scenarios

### Question 39 — Command Not Found

You execute a command and receive:

```text
command not found
```

What should you check?

??? success "Show Answer and Explanation"
    Investigate:

    - Command spelling.
    - Whether the software is installed.
    - The PATH environment variable.
    - Operating system compatibility.

    For example:

    ```bash
    command -v curl

    echo "$PATH"
    ```

---

### Question 40 — Permission Denied

A valid script cannot be executed:

```text
Permission denied
```

How would you investigate?

??? success "Show Answer and Explanation"
    First inspect permissions:

    ```bash
    ls -l script.sh
    ```

    If the owner lacks execute permission and is
    authorized to modify the file:

    ```bash
    chmod u+x script.sh
    ```

    Execute and verify:

    ```bash
    ./script.sh
    ```

---

### Question 41 — No Such File or Directory

A file cannot be found. What should you do first?

??? success "Show Answer and Explanation"
    Check the current working directory and files:

    ```bash
    pwd
    ls -la
    ```

    Search for the expected file within the
    appropriate authorized directory.

    ```bash
    find . -name "report.txt"
    ```

---

### Question 42 — Address Already in Use

Your application fails with this error:

```text
Address already in use
```

What does it mean?

??? success "Show Answer and Explanation"
    Another process may already be listening on
    the requested address and port.

    Investigate using:

    ```bash
    ss -ltnp
    ```

    If lsof is installed:

    ```bash
    lsof -nP -iTCP:8000 -sTCP:LISTEN
    ```

    Use another available port or stop the existing
    practice process if authorized.

---

### Question 43 — No Space Left on Device

Which commands should you execute?

??? success "Show Answer and Explanation"
    ```bash
    df -h

    df -i

    du -sh .
    ```

    Investigate filesystem capacity and inode usage.

    Do not randomly delete system files.

---

### Question 44 — Application Is Running Slowly

What information should you collect?

??? success "Show Answer and Explanation"
    Start with:

    ```bash
    uptime

    free -h

    df -h

    top
    ```

    Then inspect application logs, network performance
    and recent changes.

    Resource utilization alone does not establish
    the root cause.

---

## 9. Shell Scripting Knowledge

### Question 45 — What is the purpose of a shebang?

Consider:

```bash
#!/bin/bash
```

??? success "Show Answer and Explanation"
    The shebang identifies the interpreter used
    when executing the script directly.

    In this example, it specifies Bash.

---

### Question 46 — Predict the script output

```bash
#!/bin/bash

NAME="DevOps"

echo "Welcome to $NAME"
```

??? success "Show Answer and Explanation"
    ```text
    Welcome to DevOps
    ```

    The shell expands the NAME variable.

---

### Question 47 — What does command substitution mean?

```bash
echo "Current user: $(whoami)"
```

??? success "Show Answer and Explanation"
    Command substitution executes a command and
    substitutes its standard output into the
    surrounding expression.

    For a user named student, the output is:

    ```text
    Current user: student
    ```

---

### Question 48 — How do you save script output to a file?

??? success "Show Answer and Explanation"
    ```bash
    ./system-info.sh > report.txt
    ```

    This redirects standard output to report.txt.

    Existing contents are overwritten.

    Use `>>` to append instead.

---

### Question 49 — What does exit status 0 generally indicate?

??? success "Show Answer and Explanation"
    Exit status 0 conventionally indicates successful
    command completion.

    Nonzero statuses have command-specific meanings.

    Check the previous command's exit status:

    ```bash
    echo $?
    ```

---

### Question 50 — How can you check Bash script syntax without executing its commands?

??? success "Show Answer and Explanation"
    ```bash
    bash -n script.sh
    ```

    This checks shell syntax.

    It does not guarantee correct runtime behaviour.

---

## 10. Independent Practical Challenges

Attempt the following tasks without looking at
previous chapter solutions.

### Challenge 1 — Directory Management

Create a directory named knowledge-check containing:

- scripts
- logs
- reports

??? success "Show Reference Solution"
    ```bash
    mkdir -p knowledge-check/{scripts,logs,reports}
    ```

### Challenge 2 — Log Analysis

Create a sample log with two errors and one warning.

Count errors and save them into a separate file.

??? success "Show Reference Solution"
    ```bash
    printf 'ERROR One\nWARNING Notice\nERROR Two\n' > app.log

    grep -c "^ERROR" app.log

    grep "^ERROR" app.log > errors.log
    ```

### Challenge 3 — Configuration Backup

Create a sample configuration and make a
timestamped backup.

??? success "Show Reference Solution"
    ```bash
    echo "PORT=8080" > app.conf

    cp app.conf "app.conf.$(date +%Y%m%d-%H%M%S).bak"
    ```

### Challenge 4 — System Health Report

Generate a report containing hostname,
memory, disk usage and uptime.

??? success "Show Reference Solution"
    ```bash
    {
        hostname
        free -h
        df -h
        uptime
    } > server-health.txt
    ```

### Challenge 5 — Secure File Permissions

Create a file that only its owner can read and write.

??? success "Show Reference Solution"
    ```bash
    touch private.txt

    chmod 600 private.txt

    ls -l private.txt
    ```

---

## 11. True or False

??? question "Linux and Ubuntu are exactly the same thing."
    **False.**

    Ubuntu is a distribution that uses the Linux kernel.

??? question "The pwd command displays the current working directory."
    **True.**

??? question "The >> operator overwrites all existing file contents."
    **False.**

    It appends content.

??? question "Every Linux distribution uses the same package manager."
    **False.**

??? question "Root privileges are necessary to execute every Linux command."
    **False.**

??? question "The grep command can filter matching lines."
    **True.**

??? question "A successful Bash syntax check guarantees that a script has no runtime errors."
    **False.**

??? question "Every nonzero exit status has exactly the same meaning."
    **False.**

??? question "It is good practice to investigate a problem before restarting a production service."
    **True.**

??? question "DevOps engineers use Linux for automation, deployment and administration."
    **True.**

---

## 12. Personal Learning Reflection

After completing this knowledge check, answer:

1. Which Linux concepts are now clear?
2. Which commands can you execute without assistance?
3. Which topics require additional practice?
4. Can you investigate common Linux errors?
5. Can you create and execute a Bash script?
6. Can you independently generate a system report?
7. Can you explain your commands to another student?

---

## 13. Learning Completion Checklist

- [ ] Understood Linux fundamentals.
- [ ] Understood Linux architecture.
- [ ] Practised basic Linux commands.
- [ ] Predicted command outputs.
- [ ] Understood file permissions.
- [ ] Examined system resources.
- [ ] Investigated common Linux errors.
- [ ] Understood basic shell scripting.
- [ ] Completed practical challenges.
- [ ] Identified topics that need further practice.

!!! success "Keep Learning"
    This knowledge check is for your own improvement.

    There are no marks or grades. Repeat the exercises
    until you understand the concepts and can perform
    the implementation independently.

## Next Step

Continue with [Linux Interview Questions](interview-questions.md).
