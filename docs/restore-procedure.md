# Restore procedure

[Return to project overview](../README.md) · [Backup procedure](backup-procedure.md)

## Objective

Restore the previously backed-up sample files into a separate directory and validate the recovered data using content comparison and SHA-256 checksums.

## Prerequisites

Complete the backup procedure first. Keep the backup directory and checksum manifest unchanged.

Use the same Bash session. If a new session is necessary, set `LAB_DIR` to the actual absolute directory path recorded during the backup exercise.

```bash
# Replace this example with your recorded path if using a new session:
# LAB_DIR="/home/your-user/linux-backup-lab.ABC123"

printf 'Lab directory: %s\n' "$LAB_DIR"
test -n "$LAB_DIR" &&
test -d "$LAB_DIR/backup" &&
test -f "$LAB_DIR/checksums.sha256" &&
echo "Backup files and manifest are available."
```

Continue only if the directory and manifest are available. Verify the path before running the restore commands.

## 1. Create a separate restore destination

```bash
RESTORE_DIR=$(mktemp -d "$LAB_DIR/restored.XXXXXX")
printf 'Restore destination: %s\n' "$RESTORE_DIR"
```

The restore location is intentionally separate from the source and backup. No original files need to be deleted or overwritten.

## 2. Preview the restoration

```bash
rsync -anv --itemize-changes "$LAB_DIR/backup/" "$RESTORE_DIR/"
```

Review the planned file transfer before proceeding.

## 3. Restore the files

```bash
rsync -av --itemize-changes "$LAB_DIR/backup/" "$RESTORE_DIR/"
ls -l "$RESTORE_DIR"
```

Expected result: all three backed-up sample files are present in the restore destination.

## 4. Validate the restoration

Compare the restored files to the backup:

```bash
diff -r "$LAB_DIR/backup" "$RESTORE_DIR" && echo "Restored content matches backup."
```

Check the restored files against the original checksum manifest:

```bash
(
  cd "$RESTORE_DIR" &&
  sha256sum -c "$LAB_DIR/checksums.sha256"
)
```

Expected result: no content differences and an `OK` result for all three sample files.

A matching checksum verifies file content against the recorded manifest. It does not by itself establish that all application dependencies, permissions or disaster-recovery requirements have been restored.

## Evidence index

| Evidence | Description |
| --- | --- |
| 01-restore-preview | Planned file transfer |
| 02-restored-files | Recovered files in the separate destination |
| 03-restore-validation | Directory comparison and checksum verification |

Capture actual execution results and redact unnecessary personal or system identifiers before publishing.

## Validation status

Procedure prepared; execution and evidence are to be recorded by the contributors. A successful recovery exercise requires observing and documenting the validation results, not merely running the copy command.
