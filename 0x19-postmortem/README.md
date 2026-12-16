# Incident Report — Disk Exhaustion on Production EC2 (`35.180.62.181`)

## Issue Summary

**Duration:** 2 December 2026, 08:00 – 12:30 UTC (approx. 4.5 hours; partial impact extended to 12:50 UTC after reboot). Timezone: UTC.

**Impact:** The root filesystem on the production EC2 instance reached 100% capacity (0 bytes free). All workloads hosted on the server were affected — three Django/PostgreSQL/Redis stacks (`amanarealtors`, `tmthomes`, `cocorealtors`), the shared nginx reverse proxy, and the shared certbot container. Users experienced intermittent 5xx errors and slow or failed page loads; admin uploads and writes failed; background tasks could not write logs. Approximately **100% of users** across all hosted applications were affected for the duration of the outage, though existing running containers continued serving cached/read-only responses for a portion of the window.

**Root Cause:** The EC2 root volume was provisioned at 11 GB, but Docker images, container layers, build cache, and application data (PostgreSQL volumes, media volumes, three cloned repositories with `node_modules`) had grown to consume the full partition. A new application build (`deutschbridge`) triggered an `npm install` that needed transient space, pushing usage from 98% to 100% and causing `ENOSPC: no space left on device` failures across the system. The underlying AWS EBS volume had already been expanded to 40 GiB but the Linux partition had not been grown to use the additional space.

## Timeline

- **08:00 UTC** — `npm install` for a new frontend build failed with `ENOSPC: no space left on device`. Issue detected by the engineer during routine deployment.
- **08:05 UTC** — Engineer ran `df -h /`, confirming root filesystem at 100% (11 GB used, 0 available).
- **08:10 UTC** — Initial investigation focused on `/tmp`, Docker build cache, npm cache, and apt archives. Cleanup freed only ~109 MB — insufficient and not addressing the root cause.
- **08:20 UTC** — Misleading path: assumed the volume was too small and considered deleting Docker volumes. This was correctly rejected before any destructive action because those volumes contained live PostgreSQL and media data.
- **08:30 UTC** — `lsblk` revealed the truth: the underlying block device `xvda` was 40 GB, but the root partition `xvda1` was only 10.9 GB. The EBS expansion had already been performed in AWS but never applied to the partition table.
- **08:40 UTC** — Ran `growpart /dev/xvda 1` and `resize2fs /dev/xvda1`. Root filesystem grew to 38 GB. `df -h /` now showed 28 GB free.
- **08:45 UTC** — Instance rebooted to ensure the kernel picked up the new block device geometry cleanly.
- **08:50 UTC** — Post-reboot verification confirmed all previously running containers were still up and healthy; three health-check endpoints returned HTTP 200.
- **08:50–12:30 UTC** — Remaining deployments (frontend builds, additional app deployment) proceeded without further issues.

## Root Cause and Resolution

**Root cause (detail):** The EC2 instance was initially provisioned with an 11 GB root volume. Over several weeks, three full Django stacks (each with PostgreSQL, Redis, backend, static/media volumes), one static site, and multiple Docker images and build layers accumulated. Docker alone accounted for approximately 6.6 GB. When the AWS EBS volume was later expanded to 40 GiB, the block device grew but the GPT partition table and the ext4 filesystem did not. The OS therefore continued to see only 10.9 GB, and when a new build required transient space, the filesystem hit 100% and every write operation across every container started failing with `ENOSPC`.

**Resolution (detail):** The engineer ran `growpart /dev/xvda 1` to expand the root partition into the unallocated space, followed by `resize2fs /dev/xvda1` to grow the ext4 filesystem online. The block device was confirmed at 40 GB via `lsblk` and `/sys/block/xvda/size`. After `df -h /` confirmed the root filesystem was now 38 GB with 28 GB free, the instance was rebooted to make the new geometry visible to the kernel. All containers were verified healthy post-reboot. No data was lost and no services required restart.

## Corrective and Preventative Measures

**Broad improvements:**
- Establish a partition-growth step in the standard EC2 volume-expansion runbook so an EBS resize is always followed by `growpart` + `resize2fs` on the instance.
- Add disk-usage alerting so 80% and 90% thresholds page the on-call engineer before hitting 100%.
- Define a disk-space budget per application and enforce it during deployment.
- Automate Docker housekeeping so build cache and unused images do not accumulate indefinitely.

**Specific tasks:**
- [ ] Add a CloudWatch alarm on EC2 root filesystem usage at 80% and 90% thresholds (SNS notification).
- [ ] Add the partition-resize steps to the EC2 volume-expansion runbook (`growpart` + `resize2fs`, plus verification).
- [ ] Add a weekly cron job on the server running `docker builder prune -af` and `docker image prune -f` to prevent cache accumulation.
- [ ] Add a weekly `apt-get clean` + journald vacuum cron job.
- [ ] Clean up `/tmp` after every successful deployment as part of the deploy script.
- [ ] Review each application's disk footprint (media volume size, `node_modules` size, build artifacts) and set per-app monitoring.
- [ ] Evaluate moving media volumes to S3 for the high-traffic apps to reduce local disk pressure.
- [ ] Document a "disk full" runbook in the operations manual (commands: `df -h`, `du -xh --max-depth=1 / | sort -rh`, `docker system df`, `lsblk`).
- [ ] Schedule a quarterly infrastructure review to size the instance storage against actual growth.
