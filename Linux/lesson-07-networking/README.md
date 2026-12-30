# Lesson 07 — Linux Networking

## Overview

This lesson covers basic Linux networking commands and network diagnostics.

The exercises were performed in an Ubuntu virtual machine running in Oracle VirtualBox.

## Learning Objectives

- Understand network interfaces and IP addresses.
- Inspect network routing.
- Test network connectivity.
- Inspect listening network ports.
- Send HTTP requests.
- Identify the hostname of a Linux machine.
- Understand basic network diagnostics.

## Commands Learned

### 1. ip addr

Displays network interfaces and IP addresses.

    ip addr

### 2. ip -4 addr

Displays IPv4 addresses.

    ip -4 addr

### 3. ip route

Displays the routing table and default gateway.

    ip route

### 4. ping

Tests network connectivity.

    ping -c 4 ubuntu.com

Tests connectivity to an IP address:

    ping -c 4 1.1.1.1

### 5. ss

Displays network sockets and listening ports.

    ss -tuln

Options:

- -t — TCP sockets
- -u — UDP sockets
- -l — Listening sockets
- -n — Numeric addresses and ports

### 6. curl

Sends requests to web servers.

    curl https://example.com

Displays HTTP response headers:

    curl -I https://example.com

### 7. hostname

Displays the computer hostname.

    hostname

Displays assigned IP addresses:

    hostname -I

### 8. traceroute

Shows the network path to a destination.

    traceroute ubuntu.com

## Important Networking Concepts

### IP Address

An IP address identifies a device on a network.

### Default Gateway

A gateway forwards network traffic to other networks.

### Network Port

A port is a logical endpoint used by network services and applications.

Common ports:

| Port | Service |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |

### HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 301 | Redirect |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

## Practical Exercises

The following commands were practiced in an Ubuntu virtual machine:

- Inspecting network interfaces.
- Checking IPv4 addresses.
- Viewing the routing table.
- Testing network connectivity.
- Inspecting listening ports.
- Sending HTTP requests.
- Checking the hostname.

## Security Relevance

Network diagnostics are important for cybersecurity because they help to understand:

- Network configuration.
- Active network services.
- Listening ports.
- Connectivity problems.
- Communication with web servers.

## Environment

- Operating System: Ubuntu Linux
- Virtualization: Oracle VirtualBox
- Shell: Bash

## Status

Completed.
