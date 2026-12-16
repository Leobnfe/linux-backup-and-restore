# Linux Backup and Restore

Technical documentation for a local Linux file backup, synchronization, restoration and integrity verification workflow using rsync.

## Overview

This project describes a controlled exercise in Linux system administration. It uses disposable sample files to demonstrate how to create a backup, synchronize new files and restore the backup into a separate directory without modifying the original data.

## Objectives

- Create a local file backup with rsync.
- Preview and synchronize incremental changes.
- Restore files into an isolated destination.
- Verify file contents and SHA-256 checksums.
- Document a repeatable backup and recovery procedure.

## Technologies and tools

| Tool | Purpose |
| --- | --- |
| Linux | Local administration environment |
| Bash | Command execution |
| rsync | File synchronization and restoration |
| diff | Directory content comparison |
| sha256sum | File integrity verification |

## Documentation

The repository is organized into the following documentation files:

| Path | Scope |
| --- | --- |
| `README.md` | Project overview and requirements |
| `docs/backup-procedure.md` | Backup configuration, synchronization and validation |
| `docs/restore-procedure.md` | Restore procedure and recovery validation |

## Requirements

- A Linux environment, such as Ubuntu or a Linux virtual machine.
- Access to a Bash terminal.
- rsync and standard Linux utilities, including diff and sha256sum.
- Sufficient local disk space for the sample files and backup copies.

The procedures use a temporary working directory within the current user's home directory and do not require administrator access after the required utilities are installed.

## Scope and limitations

This is a local practice environment, not a production backup solution. A copy on the same storage device does not protect against disk failure or loss of the host. Production backup plans should include independent storage, appropriate retention, access controls and regular restore validation.

The procedures describe intended actions and expected results. Execution records and screenshots should be added only after the workflow has been performed and verified.
