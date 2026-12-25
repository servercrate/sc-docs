# Getting started with a ServerCrate vault

A vault is a private Restic repository reached over HTTPS (Restic's REST protocol, not SFTP).

## 1. Sign up

Create an account at https://portal.servercrate.net/register. The Free plan has 10 GB and needs no card.

## 2. Fastest way on Linux

The [Vault page](https://portal.servercrate.net/vault) shows one line with your vault filled in. It installs restic, creates your encryption password on your machine, takes a first snapshot and schedules a daily backup:

    curl -fsSL https://servercrate.net/install.sh | sudo sh -s -- --repo "rest:https://vaultuser:YOUR_TOKEN@a1b2c3d4.vault.servercrate.net/"

The password is saved in `/etc/servercrate/backup.env` and never reaches us. Store a copy somewhere safe. The rest of this page does the same by hand.

## 3. By hand

Install Restic: https://restic.readthedocs.io/en/stable/020_installation.html

On the Vault page, open "Set it up by hand or with the desktop app" for your vault address and token. Then:

    export RESTIC_REPOSITORY='rest:https://vaultuser:YOUR_TOKEN@a1b2c3d4.vault.servercrate.net/'
    export RESTIC_PASSWORD='YOUR_ENCRYPTION_PASSWORD'
    restic init
    restic backup ~/
    restic snapshots

The **token** signs you in to the vault. **RESTIC_PASSWORD** is a different secret that you choose: it is the only key to your data and we never see it.

## 4. Schedule it

Follow the [systemd timer guide](https://servercrate.net/restic-systemd-timer/) or use the units in [sc-setup-examples](https://github.com/servercrate/sc-setup-examples).

Something not working? See "If something goes wrong" on https://servercrate.net/setup/.
