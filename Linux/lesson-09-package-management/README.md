# Lesson 09 — Linux Package Management

## Overview

This lesson covers package management in Ubuntu Linux using the APT package manager.

The exercises were performed in an Ubuntu virtual machine running in Oracle VirtualBox.

## Learning Objectives

- Understand Linux packages.
- Learn how to use the APT package manager.
- Update package lists.
- Upgrade installed software.
- Search for available packages.
- Install software.
- Remove installed packages.
- Inspect package information.
- Manage unnecessary dependencies.

## Commands Learned

### 1. sudo apt update

Updates the list of available packages from software repositories.

    sudo apt update

### 2. sudo apt upgrade

Upgrades installed packages to newer available versions.

    sudo apt upgrade

### 3. apt search

Searches for available packages.

    apt search htop

### 4. sudo apt install

Installs a software package.

    sudo apt install tree

### 5. apt list --installed

Displays installed packages.

    apt list --installed

### 6. grep

Filters command output to find specific information.

    apt list --installed | grep htop

### 7. sudo apt remove

Removes an installed package.

    sudo apt remove tree

### 8. sudo apt purge

Removes a package and its system configuration files.

    sudo apt purge tree

### 9. apt show

Displays detailed information about a package.

    apt show curl

### 10. sudo apt autoremove

Removes automatically installed packages that are no longer required.

    sudo apt autoremove

### 11. tree

Displays directory structures in a tree format.

    tree ~/Cybersecurity

### 12. tree --version

Displays the installed version of tree.

    tree --version

## Important Concepts

### APT Package Manager

APT is the package management system used in Ubuntu and other Debian-based Linux distributions.

It allows users to install, update, upgrade and remove software.

### Linux Packages

A package contains software files and information required for installation.

### Software Repositories

Repositories are servers that provide software packages for Linux distributions.

### Package Dependencies

Dependencies are additional packages required by other software to function correctly.

### Difference Between remove and purge

- remove — removes the package but generally keeps system configuration files.
- purge — removes the package and its system configuration files.

## Practical Exercises

The following tasks were completed in an Ubuntu virtual machine:

- Updated the package list.
- Searched for available software packages.
- Installed the tree utility.
- Displayed the directory structure.
- Checked installed packages.
- Searched for specific installed packages.
- Viewed detailed information about nano.
- Checked unnecessary dependencies.

## Security Relevance

Package management is important for cybersecurity because it helps with:

- Keeping software updated.
- Installing required security tools.
- Removing unnecessary software.
- Managing software dependencies.
- Maintaining system security.
- Reducing the number of unnecessary installed programs.

## Environment

- Operating System: Ubuntu Linux
- Virtualization: Oracle VirtualBox
- Shell: Bash
- Package Manager: APT

## Status

Completed.
