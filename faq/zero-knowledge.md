# What does "zero-knowledge" mean at ServerCrate?

We cannot read the backups in your Restic vault. This page is about Restic vaults; Proxmox and Borg backups are encrypted on your side when you turn their client-side encryption on, and S3 objects are readable by us unless you encrypt them before upload.

## What we can see
- Your account email and billing info
- Your vault's storage usage in bytes
- Encrypted blobs arriving over HTTPS, when they arrive, and the IP address they come from
- How many snapshots there are and when each was made
- The user name and host name Restic writes, unencrypted, in its key file when you create the repository or add a password

## What we cannot see
- File names, paths, or contents inside snapshots
- What is inside a snapshot record: paths, tags, host and user name (Restic encrypts these)
- Your Restic encryption password
- Anything that would let us decrypt your data

## Mechanism
Restic encrypts every block client-side with AES-256-CTR + Poly1305 MAC, key derived from your password via scrypt. We store the ciphertext, reached over HTTPS. We have no decryption capability.

## Support consequence
We cannot recover lost Restic encryption passwords. There is no reset path. If you lose your password, your backups become unrecoverable. Use a password manager.
