# Screenshots

Terminal captures used as evidence for the claims in `docs/`.

```text
screenshots/chapter-08/
├── core-toolchain/              GCC and Glibc version and sanity checks
├── compression-libraries/       zlib, bzip2, xz, zstd
├── shell-and-text-tools/        bash, readline, m4, file
├── package-tests/               test-suite results, including failures and re-runs
├── post-install-verification/   install and post-install checks
└── chapter-completion/          final Chapter 8 verification
```

Naming convention: `chapter<N>-<package>-<version>-<what-it-shows>.png`, lowercase, with no spaces.

The index of Chapter 8 screenshots, grouped by package, is in [docs/chapter-08-installing-basic-system-software.md](../docs/chapter-08-installing-basic-system-software.md#evidence-index).

## Chapter 10 — Kernel and Boot Verification

### Kernel Configuration

- [chapter10-drm-display-config-after](chapter-10/kernel-configuration/chapter10-drm-display-config-after.png)
- [chapter10-drm-display-config-before](chapter-10/kernel-configuration/chapter10-drm-display-config-before.png)
- [chapter10-drm-panic-kconfig-dependencies-20261017](chapter-10/kernel-configuration/chapter10-drm-panic-kconfig-dependencies-20261017.png)
- [chapter10-framebuffer-console-kconfig-dependencies-20261017](chapter-10/kernel-configuration/chapter10-framebuffer-console-kconfig-dependencies-20261017.png)
- [chapter10-irq-remap-disabled-before](chapter-10/kernel-configuration/chapter10-irq-remap-disabled-before.png)
- [chapter10-irq-remap-enabled-after](chapter-10/kernel-configuration/chapter10-irq-remap-enabled-after.png)
- [chapter10-irq-remap-kconfig-dependencies-20261017](chapter-10/kernel-configuration/chapter10-irq-remap-kconfig-dependencies-20261017.png)
- [chapter10-kernel-6.18.10-general-setup-20260731](chapter-10/kernel-configuration/chapter10-kernel-6.18.10-general-setup-20260731.png)
- [chapter10-kernel-6.18.10-menuconfig-overview-20260731](chapter-10/kernel-configuration/chapter10-kernel-6.18.10-menuconfig-overview-20260731.png)
- [chapter10-kernel-kaslr-stackprotector-verified](chapter-10/kernel-configuration/chapter10-kernel-kaslr-stackprotector-verified.png)
- [chapter10-sysfb-simplefb-disabled-before](chapter-10/kernel-configuration/chapter10-sysfb-simplefb-disabled-before.png)
- [chapter10-sysfb-simplefb-enabled-after](chapter-10/kernel-configuration/chapter10-sysfb-simplefb-enabled-after.png)
- [chapter10-sysfb-simplefb-kconfig-dependencies-20261017](chapter-10/kernel-configuration/chapter10-sysfb-simplefb-kconfig-dependencies-20261017.png)

### Kernel Build

- [Kernel build completion and evidence preservation](chapter-10/kernel-build/chapter10-kernel-build-and-evidence-preservation-pass-20261209.png)

### Boot Verification

- [chapter10-gpt-bios-boot-partition-pass-20261216](chapter-10/boot-verification/chapter10-gpt-bios-boot-partition-pass-20261216.png)
- [chapter10-grub-mbr-signature-pass-20261216](chapter-10/boot-verification/chapter10-grub-mbr-signature-pass-20261216.png)

## Post-Boot Validation

Runtime validation, boot diagnostics, and configuration remediation.

- [post-boot-critical-chain-swap-dependency-20261217](post-boot-validation/post-boot-critical-chain-swap-dependency-20261217.png)
- [post-boot-dbus-capabilities-configuration-20261217](post-boot-validation/post-boot-dbus-capabilities-configuration-20261217.jpeg)
- [post-boot-journal-error-check-pass-20261217](post-boot-validation/post-boot-journal-error-check-pass-20261217.jpeg)
- [post-boot-journal-warnings-audit-20261217](post-boot-validation/post-boot-journal-warnings-audit-20261217.jpeg)
- [post-boot-kernel-bpf-finding-002-20261217](post-boot-validation/post-boot-kernel-bpf-finding-002-20261217.jpeg)
- [post-boot-network-interface-pass-20261217](post-boot-validation/post-boot-network-interface-pass-20261217.png)
- [post-boot-nss-configuration-before-20261217](post-boot-validation/post-boot-nss-configuration-before-20261217.jpeg)
- [post-boot-nss-configuration-remediation-diff-20261217](post-boot-validation/post-boot-nss-configuration-remediation-diff-20261217.jpeg)
- [post-boot-nss-name-resolution-regression-pass-20261217](post-boot-validation/post-boot-nss-name-resolution-regression-pass-20261217.png)
- [post-boot-performance-analysis-20261217](post-boot-validation/post-boot-performance-analysis-20261217.jpeg)
- [post-boot-system-identity-and-failed-units-pass-20261216](post-boot-validation/post-boot-system-identity-and-failed-units-pass-20261216.png)
- [post-boot-systemd-pid1-pass-20261217](post-boot-validation/post-boot-systemd-pid1-pass-20261217.jpeg)

Machine-specific identifiers are redacted where necessary. Original evidence remains preserved locally.

Related report: [Post-Boot Validation](../docs/post-boot-validation.md).

## System Recovery

- [Virtual filesystems mounted and verified](system-recovery/recovery-lfs-virtual-filesystems-mount-pass-20261209.png)
- [Virtual filesystems cleanly unmounted](system-recovery/recovery-lfs-virtual-filesystems-unmount-pass-20261209.png)

These screenshots document the recovery environment preparation
and cleanup on 2026-12-09. The LFS root filesystem remained
mounted during the virtual filesystem cleanup.

Authentication-related evidence is retained locally.

## Chapter 11 — Release Identity

- [Release files verified](chapter-11/chapter11-lfs-release-files-verified-20261219.png)
