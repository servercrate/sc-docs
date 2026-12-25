# Restic retention on ServerCrate vaults

The key on your servers is append-only: it can back up and restore, but it cannot delete. `restic forget --prune` therefore needs your separate **cleanup key**, used from one trusted machine and never from the hosts you back up.

    restic -r rest:https://maint:<maintenance-key>@<vault-id>-maint.vault.servercrate.net/ \
      forget --keep-daily 7 --keep-weekly 4 --keep-monthly 12 --prune

Add `--dry-run` first to see what would go. Restic groups snapshots by host and paths; add `--group-by host` when the list of paths changes between runs.

The full guide, with examples per host and tag: https://servercrate.net/restic-retention-policy/
