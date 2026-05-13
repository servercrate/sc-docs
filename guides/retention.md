# Restic Retention Policies

## Recommended for daily backups

    restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 12 --keep-yearly 5 --prune

This keeps last 7 daily, 4 weekly, 12 monthly, 5 yearly snapshots.

## ServerCrate plan retention windows

| Plan | Max retention |
|------|--------------|
| Free | 7 days |
| Starter | 30 days |
| Standard | 60 days |
| Pro | 90 days |

Snapshots older than your plan window are auto-removed at the start of each billing cycle.
