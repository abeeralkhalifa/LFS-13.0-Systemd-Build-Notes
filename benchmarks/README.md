# Benchmarks

> **Status: Initial measurements documented.** Two first-boot samples and one additional diagnostic sample are recorded. Controlled benchmarking and the remaining measurements are deferred to future work.

## Goals

These measurements describe the finished system as an engineering result:

1. How fast it boots.
2. How much disk it uses.
3. How much memory it uses at idle.

The Debian host is measured with the same commands, in the same VM settings, as a baseline.

## Test environment

| Item | Value |
|---|---|
| Hypervisor | VirtualBox 7.2.8r173730 |
| vCPUs / RAM given to the VM | 2 vCPUs / 4096 MB |
| Disk type | VDI — SATA/AHCI |
| LFS kernel | Linux 6.18.10 |
| Init | systemd 259.1 |
| Host baseline | Debian 13, kernel 6.12.90+deb13.1 (seen in build screenshots) |

Environment details were verified on 2026-12-16.
Earlier benchmark configurations were not independently reverified.

Environment rechecked on 2026-12-19: VirtualBox 7.2.8r173730, 2 vCPUs, 4096 MB RAM, legacy BIOS and NAT. Debian 13.8 was running Linux 6.12.121+deb13-amd64 and systemd 257.13. No new benchmark measurements were taken.

## Method

The target is the median of 5 cold boots, with the VM fully powered off between runs. Until 5 runs exist, each run is listed on its own.

### Boot time

```bash
systemd-analyze                     # firmware + loader + kernel + userspace
systemd-analyze blame | head -15    # slowest units
systemd-analyze critical-chain      # what is on the critical path
systemd-analyze plot > boot.svg     # timeline, committed as an artifact
```

### Disk footprint

```bash
df -h /
du -sh --exclude=/proc --exclude=/sys --exclude=/dev --exclude=/run /
du -sh /usr /usr/lib /usr/share
ls -lh /boot/vmlinuz-*
```

### Memory at idle

The system is measured 60 seconds after boot, with no user session open.

```bash
free -m
systemd-cgtop -n 1 -b
```

### Attack surface at idle

```bash
systemctl list-units --type=service --state=running --no-legend --no-pager | wc -l
ss -tulpn
```

## Results

### Boot time (`systemd-analyze`)

| Run | Date | Kernel | Userspace | Total | `graphical.target` reached | Evidence |
|---|---|---|---|---|---|---|
| 1 | 2026-12-09 | 2.758 s | 9.089 s | 11.848 s | 9.088 s | Author-recorded screenshot (not linked in this repository) |
| 2 | 2026-12-09 | 3.096 s | 10.290 s | 13.386 s | 10.289 s | [recording](../media/first-boot/lfs-boot-to-poweroff.webm), [frame](../media/first-boot/05-systemd-analyze.png) |

Notes:

- Both runs are cold boots under VirtualBox. Neither includes firmware or GRUB time: with legacy BIOS boot, `systemd-analyze` only reports the kernel and userspace phases.
- Run 2 shows `systemd-journald` reporting that a journal file was "corrupted or uncleanly shut down, renaming and replacing it". That points to an unclean shutdown of the previous boot, and the recovery may have added time to the userspace phase.
- Boot dependency analysis using `systemd-analyze blame` and `critical-chain` was completed during the post-boot audit on 2026-12-17.


### Additional boot audit sample

| Measurement date | Kernel | Userspace | Total | graphical.target reached |
|---|---|---|---|---|
| 2026-12-17 | 2.321 s | 9.798 s | 12.120 s | 9.797 s |

This measurement was recorded during post-boot validation,
before the NSS configuration correction.

It is documented separately from the controlled five-run
cold-boot benchmark.

See [Post-Boot Validation](../docs/post-boot-validation.md)
for the detailed analysis and engineering findings.

### Everything else

| Metric | LFS 13.0-systemd | Debian host | Notes |
|---|---|---|---|
| Root filesystem used | Not measured | Not measured | |
| Kernel image size | Not measured | Not measured | |
| RAM used at idle | Not measured | Not measured | |
| Running services | Not measured | Not measured | |
| Listening sockets | Not measured | Not measured | |

Raw outputs go in `benchmarks/results/<date>/`.

### Post-boot diagnostic screenshots

- [Boot performance analysis](../screenshots/post-boot-validation/post-boot-performance-analysis-20261217.jpeg)
- [Critical boot chain](../screenshots/post-boot-validation/post-boot-critical-chain-swap-dependency-20261217.png)

These screenshots document the diagnostic measurement from
2026-12-17, separately from the controlled cold-boot benchmark.
