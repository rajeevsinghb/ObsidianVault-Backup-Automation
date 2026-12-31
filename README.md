# ObsidianVault encrypted Google Drive backup

This public repository contains automation only. Vault contents and credentials must never be committed here.

## Design

- Source: private `rajeevsinghb/ObsidianVault`, branch `main`.
- Runner: GitHub-hosted runner from this public repository.
- Encryption and snapshots: Restic.
- Google Drive transport: rclone Drive backend.
- Schedule: daily at 23:53 India Standard Time (18:23 UTC).
- Retention: 7 daily, 4 weekly, 12 monthly.
- Retention is run only after a successful backup and repository check.

The backup contains the checked-out vault files (excluding the checkout's local `.git` metadata) and a Git bundle containing the fetched refs/history.

## Credentials: where to find them

**Password-manager reference:** Bitwarden → Secure Note named **ObsidianVault Backup System**.

That note should contain the five values configured as GitHub Actions secrets:

| Bitwarden entry | Matching GitHub Actions secret | Used for |
|---|---|---|
| Private vault read token | `VAULT_READ_TOKEN` | Read/checkout the private ObsidianVault repository |
| Google OAuth client ID | `DRIVE_CLIENT_ID` | Google Drive OAuth authentication |
| Google OAuth client secret | `DRIVE_CLIENT_SECRET` | Google Drive OAuth authentication |
| Google OAuth refresh token | `DRIVE_REFRESH_TOKEN` | Renew Google Drive access |
| Restic encryption password | `RESTIC_PASSWORD` | Decrypt and restore encrypted backups |

**When needed:** Normally, GitHub Actions reads the configured secrets automatically. Open the Bitwarden note when rebuilding the setup, replacing an expired/revoked credential, configuring a new recovery environment, or manually accessing the Restic repository. The Restic password is essential: without the correct password, encrypted backup data cannot be decrypted.

Keep the Bitwarden note itself private. Never paste credential values into this repository, issues, workflow inputs, logs, or chat. GitHub Actions secrets and Bitwarden are separate: Bitwarden is the secure recovery reference; Actions secrets are what the workflow uses.

Also keep your GitHub and Google account recovery methods/2FA backup codes in your password manager, preferably as separate secure entries. Do not put those codes in this repository.

## Restore an individual file or folder

See the short [Restore Guide](RESTORE-GUIDE.md) for the step-by-step download and extraction instructions.

1. Open Actions -> Encrypted ObsidianVault backup -> Run workflow.
2. Leave `Initialize repository` and `Verify full restore` unchecked.
3. In `Restore selected file/folder path`, enter a path relative to the vault root, for example `Projects/Notes.md` or `Daily Notes`.
4. Run the workflow. It restores that path from the latest encrypted snapshot into an isolated runner directory and uploads a `.tar.gz` artifact.
5. Download the artifact from the completed run and extract it locally. Review the contents before copying anything into the live vault.

This operation does not overwrite the source vault, create a new backup, or change retention. The artifact is retained by GitHub for 7 days. Use a vault-relative path; absolute paths and parent-directory traversal are rejected. A missing path fails safely.

## Required Actions secrets

Set these in Settings -> Secrets and variables -> Actions:

| Secret | Purpose |
|---|---|
| `VAULT_READ_TOKEN` | Fine-grained GitHub PAT with read-only Contents access to `rajeevsinghb/ObsidianVault` only |
| `DRIVE_CLIENT_ID` | Google OAuth client ID |
| `DRIVE_CLIENT_SECRET` | Google OAuth client secret |
| `DRIVE_REFRESH_TOKEN` | Google OAuth refresh token |
| `RESTIC_PASSWORD` | Strong, unique Restic encryption password |

Never put secret values in repository files, issues, or chat. Store the Restic password in a separate password manager too; without it, encrypted backups cannot be restored.

## Google OAuth notes

Use an OAuth client configured for the Google OAuth Playground redirect URI and authorize the Drive API scope `https://www.googleapis.com/auth/drive.file`. Ensure the refresh token is issued using your own OAuth client credentials, not the Playground's default client. Store only the refresh token in Actions Secrets.

## First run

1. Add all five secrets.
2. Open Actions -> Encrypted ObsidianVault backup -> Run workflow.
3. Confirm the run succeeds before relying on the daily schedule.
4. Test restore to a separate temporary folder before considering setup complete.

## Security

- The workflow has no pull-request trigger.
- The source token is used only for checkout and has no write access.
- `persist-credentials: false` prevents checkout from persisting the token in Git config.
- Restic encrypts backup data before it is uploaded.
- The repository itself must remain free of vault files, tokens, OAuth JSON, and Restic passwords.
