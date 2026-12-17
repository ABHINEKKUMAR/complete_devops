
# Linux Troubleshooting — Introduction to Linux

## 1. Introduction

Troubleshooting is the systematic process of identifying,
diagnosing and resolving problems in a computer system.

A DevOps engineer must understand how to investigate
problems instead of randomly executing commands.

Common Linux problems include:

- Command not found.
- Permission denied.
- File or directory not found.
- Disk space exhaustion.
- High memory utilization.
- High CPU utilization.
- Application failures.
- Network connectivity problems.
- Service failures.
- Port conflicts.

!!! warning "Safety First"
    Always perform practice exercises in a dedicated
    Linux environment. Production system changes
    require authorization and appropriate backups.

---

## 2. Standard Troubleshooting Methodology

```mermaid
flowchart TD
    A[Problem Reported] --> B[Collect Information]
    B --> C[Identify Symptoms]
    C --> D[Investigate Possible Causes]
    D --> E[Test Hypothesis]
    E --> F[Apply Appropriate Solution]
    F --> G[Verify the Result]
    G --> H{Problem Resolved?}
    H -->|Yes| I[Document the Incident]
    H -->|No| D
```

### Golden Rules

1. Understand the reported problem.
2. Collect evidence before making changes.
3. Check logs and system resources.
4. Identify the most probable cause.
5. Apply the smallest necessary change.
6. Verify that the problem is resolved.
7. Document the root cause and solution.

---

## 3. Error 01 — Command Not Found

### Error Message

```text
bash: examplecmd: command not found
```

### Possible Causes

- Incorrect command spelling.
- Required software is not installed.
- Executable is not included in PATH.
- Incorrect operating system or shell.

### Diagnosis

```bash
command -v examplecmd
type examplecmd
echo "$PATH"
```

### Solution

Check the command spelling.

For example, if `curl` is unavailable on Ubuntu:

```bash
sudo apt update
sudo apt install curl
```

Verify the installation:

```bash
curl --version
```

Installing packages requires an authorized account.

### Prevention

- Check operating system compatibility.
- Use trusted package repositories.
- Document software dependencies.

---

## 4. Error 02 — Permission Denied

### Error Message

```text
bash: ./demo.sh: Permission denied
```

### Possible Causes

- Execute permission is missing.
- Current user does not have required access.
- Parent directory permissions restrict access.
- Filesystem is mounted with execution restrictions.

### Reproduce the Problem

```bash
mkdir -p ~/linux-troubleshooting

cd ~/linux-troubleshooting

printf '#!/bin/bash\necho "Hello Linux"\n' > demo.sh

chmod 644 demo.sh

./demo.sh
```

### Diagnosis

```bash
ls -l demo.sh
whoami
id
```

### Solution

Grant execute permission to the file owner:

```bash
chmod u+x demo.sh
```

Execute the script:

```bash
./demo.sh
```

Expected output:

```text
Hello Linux
```

### Prevention

Assign only the permissions required for the task.

!!! warning
    Do not use `chmod 777` as a default fix.
    It can introduce unnecessary security risks.

---

## 5. Error 03 — No Such File or Directory

### Error Message

```text
cat: report.txt: No such file or directory
```

### Possible Causes

- File does not exist.
- Incorrect filename.
- Incorrect working directory.
- Uppercase and lowercase mismatch.
- Broken symbolic link.

### Diagnosis

```bash
pwd
ls -la
find ~/linux-troubleshooting -name "report.txt"
```

### Solution

Navigate to the correct directory or provide the
correct absolute path.

For this practice exercise, create the missing file:

```bash
cd ~/linux-troubleshooting

echo "Linux Report" > report.txt

cat report.txt
```

Expected output:

```text
Linux Report
```

### Prevention

Verify paths and filenames before executing commands.

Do not create an empty replacement for a missing
production configuration without checking what the
original file contained.

---

## 6. Error 04 — File Already Exists

### Error Message

```text
mkdir: cannot create directory 'backup': File exists
```

### Reproduce the Problem

```bash
cd ~/linux-troubleshooting

mkdir -p backup
mkdir backup
```

### Diagnosis

```bash
ls -ld backup
```

### Solution

If the existing path is a directory, use:

```bash
mkdir -p backup
```

The `-p` option creates missing parent directories
and succeeds when the requested directory exists.

If the existing path is a regular file, choose another
directory name or investigate the conflict.

### Prevention

Use appropriate existence checks in automation scripts.

---

## 7. Error 05 — Directory Not Empty

### Error Message

```text
rmdir: failed to remove 'testdir': Directory not empty
```

### Reproduce the Problem

```bash
cd ~/linux-troubleshooting

mkdir -p testdir
touch testdir/sample.txt

rmdir testdir
```

### Diagnosis

```bash
ls -la testdir
```

### Solution

Inspect the contents and remove only the known
practice file.

```bash
rm -i testdir/sample.txt

rmdir testdir
```

Confirm the removal only if the file is no longer needed.

### Prevention

Inspect a directory before removing it.

!!! warning
    Never use recursive force deletion on unfamiliar
    system or production directories.

---

## 8. Error 06 — No Space Left on Device

### Error Message

```text
No space left on device
```

### Possible Causes

- Filesystem capacity is exhausted.
- Excessive log files.
- Large backup files.
- Inode exhaustion.
- Storage quota limitations.

### Diagnosis

Check disk utilization:

```bash
df -h
```

Check inode utilization:

```bash
df -i
```

Inspect the practice directory:

```bash
du -sh ~/linux-troubleshooting
```

Find larger files in the practice directory:

```bash
du -ah ~/linux-troubleshooting | sort -rh | head -n 10
```

### Solution

Depending on the cause:

- Archive old logs according to retention policy.
- Remove unnecessary approved files.
- Review application storage requirements.
- Increase storage capacity when necessary.
- Investigate excessive creation of small files.

### Prevention

Implement disk monitoring, log rotation and capacity
planning.

!!! note
    Do not intentionally fill a production filesystem
    to reproduce this error.

---

## 9. Error 07 — High Memory Utilization

### Symptoms

- Applications respond slowly.
- Processes terminate unexpectedly.
- System becomes unresponsive.
- Excessive swapping.

### Diagnosis

```bash
free -h
```

Inspect memory-consuming processes:

```bash
ps aux --sort=-%mem | head -n 10
```

View system activity:

```bash
top
```

Press `q` to exit.

### Important Information

Linux uses available RAM for caching. Low free memory
does not necessarily indicate a memory problem.

Consider:

- Available memory.
- Swap activity.
- Application performance.
- Historical resource utilization.

### Solution

- Identify memory-intensive applications.
- Investigate possible memory leaks.
- Review application configuration.
- Increase resources when justified.

### Prevention

Implement continuous memory and application monitoring.

---

## 10. Error 08 — High CPU Utilization

### Symptoms

- Slow application responses.
- Delayed command execution.
- Increased system load.

### Diagnosis

```bash
uptime
nproc
top
```

Identify CPU-consuming processes:

```bash
ps aux --sort=-%cpu | head -n 10
```

### Solution

- Identify the responsible process.
- Investigate application logs.
- Determine whether the workload is expected.
- Optimize code or application configuration.
- Scale resources if necessary.

### Prevention

Use performance monitoring and workload testing.

!!! note
    Load average is not the same as CPU utilization.
    On Linux, it can also reflect tasks waiting in
    uninterruptible states, such as certain I/O waits.

---

## 11. Error 09 — Address Already in Use

### Error Message

```text
OSError: [Errno 98] Address already in use
```

On macOS, a similar error may appear as:

```text
OSError: [Errno 48] Address already in use
```

### Possible Cause

Another process is already listening on the requested
network port or conflicting address.

### Practical Simulation

Open Terminal 1:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open Terminal 2 and execute the same command:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

The second server should fail because the first server
already occupies the port.

### Diagnosis on Linux

```bash
ss -ltnp
```

If `lsof` is installed:

```bash
lsof -nP -iTCP:8000 -sTCP:LISTEN
```

### Solution 1 — Use Another Port

```bash
python3 -m http.server 8001 --bind 127.0.0.1
```

### Solution 2 — Stop the Existing Practice Server

Return to Terminal 1 and press:

```text
Ctrl + C
```

Then restart the required server.

### Industry Application

Port conflicts are common during:

- Web application deployments.
- Local development.
- Docker container deployments.
- API server configuration.
- Running documentation servers.

Do not terminate an unknown production process simply
because it occupies a required port.

---

## 12. Error 10 — Process Not Found

### Possible Causes

- Process has already completed.
- Incorrect process ID.
- Application failed to start.
- Process visibility is restricted.

### Diagnosis

```bash
ps aux
pgrep -a sleep
```

### Practical Simulation

Start a sample process:

```bash
sleep 300 &
demo_pid=$!
```

Verify the process:

```bash
ps -p "$demo_pid"
```

Stop the sample process:

```bash
kill "$demo_pid"
```

Verify again:

```bash
ps -p "$demo_pid"
```

The sample process should no longer appear.

### Prevention

Verify process identity before sending signals.

Manage production services through the appropriate
service manager whenever possible.

---

## 13. Error 11 — Network Connectivity Failure

### Symptoms

- Cannot access external websites.
- Application cannot connect to another server.
- API requests fail.
- Domain names cannot be resolved.

### Diagnosis

Check network interfaces:

```bash
ip addr
```

Check routing information:

```bash
ip route
```

Test basic connectivity:

```bash
ping -c 4 1.1.1.1
```

Check DNS resolution:

```bash
getent hosts example.com
```

Test HTTP connectivity:

```bash
curl -I --connect-timeout 5 https://example.com
```

### Possible Causes

- Incorrect network configuration.
- Missing or incorrect route.
- DNS resolution failure.
- Firewall restrictions.
- Remote service unavailable.

### Solution

Investigate the failing layer before making changes.

```mermaid
flowchart TD
    A[Network Problem] --> B[Check Network Interface]
    B --> C[Check IP Address and Route]
    C --> D[Test Connectivity]
    D --> E[Test DNS Resolution]
    E --> F[Test Application Connectivity]
```

### Important Note

A failed ping does not necessarily indicate that a
server is unavailable. ICMP traffic may be blocked.

Detailed networking troubleshooting will be covered
in the networking module.

---

## 14. Error 12 — Executable Script Fails

### Error Message

```text
bad interpreter: No such file or directory
```

### Possible Causes

- Invalid shebang.
- Required interpreter is unavailable.
- Windows-style CRLF line endings.
- Incorrect script path.

### Diagnosis

```bash
head -n 1 demo.sh
command -v bash
file demo.sh
bash -n demo.sh
```

### Correct Shebang

```bash
#!/bin/bash
```

Alternatively, for scripts that should use Bash
from the user's PATH:

```bash
#!/usr/bin/env bash
```

### Solution

Verify the interpreter path.

In VS Code, change the file line endings from
CRLF to LF if necessary.

Save the file and execute:

```bash
bash demo.sh
```

### Prevention

- Use correct interpreter declarations.
- Maintain consistent line endings.
- Validate scripts before execution.

---

## 15. Error 13 — Service Failed to Start

### Business Situation

A web server or another service is not running.

### Diagnosis on Systemd-Based Linux Systems

For an installed Nginx service:

```bash
systemctl status nginx
```

Inspect its recent logs:

```bash
journalctl -u nginx -n 50 --no-pager
```

Check the configuration syntax:

```bash
sudo nginx -t
```

Inspect listening ports:

```bash
ss -ltnp
```

### Possible Causes

- Incorrect configuration.
- Port conflict.
- Permission problems.
- Missing dependencies.
- Insufficient resources.

### Solution

Correct the identified issue and validate the
configuration.

If authorized, restart the affected service:

```bash
sudo systemctl restart nginx
```

Verify:

```bash
systemctl status nginx
```

!!! note
    This example requires Nginx and a systemd-based
    environment. Not every container or Linux
    installation uses systemd.

---

## 16. Error 14 — Application Log Contains Errors

### Create Sample Logs

```bash
cd ~/linux-troubleshooting

cat > application.log <<'EOF'
INFO Application started
WARNING Response time increased
ERROR Database connection failed
ERROR Request timed out
INFO Application recovered
EOF
```

### Diagnose

```bash
grep -n "ERROR" application.log

grep -c "ERROR" application.log

tail -n 3 application.log
```

### Expected Result

Two error messages should be identified.

### Investigation Process

1. Identify the error and its context.
2. Determine when the error occurred.
3. Check related services.
4. Check recent changes.
5. Reproduce the problem where safe.
6. Verify the root cause.
7. Apply and validate the fix.

Do not assume that every log message labelled ERROR
represents the root cause of an incident.

---

## 17. Troubleshooting Command Reference

| Problem | Diagnostic Commands |
| --- | --- |
| Command unavailable | `command -v`, `type` |
| Permission denied | `ls -l`, `id`, `whoami` |
| File missing | `pwd`, `ls`, `find` |
| Disk full | `df -h`, `df -i`, `du` |
| High memory usage | `free -h`, `ps`, `top` |
| High CPU usage | `uptime`, `ps`, `top` |
| Port conflict | `ss`, `lsof` |
| Process unavailable | `ps`, `pgrep` |
| Network failure | `ip`, `ping`, `getent`, `curl` |
| Script failure | `file`, `head`, `bash -n` |
| Service failure | `systemctl`, `journalctl` |
| Application errors | `grep`, `tail`, `cat` |

---

## 18. Mini Project — Linux Incident Investigation

### Scenario

You are a junior DevOps engineer responsible for
investigating a reported application failure.

### Tasks

1. Record system information.
2. Examine CPU and memory utilization.
3. Check filesystem capacity.
4. Inspect running processes.
5. Check listening network ports.
6. Analyse a sample application log.
7. Identify possible causes.
8. Reproduce one issue in a practice environment.
9. Resolve the reproduced issue.
10. Prepare an incident report.

### Incident Report Template

| Field | Details |
| --- | --- |
| Incident ID | INC-001 |
| Date and Time | Student to complete |
| Reported Problem | Student to complete |
| Environment | Development or practice |
| Symptoms | Student to complete |
| Diagnostic Commands | Student to complete |
| Evidence Collected | Student to complete |
| Root Cause | Student to complete |
| Resolution | Student to complete |
| Verification | Student to complete |
| Preventive Actions | Student to complete |

---

## 19. Troubleshooting Best Practices

- Never make unnecessary production changes.
- Avoid executing unfamiliar commands.
- Collect logs before restarting services.
- Verify user identity and permissions.
- Back up configurations before modifying them.
- Avoid forcefully terminating processes by default.
- Change one variable at a time.
- Maintain proper incident documentation.
- Verify application health after resolving an issue.
- Follow organizational change management policies.

---

## 20. Student Completion Checklist

- [ ] Diagnosed a missing command.
- [ ] Resolved a permission error.
- [ ] Investigated missing files.
- [ ] Understood disk capacity problems.
- [ ] Examined CPU and memory utilization.
- [ ] Reproduced and resolved a port conflict.
- [ ] Investigated running processes.
- [ ] Understood network diagnostics.
- [ ] Diagnosed a shell script failure.
- [ ] Analysed application logs.
- [ ] Prepared a sample incident report.

---

## 21. Summary

Linux troubleshooting requires a structured approach,
careful investigation and evidence-based decisions.

A successful DevOps engineer does not simply memorize
commands. They understand what each command reveals
about the system and how to use that information to
resolve problems safely.

## Next Step

Continue with [Assignment](assignment.md).
