
# Real-World Examples — Introduction to Linux

## 1. Introduction

Linux is widely used in software development, cloud
computing, server administration, automation,
containerization and DevOps engineering.

DevOps engineers use Linux commands every day to:

- Manage production servers.
- Deploy applications.
- Monitor system resources.
- Analyse application logs.
- Troubleshoot application failures.
- Automate repetitive tasks.
- Manage application files and configurations.
- Generate system reports.

This chapter demonstrates practical industry scenarios
using fundamental Linux commands.

!!! warning "Practice Environment"
    Perform these exercises in a dedicated Linux virtual
    machine or development environment. Do not modify
    production servers without authorization.

---

## 2. Scenario 01 — Joining a Company as a DevOps Engineer

### Business Situation

You have joined a software company as a DevOps engineer.
Your manager provides access to a Linux server.

Before deploying any application, you must understand
the server environment.

### Commands

```bash
whoami
hostname
pwd
uname -a
cat /etc/os-release
uptime
```

### Explanation

| Command | Industry Purpose |
| --- | --- |
| `whoami` | Identify the logged-in user |
| `hostname` | Identify the server |
| `pwd` | Identify the current directory |
| `uname -a` | Examine kernel information |
| `cat /etc/os-release` | Identify the Linux distribution |
| `uptime` | Check system uptime and load |

### Expected Outcome

You can identify the operating system, current user,
server hostname and kernel before making changes.

### Industry Application

This procedure is useful when working with cloud VMs,
development servers, production servers and newly
provisioned infrastructure.

---

## 3. Scenario 02 — Preparing an Application Deployment

### Business Situation

A development team has completed an application.
You must prepare a directory structure for deployment.

### Implementation

```bash
mkdir -p ~/devops-examples/application/{code,config,logs,backup}

cd ~/devops-examples/application

ls -la
```

Create sample application files:

```bash
echo "Application Version: 1.0.0" > code/app.txt

echo "PORT=8080" > config/app.conf

echo "Application deployment initialized" > logs/app.log
```

Verify the files:

```bash
find . -type f
```

### Expected Directory Structure

```text
application/
├── code/
│   └── app.txt
├── config/
│   └── app.conf
├── logs/
│   └── app.log
└── backup/
```

### Industry Application

Separating source code, configurations, logs and backups
improves maintainability and troubleshooting.

This is a simulated deployment structure. It does not
deploy or start a real application.

---

## 4. Scenario 03 — Checking Server Health

### Business Situation

Users report that the company application is running
slowly.

Before investigating the application code, you need to
check the server's basic health.

### Commands

```bash
uptime
free -h
df -h
top
```

Press `q` to exit the `top` command.

### Understanding the Results

| Resource | Command | What to Examine |
| --- | --- | --- |
| CPU and load | `uptime` | System load averages |
| Memory | `free -h` | Available memory |
| Disk | `df -h` | Filesystem utilization |
| Processes | `top` | CPU and memory consumption |

### Troubleshooting Approach

```mermaid
flowchart TD
    A[Application is slow] --> B[Check system load]
    B --> C[Check memory]
    C --> D[Check disk capacity]
    D --> E[Inspect processes]
    E --> F[Identify possible bottlenecks]
    F --> G[Investigate application and network]
```

### Industry Application

This is a common initial investigation during production
incidents.

High resource utilization alone does not prove the root
cause. Engineers must compare resource metrics with
application behaviour and historical baselines.

---

## 5. Scenario 04 — Analysing Application Errors

### Business Situation

Customers report that an application is not responding
correctly.

The DevOps engineer needs to analyse application logs.

### Create a Sample Log File

```bash
cd ~/devops-examples/application

cat > logs/app.log <<'EOF'
INFO Application started
INFO User login successful
WARNING Response time increased
ERROR Database connection failed
INFO Retrying connection
ERROR Request timed out
INFO Application recovered
EOF
```

### Read Complete Logs

```bash
cat logs/app.log
```

### Find Error Messages

```bash
grep "ERROR" logs/app.log
```

### Expected Output

```text
ERROR Database connection failed
ERROR Request timed out
```

### Count Errors

```bash
grep -c "ERROR" logs/app.log
```

Expected output:

```text
2
```

### Find Warnings

```bash
grep "WARNING" logs/app.log
```

### Read Recent Logs

```bash
tail -n 3 logs/app.log
```

### Monitor Logs Continuously

```bash
tail -f logs/app.log
```

Press `Ctrl + C` to stop monitoring.

### Industry Application

These commands are frequently used to investigate:

- Application failures.
- Database connectivity problems.
- API errors.
- Request timeouts.
- Deployment failures.

The sample errors demonstrate log analysis. They do not
establish the cause of a real production incident.

---

## 6. Scenario 05 — Backing Up Configuration Files

### Business Situation

You need to modify an application configuration file.
Before making any changes, you should preserve the
existing configuration.

### Create a Timestamped Backup

```bash
cd ~/devops-examples/application

cp config/app.conf \
"backup/app.conf.$(date +%Y%m%d-%H%M%S).bak"
```

### Verify the Backup

```bash
ls -l backup
```

### Review the Current Configuration

```bash
cat config/app.conf
```

### Modify the Sample Configuration

```bash
echo "PORT=9090" > config/app.conf
```

### Verify the Change

```bash
cat config/app.conf
```

### Industry Application

Configuration backups help engineers recover from
incorrect settings.

In production, configuration changes should also be
version-controlled, reviewed and validated before
deployment.

---

## 7. Scenario 06 — Investigating Disk Space Problems

### Business Situation

An application cannot save new files.

One possible cause is insufficient disk space.

### Check Filesystem Capacity

```bash
df -h
```

### Check Directory Sizes

```bash
du -sh ~/devops-examples/application/*
```

### Identify Larger Files in the Practice Directory

```bash
du -ah ~/devops-examples/application | sort -rh | head -n 10
```

### Find Log Files

```bash
find ~/devops-examples/application -type f -name "*.log"
```

### Industry Application

Disk-space investigations help identify:

- Large application logs.
- Old backups.
- Temporary files.
- Unnecessary build artifacts.

!!! warning
    Never delete unfamiliar files from production servers.
    Follow the organization's retention and cleanup
    policies.

---

## 8. Scenario 07 — Managing Application Permissions

### Business Situation

A configuration file should only be readable and
writable by its owner.

### Inspect Existing Permissions

```bash
cd ~/devops-examples/application

ls -l config/app.conf
```

### Restrict Permissions

```bash
chmod 600 config/app.conf
```

### Verify Permissions

```bash
ls -l config/app.conf
```

Expected permission:

```text
-rw-------
```

### Permission Explanation

| User Category | Permission |
| --- | --- |
| Owner | Read and write |
| Group | No access |
| Others | No access |

### Industry Application

Restrictive permissions can help protect application
configuration files and other sensitive files.

The correct permissions depend on which user account
runs the application. Always verify service access
before changing permissions in production.

---

## 9. Scenario 08 — Investigating Running Processes

### Business Situation

You need to determine whether a background process
is running.

### Start a Sample Background Process

```bash
sleep 300 &
demo_pid=$!
```

### Verify the Process

```bash
ps -p "$demo_pid" -o pid,ppid,user,comm
```

### Inspect System Processes

```bash
ps aux
```

### Stop the Sample Process

```bash
kill "$demo_pid"
```

### Verify the Result

```bash
ps -p "$demo_pid"
```

The sample process should no longer be running.

### Industry Application

Process management is used to:

- Investigate application failures.
- Identify resource-intensive processes.
- Manage background tasks.
- Validate application execution.

Production services should normally be managed through
their service manager or orchestration platform.

---

## 10. Scenario 09 — Generating a Server Health Report

### Business Situation

Your manager requests a basic server health report.

Collecting information manually every time is inefficient.
A DevOps engineer can automate this process.

### Create the Script Directory

```bash
mkdir -p ~/devops-examples/system-monitoring/{scripts,reports}

cd ~/devops-examples/system-monitoring
```

### Create the Shell Script

```bash
nano scripts/server-health.sh
```

Add the following code:

```bash
#!/bin/bash

echo "===================================="
echo "        SERVER HEALTH REPORT"
echo "===================================="

echo "Report Date: $(date)"
echo "Hostname: $(hostname)"
echo "Current User: $(whoami)"
echo "Kernel: $(uname -r)"

echo
echo "===== OPERATING SYSTEM ====="
cat /etc/os-release

echo
echo "===== SYSTEM UPTIME ====="
uptime

echo
echo "===== MEMORY USAGE ====="
free -h

echo
echo "===== DISK USAGE ====="
df -h

echo
echo "===== REPORT COMPLETED ====="
```

### Make the Script Executable

```bash
chmod +x scripts/server-health.sh
```

### Execute the Script

```bash
./scripts/server-health.sh
```

### Save the Report

```bash
./scripts/server-health.sh \
> "reports/health-$(date +%Y%m%d-%H%M%S).txt"
```

### Verify Reports

```bash
ls -lh reports
```

### Industry Application

This is a beginner-level example of infrastructure
monitoring automation.

Later chapters will introduce scheduled execution,
threshold-based alerts, centralized monitoring,
Prometheus and Grafana.

---

## 11. Scenario 10 — Comparing Configuration Changes

### Business Situation

An application stops responding after a configuration
change.

You need to identify what changed.

### Create Two Sample Configurations

```bash
cd ~/devops-examples/application

printf 'PORT=8080\nMODE=production\n' > config/old.conf

printf 'PORT=9090\nMODE=production\n' > config/new.conf
```

### Compare the Files

```bash
diff -u config/old.conf config/new.conf
```

### Expected Difference

```diff
-PORT=8080
+PORT=9090
 MODE=production
```

### Industry Application

Configuration comparisons are useful when investigating:

- Deployment failures.
- Incorrect application settings.
- Unexpected server behaviour.
- Environment differences.
- Configuration drift.

---

## 12. Mini Project — Linux Server Administration

### Project Objective

Simulate the responsibilities of a junior DevOps
engineer managing a Linux server.

### Project Requirements

1. Identify the Linux operating system.
2. Create an application directory structure.
3. Create sample application configurations.
4. Generate and analyse application logs.
5. Identify errors and warnings.
6. Back up configuration files.
7. Inspect disk and memory utilization.
8. Manage file permissions.
9. Investigate a background process.
10. Automate server health reporting.

### Project Architecture

```mermaid
flowchart TD
    A[DevOps Engineer] --> B[Linux Server]
    B --> C[Application Files]
    B --> D[Configuration Files]
    B --> E[Application Logs]
    B --> F[System Resources]
    D --> G[Configuration Backup]
    E --> H[Log Analysis]
    F --> I[Health Monitoring Script]
    I --> J[Health Report]
```

### Expected Deliverables

- Application directory structure.
- Sample configuration files.
- Application log file.
- Configuration backup.
- Executable health monitoring script.
- Generated server health report.
- README describing the implementation.
- Screenshots of successful execution.

---

## 13. Linux Commands in a DevOps Career

| Activity | Linux Commands |
| --- | --- |
| Server identification | `hostname`, `uname`, `whoami` |
| File management | `ls`, `cp`, `mv`, `mkdir` |
| Log analysis | `grep`, `tail`, `cat` |
| Disk monitoring | `df`, `du` |
| Memory monitoring | `free`, `top` |
| Process management | `ps`, `kill` |
| Permissions | `chmod`, `ls -l` |
| Configuration comparison | `diff` |
| Automation | `bash`, `date`, redirection |

---

## 14. Student Completion Checklist

- [ ] Identified a Linux server environment.
- [ ] Prepared an application directory.
- [ ] Investigated system resources.
- [ ] Analysed application logs.
- [ ] Created configuration backups.
- [ ] Investigated disk usage.
- [ ] Configured file permissions.
- [ ] Managed a sample background process.
- [ ] Created an automated health report.
- [ ] Completed the Linux administration mini project.

---

## 15. Summary

Linux commands are essential tools for DevOps engineers.

The commands introduced in this chapter support real
engineering activities such as deployment preparation,
monitoring, troubleshooting, configuration management
and automation.

As we progress through the Linux curriculum, we will
develop more advanced and production-oriented projects.

## Next Step

Continue with [Troubleshooting](troubleshooting.md).
