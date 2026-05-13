# ServerCrate vs rsync.net

| Feature | ServerCrate | rsync.net |
|---------|-------------|-----------|
| Backend | Restic over SFTP | Generic SFTP/rsync/SSH |
| Encryption | Client-side (zero-knowledge) | Optional client-side |
| 100 GB price | $5/mo | ~$1.50/mo borg-special |
| 1 TB price | $29/mo | ~$15/mo borg-special |
| Compliance | None today | HIPAA, FINRA, GDPR addons |
| Snapshot UI | Customer portal | CLI via Borg/Restic |
| Bitcoin | Yes | No |

**Pick ServerCrate if:** you want a Restic-native portal experience and don't need compliance attestations.

**Pick rsync.net if:** you need HIPAA/FINRA-grade attestations, max-cheap storage, or already have rsync tooling.
