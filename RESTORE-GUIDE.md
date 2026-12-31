# Restore a file or folder

Use this when you need to download **one file** or **one folder** from the latest encrypted ObsidianVault backup.

## Steps

1. Open the [Encrypted ObsidianVault backup workflow](../../actions/workflows/backup.yml).
2. Click **Run workflow**.
3. Leave **Initialize repository** and **Verify full restore** unchecked.
4. In **Restore selected file/folder path**, enter the path from the vault root (examples below).
5. Click **Run workflow** and wait for the run to finish successfully.
6. Open that run's page. Under **Artifacts**, download `obsidian-selected-restore-<run-id>`.
7. Extract the downloaded ZIP. Inside it, extract `selected-restore.tar.gz`. Your requested file/folder is inside the resulting `<path>` folder.
8. Check the restored contents, then copy only what you need into your live vault.

## What path should I enter?

Enter the path relative to the vault root. Do not start it with `/`.

| What you need | Enter this path |
|---|---|
| One file | `pt-wiki/README.md` |
| One folder | `pt-wiki/Others` |
| One HTML file | `rksb/tradelab-hub.html` |

Replace these examples with the actual path you need. The path is case-sensitive.

## Important

- This is a **restore/download only** operation. It does not create a backup, delete snapshots, change retention, or overwrite your live vault.
- The restore comes from the **latest available snapshot**, not necessarily the latest edit on your computer.
- The artifact is kept for **7 days**. Download it before it expires.
- If the run fails, check the **Restore selected file or folder** step. A wrong or missing path will fail; correct the path and run again.
- Review extracted files before copying them into your live vault. Treat downloaded HTML files as active content; do not open them unless you trust and have reviewed their source.

For the full backup design and setup, see the [README](README.md).
