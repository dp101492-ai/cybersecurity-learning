
# Lesson 10 — Linux System Services and Startup

## Overview

This lesson covers Linux system services, service management, startup configuration and system logs.

The practical exercises were performed in an Ubuntu virtual machine running in Oracle VirtualBox.

## Learning Objectives

- Understand Linux system services.
- Learn how systemd works.
- Manage services using systemctl.
- Check service status.
- Start, stop and restart services.
- Configure automatic service startup.
- List running services.
- Inspect service configuration.
- Identify processes associated with services.
- Read system logs using journalctl.

## Commands Learned

### 1. systemctl status

Displays the status of a service.

    systemctl status cron

### 2. systemctl start

Starts a service.

    sudo systemctl start cron

### 3. systemctl stop

Stops a service.

    sudo systemctl stop cron

### 4. systemctl restart

Restarts a service.

    sudo systemctl restart cron

### 5. systemctl enable

Enables automatic startup of a service.

    sudo systemctl enable cron

### 6. systemctl disable

Disables automatic startup of a service.

    sudo systemctl disable cron

### 7. systemctl is-enabled

Checks whether automatic startup is enabled.

    systemctl is-enabled cron

### 8. systemctl is-active

Checks whether a service is currently active.

    systemctl is-active cron

### 9. systemctl list-units

Lists loaded service units.

    systemctl list-units --type=service

### 10. systemctl list-unit-files

Lists available service unit files and their startup states.

    systemctl list-unit-files --type=service

### 11. systemctl show

Displays detailed properties of a service.

    systemctl show cron -p Description -p ActiveState -p SubState -p UnitFileState

### 12. systemctl cat

Displays the service configuration.

    systemctl cat cron

### 13. ps aux

Displays running processes.

    ps aux | grep '[c]ron'

### 14. journalctl

Displays system logs.

    journalctl -u cron

### 15. journalctl -n

Displays the latest log entries.

    journalctl -u cron -n 10

### 16. journalctl --since

Displays logs from a specified time.

    journalctl -u cron --since today

### 17. journalctl -p

Filters log messages by priority.

    journalctl -u cron -p err

## Important Concepts

### System Services

Services are background programs that perform tasks required by the operating system.

### systemd

systemd is the system and service manager used by Ubuntu.

### systemctl

A command-line tool used to manage systemd units and services.

### Automatic Startup

Services can be configured to start automatically when the operating system boots.

### Processes and PID

A process is a running instance of a program.

PID is the unique process identifier.

### journalctl

A tool for reading logs collected by systemd-journald.

## Practical Exercises

The following tasks were completed:

- Checked the status of system services.
- Restarted the cron service.
- Checked automatic startup configuration.
- Listed running services.
- Searched for network-related services.
- Inspected service properties.
- Viewed service configuration.
- Identified the cron process and its PID.
- Examined system logs.
- Filtered log entries by time and priority.

## Security Relevance

Understanding system services is important for cybersecurity because it helps administrators:

- Identify unnecessary running services.
- Investigate unfamiliar services.
- Monitor background processes.
- Check automatic startup configuration.
- Investigate service failures.
- Analyze system logs.
- Reduce unnecessary attack surface.

## Environment

- Operating System: Ubuntu Linux
- Virtualization: Oracle VirtualBox
- Shell: Bash
- Service Manager: systemd

## Status

Completed.
