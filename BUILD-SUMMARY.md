# CHAGALLWIFI-LINUX — BUILD SUMMARY

Hoyt Dynamic Laboratories | EXP DEV / PRE-ALPHA  
Development date: 2026-11-25

## 01. Scope

This summary covers the pmbootstrap builds of kernel package revisions r2 and r3.

Original: `log.txt` (2,837,833 bytes; 34,909 lines).

SHA-256: `859aed9b0513554967a3a43f3100655d0ada2649ed16ada4a674c36893d08bb7`

Line numbers refer to the original `log.txt`, counting from 1. Times are local to the build host.

## 02. Build Environment and Provenance

### Platform

| Parameter | Value |
|---|---|
| Device | Samsung SM-T800 |
| Codename | samsung-chagallwifi |
| Kernel | 6.18.63-postmarketos-exynos5 |
| Package | linux-postmarketos-exynos5 |
| Revision | 6.18.63-r3 |
| Source | Exynos5 mainline fork |
| Source tag | v6.18.63-exynos5-lts |
| Target architecture | armv7 |
| Build host architecture | x86_64 |
| Build method | Cross-native |
| Repository | postmarketOS edge / Alpine edge |
| pmbootstrap | 3.12.1 |
| abuild | 3.18.0-r0 |
| fakeroot | 1.37.2 |
| Build jobs | 12 |
| Workspace | build-0.9 (both r2 and r3) |
| License | GPL-2.0-only |

### pmaports Baseline

Repository: https://gitlab.postmarketos.org/postmarketOS/pmaports.git

Commit: `de1349cd985fbf47d7fc293ea0f2017a5ec78494`

Local changes to the kernel recipe and source started from this commit.

### Build Dependencies

Selected package versions from the r3 build:

| Package | Version |
|---|---|
| clang23 / llvm23 / lld23 | 23.1.6-r0 |
| ccache-cross-symlinks | 3-r3 |
| bison | 3.8.2-r3 |
| flex | 2.6.4-r8 |
| pahole | 1.32_git20261003-r0 |
| postmarketos-installkernel | 3-r0 |
| linux-headers | 7.2.1-r0 |
| python3 (build chroot) | 3.14.10-r1 |

Log lines: 17858–17976.

## 03. r2 Kernel build and SD installation

```text
00:13:18  Kernel build invoked (build --arch=armv7 --force).
00:13:40  Package build started; source/config/patch checksums accepted.
          Patches 0001–0009 applied; kernel and modules compiled.
00:37:33  pmbootstrap reported DONE; r2 APK created.
00:57:00  SD-card installation invoked.
01:00:00  Installation reported DONE.
01:02–03  Staged kernel package queries completed; query output went to
          terminal stdout rather than the log.
01:03:35  Export failed: /tmp/postmarketOS-export/boot.img already existed.
01:05:50  Subsequent export reported DONE.
01:07:35  Chroot shutdown completed.
```

abuild took 23m 51s. The full pmbootstrap command took 24m 15s.

On the tablet, r2 kernel diagnostics showed a modeset/scanout failure.

Log lines: 3–16160, 16163–17649.

## 04. r3 Final Experimental Kernel Build

```text
01:37:21  Initial checksum invocation.
01:37:24  Rejected: duplicate t800-0010-mic-modeset-order.patch in $source.
01:38:24  Corrected checksum invocation.
01:38:25  Checksum update completed.
01:38:35  Kernel build invoked (build --arch=armv7 --lax --force).
01:38:41  abuild started package linux-postmarketos-exynos5 6.18.63-r3.
          Source archive, Exynos5 input config and all ten patches passed
          checksum verification. Patches applied in order 0001–0010.
          Patch 0010 touched samsung-dsim.c and exynos_drm_fb.c.
01:40:30  abuild recorded successful completion and creation of r3 APK.
01:40:32  pmbootstrap reported DONE.
```

- abuild elapsed time: 1m 49s.
- Package start to pmbootstrap DONE: 1m 51s.
- Full invocation to DONE: 1m 57s.

The r3 build reused the r2 workspace.

Commands run from `build-0.9`:

```bash
pmb=(pmbootstrap -c "$PWD/pmbootstrap_v3.cfg" -p "$PWD/pmaports" \
     -w "$PWD/work" -l "$PWD/pmbootstrap.log")
"${pmb[@]}" checksum linux-postmarketos-exynos5
"${pmb[@]}" build --arch=armv7 --lax --force linux-postmarketos-exynos5
```

abuild flagged an unreferenced `APKBUILD.r2` file and suggested `noarch`. The resulting APK identifies its architecture as `armv7`. Recovery preserved the original recipe.

Log lines: 17652–18058, 33710–33729.

## 05. r3 Installation and Boot Image Export

```text
01:46:37  SD-card update invoked (install --disk=<SD-device> --rsync).
01:46:52  Staged rootfs upgraded kernel package r2 -> r3.
01:47:13  Bind mount failed: second SD partition device did not exist;
          mount exit code 32. Initial update did not complete.
01:48:14  Chroot shutdown completed.
01:48:36  Staged kernel package query completed (output sent to stdout).
01:50:05  Second shutdown and SD-card update retry.
01:51:05  rsync of staged root filesystem to installation media invoked.
01:51:06  Disk unmount/sync began.
01:51:51  Installation reported DONE.
01:56:58  Final export invoked.
01:57:10  mkinitfs/boot-deploy completed; export reported DONE.
01:57:26  Chroot shutdown completed.
```

During export, boot-deploy appended the Chagall device tree to the kernel, created `boot.img` and appended the `SEANDROIDENFORCE` marker. The export included `boot.img`, `initramfs`, `initramfs-extra`, `vmlinuz` and the Chagall DTB. boot-deploy skipped flashing inside the chroot.

The installer reported SSH enabled and could not determine firewall support.

`<SD-device>` stands for the target microSD disk on the build host.

Log lines: 33732–34909, particularly 33861, 33974–33983,
34136–34139, 34635–34698 and 34823–34853.

## 06. Recovered files and checksums

```text
Original r3 APK:
  linux-postmarketos-exynos5-6.18.63-r3.apk
  SHA-256: c275bad0f007f00b3e5ab3c77df60fe5c5533bb51ae904c277912d0779390dff
Recovered boot image:
  SHA-256: 64fa91e98bfe437e4d2e7ba052d513150bf2bd8f7340a35a79c412522556574a
```

The SHA-256 values above were calculated during recovery. The kernel configuration, `vmlinuz`, `System.map` and Chagall DTB from the APK matched their copies in the staged root filesystem.

The host log ends after boot image export and chroot shutdown. After flashing r3, the SM-T800 displayed `T800 login:` on its built-in AMOLED panel. The first-light photograph shows the console.