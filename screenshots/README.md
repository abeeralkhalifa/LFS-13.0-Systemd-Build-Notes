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

### Boot Verification

- [chapter10-gpt-bios-boot-partition-pass-20261216](chapter-10/boot-verification/chapter10-gpt-bios-boot-partition-pass-20261216.png)
- [chapter10-grub-mbr-signature-pass-20261216](chapter-10/boot-verification/chapter10-grub-mbr-signature-pass-20261216.png)
