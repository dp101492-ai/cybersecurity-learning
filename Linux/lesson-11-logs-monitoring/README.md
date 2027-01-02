
# Lesson 11 — Linux Logs and System Monitoring

## Overview

In this lesson, I learned how to inspect Linux system logs, search for important events, monitor system resources, and examine running processes.

Log analysis and system monitoring are important skills for Linux administration and cybersecurity.

## Learning Objectives

- Understand where Linux system logs are stored.
- Read and search log files.
- Find messages containing errors, warnings, and failed events.
- Monitor CPU, memory, and disk usage.
- Inspect running processes.
- Check logged-in users and network listening ports.
- Use systemd journal to investigate system errors.

## 1. Linux Log Files

The `/var/log` directory contains many Linux system log files.

Commands practiced:

    ls -lah /var/log
    sudo less /var/log/syslog
    sudo journalctl -n 30

What I learned:

- `ls -lah` displays files with detailed information and human-readable sizes.
- `less` allows browsing files page by page.
- `journalctl` displays systemd journal messages.

Note: Some Ubuntu configurations may not have `/var/log/syslog`. In that case, `journalctl` can be used.

## 2. Searching Logs with grep

Commands practiced:

    sudo grep -i "error" /var/log/syslog
    sudo grep -i "warning" /var/log/syslog
    sudo grep -i "failed" /var/log/syslog
    sudo grep -ic "error" /var/log/syslog

What I learned:

- `grep` searches for matching text.
- `-i` makes the search case-insensitive.
- `-c` counts matching lines.
- Searching for `error`, `warning`, and `failed` helps identify events that may require investigation.

A matching line does not automatically mean a serious system failure. Log messages must be examined in context.

## 3. Viewing Recent Log Entries

Commands practiced:

    sudo tail -n 20 /var/log/syslog
    sudo tail -f /var/log/syslog
    sudo grep -i "error" /var/log/syslog | tail -n 10

What I learned:

- `tail -n 20` displays the last 20 lines.
- `tail -f` follows a log file as new entries appear.
- The pipe `|` sends output from one command to another.
- Combining `grep` and `tail` helps inspect recent matching entries.

## 4. Monitoring System Resources

Commands practiced:

    top
    free -h
    df -h
    du -sh ~/Cybersecurity
    du -h --max-depth=1 ~/Cybersecurity

What I learned:

- `top` displays running processes and system activity.
- `free -h` shows RAM usage in human-readable units.
- `df -h` displays disk space usage.
- `du -sh` displays the total size of a directory.
- `du -h --max-depth=1` displays the sizes of its immediate subdirectories.

## 5. Monitoring Processes

Commands practiced:

    ps aux
    ps aux --sort=-%cpu | head -n 10
    ps aux --sort=-%mem | head -n 10
    ps aux | grep '[c]ron'

What I learned:

- `ps aux` lists running processes.
- `--sort=-%cpu` sorts processes by CPU usage, highest first.
- `--sort=-%mem` sorts processes by memory usage, highest first.
- `head -n 10` displays the first 10 lines.
- `grep` helps find a particular process.

## 6. General System Checks

Commands practiced:

    who
    last -n 10
    ss -tuln
    sudo journalctl -p err -n 20
    systemctl list-units --type=service --state=running

What I learned:

- `who` shows currently logged-in users.
- `last -n 10` displays recent login history.
- `ss -tuln` lists listening TCP and UDP sockets.
- `journalctl -p err -n 20` displays recent journal messages with error priority and higher severity.
- `systemctl` lists currently running services.

## 7. Cybersecurity Relevance

Log analysis and system monitoring help identify:

- Repeated failed login attempts.
- Unexpected system errors.
- Unusual resource consumption.
- Suspicious or unexpected processes.
- Network services listening on the system.
- Events that may require further investigation.

These commands provide useful first steps when investigating a Linux system.

## Environment

- Operating System: Ubuntu Desktop
- Virtualization: Oracle VirtualBox
- Host Operating System: Windows
- Shell: Bash

## Lesson Status

**Completed**

I practiced Linux log inspection, text searching, real-time log monitoring, resource monitoring, process inspection, and basic system checks.
