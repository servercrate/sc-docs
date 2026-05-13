# What does "zero-knowledge" mean at ServerCrate?

We cannot read your backups. Period.

## What we can see
- Your account email and billing info
- Your vault's storage usage in bytes
- Encrypted blobs flowing through SFTP

## What we cannot see
- File names, paths, or contents inside snapshots
- Snapshot metadata (Restic encrypts this too)
- Your Restic encryption password
- Anything that would let us decrypt your data

## Mechanism
Restic encrypts every block client-side with AES-256-CTR + Poly1305 MAC, key derived from your password via scrypt. We host the ciphertext over SFTP. We have no decryption capability.

## Support consequence
We cannot recover lost Restic encryption passwords. There is no reset path. If you lose your password, your backups become unrecoverable. Use a password manager.
