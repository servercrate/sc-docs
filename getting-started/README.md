# Getting Started with ServerCrate

## 1. Sign up
Create an account at https://portal.servercrate.net/register

## 2. Get your vault credentials
After signup verification, the portal shows your vault's:
- SFTP hostname (e.g. `vault-abc12345.servercrate.net`)
- SFTP port (e.g. `22150`)
- Restic token (revealed once - save it immediately)

## 3. Install Restic
See the official Restic install docs: https://restic.readthedocs.io/en/stable/020_installation.html

## 4. Initialize your repository

    export RESTIC_REPOSITORY="sftp:user@vault-abc12345.servercrate.net:/data/restic"
    export RESTIC_PASSWORD="your-encryption-password-NOT-the-vault-token"
    restic init

The **vault token** authenticates you to our SFTP server. The **RESTIC_PASSWORD** is your zero-knowledge encryption key - we never see it.

## 5. Run your first backup

    restic backup /home /etc

For automation, see `../guides/systemd-timer.md`.
