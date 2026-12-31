# Restore a file or folder from a chosen backup date

Use this guide to choose **any currently retained snapshot**, then download one file or folder from that snapshot. The operation does not overwrite your live vault.

> **Credential reference:** If you need to recover or reconfigure backup credentials, open Bitwarden → Secure Note **ObsidianVault Backup System**. The [README credentials section](README.md#credentials-where-to-find-them) explains each entry and when it is needed. Never put credential values in this guide or repository.

## Step 1 — List available backup snapshots

1. Open the [Encrypted ObsidianVault backup workflow](../../actions/workflows/backup.yml).
2. Click **Run workflow**.
3. Check **List all currently retained backup snapshots**.
4. Leave **Initialize repository**, **Verify full restore**, **Snapshot ID**, and **Restore selected file/folder path** unchanged/blank.
5. Click **Run workflow** and wait for it to finish successfully.
6. Open the completed run's **Summary**. The table lists every snapshot still retained by Restic, newest first, with:
   - Backup date/time in IST
   - Approximate age
   - Full Snapshot ID
   - Host and backed-up paths
7. Copy the full Snapshot ID for the date/version you want.

**Important:** The list contains snapshots that still exist under the retention policy. A snapshot already removed by retention/pruning cannot be restored.

## Step 2 — Restore a file or folder from that snapshot

1. Open **Run workflow** again.
2. Leave **List all currently retained backup snapshots**, **Initialize repository**, and **Verify full restore** unchecked.
3. Paste the copied full ID into **Snapshot ID**.
4. In **Restore selected file/folder path**, enter the exact path relative to the vault root (examples below). Do not start it with `/`.
5. Click **Run workflow** and wait for the run to finish successfully.
6. Open that run's page. Under **Artifacts**, download `obsidian-selected-restore-<run-id>`.
7. Extract the downloaded ZIP. Inside it, extract `selected-restore.tar.gz`. Your requested file/folder is inside the resulting path folder.
8. Check the restored contents, then copy only what you need into your live vault.

If you leave **Snapshot ID** blank, the workflow uses the latest snapshot. For an older version, always paste the ID from Step 1.

## What path should I enter?

| What you need | Enter this path |
|---|---|
| One file | `pt-wiki/README.md` |
| One folder | `pt-wiki/Others` |
| One HTML file | `rksb/tradelab-hub.html` |

**For a file, enter its complete filename including the extension** (for example, `.md`, `.html`, or `.png`). Do not remove the extension. For a folder, enter the folder path only; no extension is needed.

Paths are case-sensitive and must match the names stored in the selected snapshot exactly.

## Important

- This is a **restore/download only** operation. It does not create a backup, delete snapshots, change retention, or overwrite your live vault.
- The snapshot date is the backup time, not necessarily the file's last-edit time. The restored file is the version captured in that snapshot.
- The artifact is kept for **7 days**. Download it before it expires.
- If the run fails, check the **Restore selected file or folder** step. A wrong, incomplete, or missing path—or a Snapshot ID that is not in the repository—will fail.
- Review extracted files before copying them into your live vault. Treat downloaded HTML files as active content; do not open them unless you trust and have reviewed their source.

For the full backup design and setup, see the [README](README.md).
