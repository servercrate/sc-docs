# ServerCrate and rsync.net

Checked December 24, 2026. The current comparison is at https://servercrate.net/rsync-net-alternative/.

| | ServerCrate | rsync.net |
|---|---|---|
| Access | Restic REST over HTTPS; Borg over SSH | SSH, SFTP, rsync |
| Tools | Restic vaults and Borg repositories | Restic, Borg, rclone, rsync, plain SSH |
| Storage | ZFS | ZFS |
| Storage snapshots | Daily, kept 14 days | 7 daily on standard accounts; none on discounted Borg and Restic accounts |
| 1 TB, yearly | $90, or $9 a month | $120 on a discounted Borg or Restic account |
| Egress charges | None | None |
| Free plan | 10 GB Restic vault | None |

**Pick ServerCrate if** you want a Restic endpoint with a portal, a free tier, or flat monthly pricing.

**Pick rsync.net if** you want a general Unix storage account, more than one region, or two decades of track record. Between 250 and 750 GB it also costs less.
