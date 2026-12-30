# Lesson 08 — Linux Archives and Compression

## Overview

This lesson covers archive creation, file compression and extraction in Linux.

The exercises were performed in an Ubuntu virtual machine running in Oracle VirtualBox.

## Learning Objectives

- Understand the purpose of file archives.
- Create TAR archives.
- Inspect archive contents.
- Extract files from TAR archives.
- Create compressed TAR.GZ archives.
- Work with ZIP archives.
- Extract ZIP archives into a selected directory.

## Commands Learned

### 1. tar -cvf

Creates a TAR archive from a directory.

    tar -cvf backup.tar Archives/

Options:

- -c — Create a new archive.
- -v — Display the files being processed.
- -f — Specify the archive filename.

### 2. tar -tvf

Displays the contents of a TAR archive without extracting it.

    tar -tvf backup.tar

Options:

- -t — List archive contents.
- -v — Display detailed information.
- -f — Specify the archive filename.

### 3. tar -xvf

Extracts files from a TAR archive.

    tar -xvf backup.tar

Options:

- -x — Extract files.
- -v — Display the extraction process.
- -f — Specify the archive filename.

### 4. tar -czvf

Creates a compressed TAR.GZ archive.

    tar -czvf backup.tar.gz Archives/

Options:

- -c — Create an archive.
- -z — Compress using gzip.
- -v — Display the process.
- -f — Specify the archive filename.

### 5. tar -tzvf

Displays the contents of a compressed TAR.GZ archive.

    tar -tzvf backup.tar.gz

### 6. tar -xzvf

Extracts files from a compressed TAR.GZ archive.

    tar -xzvf backup.tar.gz

### 7. zip -r

Creates a ZIP archive containing a directory and its contents.

    zip -r backup.zip Archives/

Options:

- -r — Include directories and their contents recursively.

### 8. unzip -l

Displays the contents of a ZIP archive without extracting it.

    unzip -l backup.zip

### 9. unzip -d

Extracts a ZIP archive into a specified directory.

    unzip backup.zip -d extracted_zip

Options:

- -d — Specify the destination directory.

### 10. ls -lh

Displays file information, including file sizes in a human-readable format.

    ls -lh backup.tar backup.tar.gz

### 11. ls -R

Displays directory contents recursively.

    ls -R extracted_zip

## Important Concepts

### TAR Archives

A TAR archive combines multiple files and directories into one archive.

The TAR format does not compress files by itself.

### GZIP Compression

GZIP compresses data to reduce file size.

The .tar.gz format combines TAR archiving with GZIP compression.

### ZIP Archives

ZIP is a widely used archive format supported by Linux and Windows.

It can store multiple files and directories in one archive.

### Archive vs Compression

Archiving combines multiple files into one package.

Compression reduces the amount of storage space required.

These are related but different operations.

## Practical Exercises

The following tasks were completed in an Ubuntu virtual machine:

- Created a directory for archive practice.
- Created sample text files.
- Created a TAR archive.
- Inspected the contents of the TAR archive.
- Extracted files from a TAR archive.
- Created a compressed TAR.GZ archive.
- Inspected the contents of a TAR.GZ archive.
- Extracted files from a TAR.GZ archive.
- Created a ZIP archive.
- Inspected the contents of a ZIP archive.
- Extracted ZIP files into a separate directory.
- Checked archive files and directory contents.

## Security Relevance

Archive management is useful in cybersecurity and Linux administration.

It helps with:

- Creating backups.
- Storing important files.
- Transferring collections of files.
- Compressing data.
- Managing backup copies.
- Inspecting archived files.

Archives from untrusted sources should be inspected before extraction.

## Environment

- Operating System: Ubuntu Linux
- Virtualization: Oracle VirtualBox
- Shell: Bash

## Status

Completed.
