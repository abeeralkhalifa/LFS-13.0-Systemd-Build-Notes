# Post-Boot Validation and Configuration Audit

**LFS Version:** 13.0-systemd  
**Kernel:** Linux 6.18.10  
**Init System:** systemd 259.1  
**Validation Date:** 2026-12-16 to 2026-12-17  
**Status:** Operational — Validated with Open Findings

## 1. Validation Environment

- Build host: Debian 13
- Virtualization platform: VirtualBox
- Architecture: x86_64
- Allocated memory: 4 GB
- Virtual CPUs: 2
- LFS storage: 40 GB virtual disk
- Filesystem: ext4
- Partition table: GPT
- Boot mode: Legacy BIOS
- Bootloader: GRUB

## 2. Kernel and Boot Integrity

The installed kernel was reviewed against the
Linux From Scratch 13.0-systemd requirements.

| Verification | Result |
|---|---|
| Kernel configuration checksum comparison | PASS |
| Kernel image checksum comparison | PASS |
| System.map checksum comparison | PASS |
| Kernel module version compatibility | PASS |
| Built-in storage drivers | PASS |
| GRUB configuration syntax | PASS |
| Root partition identification | PASS |
| Independent boot | PASS |
| systemd running as PID 1 | PASS |

All nine installed kernel modules reported
matching kernel version signatures.

## 3. Filesystem Verification

A read-only filesystem check was performed
after an unexpected host shutdown.

All five e2fsck checking passes completed.
No filesystem corruption was reported.
Optional extent tree optimization was suggested.

No filesystem repair was performed.
The command exit status was not recorded.

## 4. Network Runtime Validation

| Test | Result |
|---|---|
| Ethernet driver initialization | PASS |
| DHCP address assignment | PASS |
| Default gateway connectivity | PASS |
| External IPv4 connectivity | PASS |
| External DNS resolution | PASS |
| Local IPv4 name resolution | PASS |
| Local IPv6 name resolution | PASS |
| systemd-networkd | Active |
| systemd-resolved | Active |

External connectivity testing reported
zero packet loss.

The network-online target was inactive,
with no direct Wants/Requires dependents
reported by systemd. No corrective action
was required for wait-online.

## 5. Systemd and D-Bus Validation

- System state: running
- Failed units: 0
- D-Bus service: active
- D-Bus account: messagebus
- UID: 18
- GID: 18
- Effective capability: CAP_AUDIT_WRITE

The observed effective capability matched
the service's configured ambient capability.

A supplementary group warning was investigated.
No unexpected supplementary groups or root
execution were observed.

The warning remains documented. No service
privileges were expanded.

## 6. Boot Journal Analysis

Diagnostic commands:

```bash
journalctl -b -p err --no-pager
journalctl -b -p warning --no-pager
```

Results:

- No recorded error-level or higher messages.
- Twelve warning output lines.
- Successful root filesystem mount.
- Successful initialization of systemd.

Warnings included virtual hardware timing,
wireless regulatory firmware, initial init
lookup, BPF support, network naming, and
D-Bus supplementary groups.

No boot-blocking failure was observed.

## 7. NSS Configuration Correction

### FINDING-001 — Configuration Divergence

The existing `/etc/nsswitch.conf` differed
from LFS 13.0-systemd, Section 8.5.2.1.

A backup was created and verified using
matching SHA-256 checksums before modification.

The following entries were updated:

```text
passwd: files systemd
group: files systemd
shadow: files systemd

hosts: mymachines resolve [!UNAVAIL=return] files myhostname dns
```

Only the four intended entries were changed.
The modification was verified using a
unified diff against the backup.

### Regression Testing

| Test | Result |
|---|---|
| User lookup | PASS |
| Group lookup | PASS |
| Root password status | PASS |
| External DNS resolution | PASS |
| Local IPv4 resolution | PASS |
| Local IPv6 resolution | PASS |

**Finding Status:** Resolved.

A subsequent independent LFS boot was
reported successful.

## 8. Boot Performance

Measured using:

```bash
systemd-analyze time
systemd-analyze --no-pager blame
systemd-analyze --no-pager critical-chain graphical.target
```

| Metric | Measured Time |
|---|---:|
| Kernel initialization | 2.321 s |
| Userspace initialization | 9.798 s |
| Total measured startup | 12.120 s |

Firmware and GRUB execution time are excluded
from this measurement.

The shared swap device appeared in the
critical boot dependency chain.

No services were disabled for optimization.

## 9. Open Findings

### FINDING-002 — BPF/cgroup Firewalling

The kernel configuration reported:

```text
# CONFIG_BPF_SYSCALL is not set
# CONFIG_BPF_JIT is not set
```

BPF/cgroup firewalling support was reported
unavailable by systemd.

**Status:** Open — Optional kernel enhancement.

The current kernel has been retained.
No kernel rebuild was performed.

### OBS-001 — Shared Swap Dependency

LFS currently uses an existing swap partition
shared with the Debian build environment.

**Status:** Documented for future review.

## 10. Validation Summary

The LFS base system successfully completed
independent boot and the recorded runtime tests.

The NSS configuration was aligned with the
official LFS 13.0-systemd book and passed
the recorded regression tests.

Open findings are retained for future
engineering review.

These results describe the tested VM
configuration and do not constitute a
comprehensive security certification.

## Screenshot Evidence

[View the Post-Boot Validation evidence](../screenshots/README.md#post-boot-validation).

Machine-specific identifiers are redacted where necessary.
Original evidence is preserved locally.
