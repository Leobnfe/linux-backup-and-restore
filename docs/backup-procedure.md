# Backup procedure

[Return to project overview](../README.md)

## Objective

Create a local backup of sample files using rsync, synchronize an additional file and verify that the backup matches the source.

## Prerequisites

Use a Linux machine or virtual machine with Bash and rsync installed. All files in this exercise are disposable samples, not existing user documents.

Check the required commands:

```bash
command -v rsync
command -v sha256sum
command -v diff
```

If any command is unavailable, install the appropriate package for your Linux distribution before continuing.

## 1. Create an isolated working directory

Run all commands in the same Bash session and keep the value of `LAB_DIR` for the restore procedure. Stop if directory creation fails.

```bash
LAB_DIR=$(mktemp -d "$HOME/linux-backup-lab.XXXXXX")
printf 'Lab directory: %s\n' "$LAB_DIR"
mkdir "$LAB_DIR/source" "$LAB_DIR/backup"
```

Create sample data in the source directory:

```bash
printf 'Example application settings\n' > "$LAB_DIR/source/settings.txt"
printf 'Example backup test record\n' > "$LAB_DIR/source/notes.txt"
ls -l "$LAB_DIR/source"
```

## 2. Preview the backup

```bash
rsync -anv --itemize-changes "$LAB_DIR/source/" "$LAB_DIR/backup/"
```

The dry-run option previews the intended transfer without copying files.

## 3. Perform the backup

```bash
rsync -av --itemize-changes "$LAB_DIR/source/" "$LAB_DIR/backup/"
ls -l "$LAB_DIR/backup"
```

- `-a`: archive mode, including recursive copying and preservation of supported file attributes.
- `-v`: verbose output.
- `-n`: dry run, used in the preview.
- `--itemize-changes`: reports the changes rsync detects.

The trailing slash on `source/` copies the directory contents into the backup directory.

## 4. Synchronize a new file

Create another sample file, preview the change and synchronize the directories again.

```bash
printf 'New file added after the initial backup\n' > "$LAB_DIR/source/update.txt"
rsync -anv --itemize-changes "$LAB_DIR/source/" "$LAB_DIR/backup/"
rsync -av --itemize-changes "$LAB_DIR/source/" "$LAB_DIR/backup/"
```

Expected result: the new file is copied without requiring unchanged files to be transferred again.

## 5. Verify the backup

Compare the directory contents:

```bash
diff -r "$LAB_DIR/source" "$LAB_DIR/backup" && echo "Backup content matches source."
```

Create a checksum manifest for the three sample files and verify the backup against it:

```bash
(
  cd "$LAB_DIR/source" &&
  sha256sum ./settings.txt ./notes.txt ./update.txt
) > "$LAB_DIR/checksums.sha256"

(
  cd "$LAB_DIR/backup" &&
  sha256sum -c "$LAB_DIR/checksums.sha256"
)
```

Expected result: the directory comparison reports no content differences and each checksum reports `OK`.

Save the working directory path for the restore procedure:

```bash
printf '%s\n' "$LAB_DIR"
```

## Evidence index

Capture the following only after executing the corresponding step:

| Evidence | Description |
| --- | --- |
| 01-source-directory | Original sample files |
| 02-initial-backup | Successful rsync transfer |
| 03-incremental-sync | Synchronization of the new file |
| 04-backup-validation | Directory comparison and checksum verification |

Redact personal usernames, hostnames and unnecessary paths before publishing.

## Reference

[rsync manual](https://rsync.samba.org/ftp/rsync/rsync.1)

## Validation status

Procedure prepared; execution and evidence are to be recorded by the contributors. Preserve the backup directory and checksum manifest for the restore exercise.
