# ServerCrate vs BorgBase

| Feature | ServerCrate | BorgBase |
|---------|-------------|----------|
| Backend | Restic over SFTP | Borg over SSH |
| Encryption | Client-side (zero-knowledge) | Client-side (zero-knowledge) |
| 100 GB price | $5/mo | $4/mo |
| 500 GB price | $15/mo | $12/mo |
| Snapshot retention | Plan-tiered (7-90 days) | Configurable |
| Bitcoin payments | Yes (BTCPay) | No |
| Operator | Self-hosted, single founder | Self-hosted, small team |

**Pick ServerCrate if:** you already use Restic, want Bitcoin payment optional, value self-hosted operators with public infrastructure.

**Pick BorgBase if:** you already use Borg, need their specific append-only flags, or want a slightly larger team backing the operator.
