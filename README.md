# chagallwifi Linux Development

```text
.-----------------------------------------------------------------------.
|                                   o                                   |
| ,-----=~------------------------------------------------------------. |
| |                                                                   | |
| |     *                _.-~ chagallwifi ~-._                        | |
| |                                                                   | |
| |                SAMSUNG Galaxy Tab S (10.5) SM-T800        *       | |
| |                                                                   | |
| |                    <<< LINUX DEVELOPMENT >>>                      | |
| |                                                                   | |
| |                                                                   | |
| |    CCCC H   H  AAA   GGGG  AAA  L     L     W   W III FFFFF III   | |
| |   C     H   H A   A G     A   A L     L     W   W  I  F      I    | |
| |   C     HHHHH AAAAA G GGG AAAAA L     L     W W W  I  FFFF   I    | |
| |   C     H   H A   A G   G A   A L     L     WW WW  I  F      I    | |
| |    CCCC H   H A   A  GGG  A   A LLLLL LLLLL W   W III F     III   | |
| |                                                                   | |
| |                                                                   | |
| |                 project  _____ ___   ___   ___                    | |
| |                         |_   _| _ ) / _ \ / _ \                   | |
| |                           | | | _ \| | | | | | |                  | |
| |                 *         | | |___/| |_| | |_| |                  | |
| |                           |_|       \___/ \___/                   | |
| |                                                                   | |
| |                      HOYT DYNAMIC LABORATORIES                    | |
| :------------------------------------------------------------~=-----; |
|                                 [____]                                |
'-----------------------------------------------------------------------'
```

## What is this?
**Experimental Development Pre-alpha**

The objective is to make Samsung Galaxy Tab S (10.5) SM-T800 "chagallwifi" an OLED picture frame that can retrieve media from a server using a Linux install.

A used Samsung AMOLED panel is much nicer than similarly priced consumer picture frames.

A native Linux kernel and console have been successfully brought up on the device's AMOLED display. Development is ongoing.

## Specifications

| Component | Specification |
|---|---|
| Device | Samsung Galaxy Tab S 10.5 Wi-Fi (SM-T800) |
| Board | `chagallwifi` |
| Operating System | postmarketOS (Alpine Linux) |
| OS Channel | `edge` |
| Kernel | `6.18.63-postmarketos-exynos5` |
| Kernel source | Exynos5 mainline fork, tag `v6.18.63-exynos5-lts` |
| Kernel package | `linux-postmarketos-exynos5-6.18.63-r3.apk` |
| Kernel Status | Experimental custom build |
| SoC | Samsung Exynos 5420 |
| Architecture | ARMv7 |
| Display | 10.5-inch Super AMOLED |
| Panel | Samsung S6TNMR7 |
| Native Resolution | 2560 × 1600 |
| Root Filesystem | ext4 |
| Root filesystem storage | microSD |
| Boot image storage | Internal eMMC `BOOT` partition |
| Init System | OpenRC |
| Wireless Backend | `wpa_supplicant` |
| Development Interface | USB gadget networking / SSH |
| Display Status | Native Linux console operational |
| Wi-Fi Status | Configuration pending |

## Development artifacts

| Location | Contents |
|---|---|
| GitHub Release assets | Original r3 kernel APK, unpatched Exynos5 source archive (`mainline.tar.bz2`) and their `SHA256SUMS` |
| `kernel/` | Compiled kernel, resolved configuration, symbol map and Chagall DTB |
| `source/` | Kernel recipe, input configuration, device package and ten kernel patches |
| `BUILD-SUMMARY.md` | Build environment, source provenance and build log details |
| `SHA256SUMS` | SHA-256 checksums for the development files |

Download the APK, `mainline.tar.bz2` and `SHA256SUMS` from the same GitHub Release into one directory. Run `sha256sum -c SHA256SUMS` there. For a build using the downloaded archive, copy it into the recipe’s source cache as `linux-postmarketos-exynos5-v6.18.63-exynos5-lts.tar.bz2`. Copy the ten patches from `source/patches/` alongside the kernel `APKBUILD` in the build workspace.

Each installation generates its own boot image and initramfs. The recipe’s input configuration is in `source/`, and the final kernel configuration is in `kernel/config`.

The saved pmbootstrap log covers r2 and r3.

## 01 Initial postmarketOS build

**2026-11-24**

`pmbootstrap init` configuration:

| Setting | Value |
|---|---|
| Channel | `edge` |
| Device | `samsung-chagallwifi` |
| UI | `console` |
| Init system | OpenRC |
| Wi-Fi backend | `wpa_supplicant` |
| Architecture | ARMv7 |

The initial image build completed successfully.

`pmbootstrap install` generated the following artifacts:

- `samsung-chagallwifi.img`
- `boot.img`
- `vmlinuz`
- `initramfs`
- `dtbs/`

Image contents:

- Boot partition: approximately 512 MB.
- Root filesystem: approximately 1.1 GB at this stage.
- Kernel and initramfs.
- SSH service enabled; user account `t800`.

Inspected `deviceinfo` values:

- DTB: `exynos5420-chagall-wifi`
- Boot method: `heimdall-bootimg`
- Kernel partition: `BOOT`
- Samsung boot-image offsets and page-size configuration.

## 02 Installation and flashing

**2026-11-24**

### 02.1 Initial Heimdall/eMMC flashing attempts

Initial command:

```sh
pmbootstrap flasher flash_rootfs
```

The tablet entered Samsung Download Mode. The `SYSTEM` transfer stopped at approximately 2%. Heimdall reported:

```text
Failed to confirm end of file transfer sequence
```

Later USB attempts returned:

```text
usb ... device descriptor read/64, error -71
```

The tablet remained in Download Mode. Deployment moved to removable storage.

### 02.2 microSD installation

On the build host, the target microSD card was `/dev/sdb`.

```sh
pmbootstrap install --sdcard=/dev/sdb
```

Target card and partition layout:

| Device | Size |
|---|---:|
| `/dev/sdb` | 29.1 GiB |
| `/dev/sdb1` | 487 MiB |
| `/dev/sdb2` | 28.6 GiB |

An initial installation attempt failed during filesystem creation:

```text
mkfs.ext4 -F -q -L pmOS_root /dev/installp2
mkfs.ext4: No such device or address
while trying to determine filesystem size
```

Although `lsblk` detected the card, the expected `pmbootstrap` install device was unavailable. A subsequent SD installation succeeded.

The SD installation wrote the root filesystem directly to the card. `pmbootstrap export` supplied the boot files. To export a separate root filesystem image, pmbootstrap requires an installation without the disk parameter.

## 03 Linux boot and remote access

**2026-11-25**

First successful boot configuration:

| Component | Observed value |
|---|---|
| Kernel | `6.18.63-postmarketos-exynos5` |
| Architecture | ARMv7 |
| Root device | `/dev/mmcblk2p2` |
| Root filesystem | ext4 |
| Storage | 29.1 GiB microSD |
| Init system | OpenRC |

The tablet loaded its boot image from the internal eMMC `BOOT` partition and mounted its root filesystem from microSD. The filesystem listing showed no eMMC mounts.

Ping succeeded over USB gadget networking. In the SSH example below, replace `x.x.x.1` with the tablet’s USB address.

SSH initially refused connections. The tablet was running OpenSSH 10.6. This diagnostic invocation reached authentication:

```sh
ssh -vvv \
    -o PubkeyAuthentication=no \
    -o ConnectTimeout=30 \
    t800@x.x.x.1
```

Keyboard-interactive authentication succeeded.

Established capabilities:

- A running native Linux kernel.
- An independent root filesystem.
- A working USB network connection.
- Remote shell access.
- A development path that did not require repeated SD-card removal.

## 04 Display investigation

**2026-11-25**

### 04.1 Initial display state

At power-up, the OLED illuminated, reached maximum brightness over approximately 20 seconds with a granular gold hue, then went black.

Linux booted without native display output. Device-tree inspection showed:

```text
/soc/fimd@14400000       disabled
/soc/dsi@14500000        disabled
```

Display diagnostics:

- No `/dev/fb*` device.
- No backlight class device.
- No working DRM CRTC.
- No usable native scanout.

Relevant DRM diagnostic:

```text
exynos-drm:
[drm] Cannot find any crtc or sizes
```

### 04.2 Vendor-source reverse engineering

The Samsung/LineageOS 18.1 Chagall kernel source served as the hardware reference.

Reference checkout directory:

```text
~/t800-dev/samsung-kernel/
```

Relevant source files:

```text
arch/arm/mach-exynos/board-chagall-display.c
arch/arm/configs/lineageos_chagallwifi_defconfig
```

The vendor implementation established the display topology:

```text
FIMD1
  |
  v
MIC
  |
  v
MIPI DSI
  |
  v
S6TNMR7 AMOLED
```

The source established the following hardware details:

- FIMD1 is the display controller.
- Samsung MIC performs display compression.
- DSIM drives the MIPI display interface.
- The panel is S6TNMR7.
- The FIMD clock source is configured at 266 MHz.
- The original display path explicitly selects MIC and FIMD.
- The panel requires board-specific GPIO and regulator sequencing.

Extracted GPIO assignments:

| Signal | GPIO |
|---|---|
| `GPIO_LCD_EN` | `GPG1(2)` |
| `GPIO_TCON_RDY` | `GPX3(6)` |
| `GPIO_TCON_INTR` | `GPX3(5)` |

The board source also exposed the `lcdtype` and `s3cfb.bootloaderfb=` kernel command-line parameters.

Framebuffer allocation:

```c
phys_addr_t bootloaderfb_size = 2560 * 1600 * 4;
```

Relevant vendor configuration options:

```text
CONFIG_S5P_DEV_MIPI_DSIM1=y
CONFIG_S5P_DEV_FIMD1=y
CONFIG_S5P_SETUP_MIPIPHY=y
CONFIG_EXYNOS_SETUP_FIMD1=y
CONFIG_FB_MIPI_DSIM=y
CONFIG_FB_EXYNOS_FIMD_V8=y
CONFIG_LCD_MIPI_S6TNMR7=y
```

## 05 Kernel patch development - Linux kernel version 6.18.63

**Development date: 25 November 2026 onward**

### Patch 0001 MIC preparation

**File:** `t800-0001-mic-preparation.patch`

**Modified files:**

```text
drivers/gpu/drm/exynos/Kconfig
drivers/gpu/drm/exynos/exynos_drm_mic.c
```

Implementation:

- Extended the MIC Kconfig dependency from `DRM_EXYNOS5433_DECON` to `DRM_EXYNOS5433_DECON || DRM_EXYNOS_FIMD`.
- Added Exynos5420-specific MIC identification.
- Added the legacy Exynos5420 system-register routing path.
- Added Chagall-specific output timing calculations.
- Added MIC encoder parameter programming.
- Added explicit rejection of unsupported I80 command mode.
- Preserved the existing implementation for other Exynos MIC variants.

`mic_set_output_timing_5420()` calculates compressed output dimensions and horizontal timing from the native mode.

### Patch 0002 DSI/MIC preparation

**File:** `t800-0002-dsi-mic-preparation.patch`

**Modified files:**

```text
 drivers/gpu/drm/bridge/samsung-dsim.c
 drivers/gpu/drm/exynos/exynos_drm_dsi.c
 include/drm/bridge/samsung-dsim.h
```

Implementation:

- Added Exynos5420-specific MIC registers.
- Implemented compressed horizontal-resolution calculations.
- Added MIC enable/disable handling.
- Added Chagall-specific horizontal and vertical porch programming.
- Added Exynos5420 DSI platform data.
- Added a dedicated compatible string.
- Restricted the experimental path to the native display mode.

Initial supported mode:

| Parameter | Value |
|---|---:|
| Resolution | 2560 × 1600 |
| Lanes | 4 |
| Format | RGB888 |
| Mode | Video burst |
| Escape clock | 16 MHz |

### Patch 0003 S6TNMR7 dimming preparation

**File:** `t800-0003-s6tnmr7-dimming-preparation.patch`

**Created files:**

```text
 drivers/gpu/drm/panel/panel-samsung-s6tnmr7-dimming.c
 drivers/gpu/drm/panel/panel-samsung-s6tnmr7-dimming.h
 drivers/gpu/drm/panel/s6tnmr7-dynamic_aid.h
 drivers/gpu/drm/panel/s6tnmr7-dynamic_aid_gamma_curve.h
 drivers/gpu/drm/panel/s6tnmr7-dynamic_aid_s6tnmr7.h
 drivers/gpu/drm/panel/s6tnmr7-dynamic_aid_s6tnmr7_RevC.h
 drivers/gpu/drm/panel/s6tnmr7-dynamic_aid_s6tnmr7_RevF.h
 drivers/gpu/drm/panel/s6tnmr7-s6tnmr7_param.h
```

Added panel-specific dimming support:

- Gamma curves.
- Dynamic AID calculations.
- Revision-specific calibration tables.
- AOR tables.
- ELVSS tables.
- Temperature settings.
- ACL settings.

The driver uses Samsung’s calibration tables and brightness programming.

### Patch 0004 Native panel driver

**File:** `t800-0004-s6tnmr7-panel-preparation.patch`

**Created file:**

```text
 drivers/gpu/drm/panel/panel-samsung-s6tnmr7.c
```

The patch introduced the S6TNMR7 DRM panel driver and modified `drivers/gpu/drm/panel/Kconfig` and `drivers/gpu/drm/panel/Makefile` to integrate it into the kernel build.

**Power sequencing**

- LCD enable GPIO.
- TCON ready GPIO.
- Required TCON regulator.
- Power-on and rollback handling.
- Display shutdown sequencing.

**Panel identification and calibration**

The driver reads DCS register `0x04` for panel identification, then reads MTP calibration data from:

```text
0xD200
0xD280
0xD300
```

Eleven bytes per location provide panel-specific dimming data.

For later panel revisions, the driver also reads the normal ELVSS value from `0xBB35`.

**Initial brightness**

At startup, the driver selects the nominal 60-nit row from the vendor dimming table (`S6TNMR7_BRINGUP_NITS`).

**Display control**

Implemented driver operations:

```text
s6tnmr7_prepare()
s6tnmr7_enable()
s6tnmr7_disable()
s6tnmr7_unprepare()
s6tnmr7_get_modes()
```

The native display mode is 2560 × 1600. The driver also includes recovery handling for display-on command failures.

### Patch 0005 FIMD/MIC clock integration

**File:** `t800-0005-fimd-mic-clock-integration.patch`

**Modified files:**

```text
 drivers/clk/samsung/clk-exynos5420.c
 drivers/gpu/drm/bridge/samsung-dsim.c
 drivers/gpu/drm/exynos/exynos_drm_drv.h
 drivers/gpu/drm/exynos/exynos_drm_dsi.c
 drivers/gpu/drm/exynos/exynos_drm_fimd.c
 drivers/gpu/drm/exynos/exynos_drm_mic.c
 include/drm/bridge/samsung-dsim.h
 include/dt-bindings/clock/exynos5420.h
```

This patch integrated the clock, DRM bridge, DSI host and FIMD components.

The MIC implementation gained Exynos5420-specific clock handling for:

```text
fimd
sclk_fimd
disp1-gate10
disp1-gate11
```

Also added clock-count handling, runtime PM changes and CRTC integration, including `mic_ready` and `mic_dsi_ready` tracking.

### Patch 0006 Device-tree preparation

**File:** `t800-0006-chagall-dt-preparation.patch`

**Modified file:**

```text
arch/arm/boot/dts/samsung/exynos5420-chagall-wifi.dts
```

Added device-tree definitions for:

- MIC node at `0x145a0000`.
- FIMD configuration.
- DSI configuration.
- S6TNMR7 panel node.
- GPIO assignments.
- Regulator references.
- Clock references.
- Power-domain associations.

New devices remained disabled pending clock and PLL verification.

Initial provisional clock values:

| Clock parameter | Proposed value |
|---|---:|
| FIMD | 249.847 MHz |
| DSI reference | 24 MHz |
| DSI burst | 896 MHz |
| Escape | 16 MHz |

Patch 0007 changed the DSI burst-clock request to 448 MHz; patch 0009 changed the assigned FIMD clock to 266 MHz. The 24 MHz reference and 16 MHz escape clock requests remained unchanged.

### Patch 0007 Integrated audit

**File:** `t800-0007-integrated-audit.patch`

The audit corrected the DSI PLL interpretation.

The Samsung vendor driver specified the following PMS values:

```text
P = 3
M = 56
S = 0
```

With a 24 MHz reference, `24 MHz × 56 / (3 × 2^0)` gives a PLL output of 448 MHz. The vendor board comment gives a data rate of 896 Mbps. For the experimental MIC path, the driver sets P/M/S to 3/56/0 and accepts only a 24 MHz reference and a 448 MHz output request.

The experimental configuration was corrected to:

- Reference clock: 24 MHz.
- Software PLL output: 448 MHz.

Additional changes:

- Added vendor-derived D-PHY timing register values.
- Extended the MIC/DSI readiness mechanisms introduced in patch 0005 with explicit panel-readiness and scanout-readiness tracking.
- Added DSI checks to prevent display-on commands before video output is available.
- Added strict native-mode validation.
- Improved error propagation through the DSI host.

### Patch 0008 PLL lock timing

**File:** `t800-0008-pll-lock-timing.patch`

This patch implemented bounded PLL stabilization:

- Set the Chagall PLL stability timer to the vendor-derived value of `20,000`.
- Added bounded PLL stabilization polling.
- Used `usleep_range(1000, 1100)` before each status-register read (microseconds).
- Limited polling to 100 attempts.
- Added a stabilization-failure diagnostic.
- Disabled the PLL if lock was not achieved.

The existing generic path already used `timeout = 3000`. Patch 0008 adds the separate Chagall polling loop and leaves the generic path in place.

### Patch 0009 Chagall bring-up

**File:** `t800-0009-chagall-bringup.patch`

Enabled the experimental display configuration for hardware bring-up.

Changes:

- Enabled the MIC, FIMD and DSI nodes in the device tree.
- Set the FIMD clock to 266 MHz.
- Set the panel mode clock to 266 MHz.
- Retained the corrected 448 MHz software PLL request from patch 0007.
- Added validation of the expected FIMD clock.
- Added diagnostic messages throughout the display pipeline.

Messages added by the patch:

```text
Chagall PLL locked
Chagall DSI compressed transport configured
Chagall scanout configured
Chagall MIC configured
Chagall display-on command completed
```

### Patch 0010 MIC modeset ordering

**File:** `t800-0010-mic-modeset-order.patch`

**r3 modeset and property-presence changes**

Modified files:

```text
drivers/gpu/drm/bridge/samsung-dsim.c
drivers/gpu/drm/exynos/exynos_drm_fb.c
```

The existing commit path enabled the CRTC before the Chagall bridge had finished preparing. The new `exynos_drm_commit_tail()` selects the Chagall sequence when `mic_required`, `new_crtc_state->active` and `drm_atomic_crtc_needs_modeset(new_crtc_state)` are all true.

DRM helper calls in execution order:

```c
drm_atomic_helper_commit_modeset_disables(dev, state);
drm_atomic_helper_commit_encoder_bridge_pre_enable(dev, state);
drm_atomic_helper_commit_crtc_enable(dev, state);
drm_atomic_helper_commit_encoder_bridge_enable(dev, state);
drm_atomic_helper_commit_writebacks(dev, state);
drm_atomic_helper_commit_planes(dev, state, DRM_PLANE_COMMIT_ACTIVE_ONLY);
drm_atomic_helper_fake_vblank(state);
drm_atomic_helper_commit_hw_done(state);
drm_atomic_helper_wait_for_vblanks(dev, state);
drm_atomic_helper_cleanup_planes(dev, state);
```

The ordinary `drm_atomic_helper_commit_tail_rpm(state)` path remains in place when no qualifying MIC modeset is present. The alternate sequence invokes bridge preparation before CRTC enable, allowing the MIC, DSIM and panel preparation callbacks to run first.

The patch also replaced:

```c
of_property_read_bool(node, "samsung,mic");
```

with:

```c
of_property_present(node, "samsung,mic");
```

The DSI node supplies a phandle (`samsung,mic = <&mic>`). The FIMD node uses a boolean property (`samsung,mic;`). The updated DSI code checks for property presence. The r3 hardware test exercised this change and the new commit sequence together.

## 06 Build and hardware validation

**2026-11-25**

### Build r1

Build directory:

```text
~/t800-dev/build-0.8/
```

Package:

```text
linux-postmarketos-exynos5-6.18.63-r1.apk
```

Package size: 23 MB

Recorded SHA-256:

```text
779c16655a4e25682764dff51aa5562a3d94d09c2f911f5b27d455e99762c11b
```

Package inspection:

```sh
apk=work/packages/edge/armv7/linux-postmarketos-exynos5-6.18.63-r1.apk

ls -lh "$apk"
sha256sum "$apk"

tar --ignore-zeros -tzf "$apk" |
    grep -E 'panel-s6tnmr7|chagall-wifi|vmlinuz'
```

The r1 APK contained the Chagall DTB and kernel image. It included patches 0001–0007, with the display nodes still disabled.

### Build r2 Hardware identification and partial display initialization

The r2 build used patches 0001–0009.

```text
>>> linux-postmarketos-exynos5*: Create linux-postmarketos-exynos5-6.18.63-r2.apk
>>> linux-postmarketos-exynos5: Build complete, elapsed time 0h 23m 51s
```

On the build host, the r2 build finished at 00:37:33 and the SD installation at 01:00:00. An existing `boot.img` symlink blocked the first export. The export finished at 01:05:50.

The tablet booted kernel `6.18.63` and was reachable over USB gadget networking. Its kernel diagnostics showed MIC configuration, PLL lock, DSI transport setup and panel communication.

Selected r2 kernel diagnostics (reformatted):

```text
Chagall MIC configured
Chagall PLL locked:
    ref=24000000
    PMS=3/56/0
    calculated=448000000

Chagall DSI compressed transport configured
```

Panel output:

```text
panel ID 52 90 07
MTP calibrated
60 nits
```

The driver read the panel ID and MTP calibration data. The printed brightness is the driver’s nominal setting.

No console appeared. Failure:

```text
MIC transport: panel or scanout not ready
display-on failed: -5
```

The DRM subsystem subsequently reported:

```text
flip_done timed out
CRTC commit wait timed out
CONNECTOR commit wait timed out
PLANE commit wait timed out
```

These timeouts prompted the modeset-order change in patch 0010.

### Build r3 First native Linux console

The r3 build reused the `build-0.9` workspace. At 01:37:24, the first checksum attempt stopped on a duplicate patch entry (pmbootstrap log line 17778).

```text
>>> ERROR: linux-postmarketos-exynos5: duplicate found in $source: t800-0010-mic-modeset-order.patch
```

The checksum retry finished at 01:38:25. The ARMv7 build started at 01:38:35 with `--arch=armv7 --lax --force`. The source archive, configuration and ten patches passed their checksum checks. The build applied patches 0001–0010 (lines 17983–18058).

Patch 0010 and package build output:

```text
>>> linux-postmarketos-exynos5: t800-0010-mic-modeset-order.patch
patching file drivers/gpu/drm/bridge/samsung-dsim.c
patching file drivers/gpu/drm/exynos/exynos_drm_fb.c
```

```text
>>> linux-postmarketos-exynos5*: Create linux-postmarketos-exynos5-6.18.63-r3.apk
>>> linux-postmarketos-exynos5: Build complete, elapsed time 0h 1m 49s
```

pmbootstrap printed `DONE!` at 01:40:32. The package build took 1m 49s in the existing workspace. The full command took 1m 57s.

Kernel package:

```text
linux-postmarketos-exynos5-6.18.63-r3.apk
```

Package size: 23,262,101 bytes. SHA-256 of the packaged APK, recomputed after the build:

```text
c275bad0f007f00b3e5ab3c77df60fe5c5533bb51ae904c277912d0779390dff
```

The resolved configuration in `kernel/config` contains:

```text
CONFIG_DRM_EXYNOS_FIMD=y
CONFIG_DRM_EXYNOS_DSI=y
CONFIG_DRM_EXYNOS_MIC=y
CONFIG_DRM_PANEL_SAMSUNG_S6TNMR7=m
```

**Deployment record**

Host log times are local to the build machine on 2026-11-25.

| Time | Event |
|---|---|
| 01:46:37 | SD-card update invoked with `install --disk=/dev/sdb --rsync` |
| 01:46:52 | Staged rootfs upgraded from r2 to r3 |
| 01:47:13 | Partition bind mount failed: `/dev/sdb2` did not exist; exit code 32 |
| 01:48:14 | Chroot shutdown completed |
| 01:48:36 | Queried the kernel package in the staged root filesystem (output sent to the terminal) |
| 01:50:05 | SD-card update retried |
| 01:51:05 | Root filesystem rsync invoked |
| 01:51:51 | Installation reported `DONE!` |
| 01:56:58 | Final export invoked |
| 01:57:10 | Boot artifact export reported `DONE!` |

Staged root filesystem upgrade (line 33861):

```text
(1/2) Upgrading linux-postmarketos-exynos5 (6.18.63-r2 -> 6.18.63-r3)
```

The later terminal query also showed r3 in the staged root filesystem.

Selected boot-deploy messages from lines 34823–34839:

```text
==> kernel: appending device-tree exynos5420-chagall-wifi
==> initramfs: creating boot.img
==> initramfs: appending 'SEANDROIDENFORCE' to boot.img
==> Installing: /boot/initramfs
==> Installing: /boot/initramfs-extra
==> Installing: /boot/exynos5420-chagall-wifi.dtb
==> Installing: /boot/boot.img
==> Not flashing boot in chroot
```

After flashing the boot image, the tablet booted to a native Linux console on its built-in Samsung AMOLED panel.

```text
T800 login:
```

## 07 Storage, USB, and Wi-Fi status

### Storage and USB

The tablet boots from internal eMMC and uses microSD for its root filesystem. Development and remote shell access use USB gadget networking.

### Wi-Fi

**2026-12-05**

The kernel module inventory includes the Broadcom wireless stack:

```text
brcmfmac
brcmutil
cfg80211
```

```text
wlan0    DOWN    NO-CARRIER
```

Wi-Fi credential setup in `wpa_supplicant` is pending.

## 08 Test coverage

Hardware testing covered native console output on one SM-T800. Open display tests include physical DSI lane rate, refresh rate, luminance, calibration accuracy, brightness levels, automatic brightness and long-term panel stability. Touchscreen operation, suspend/resume, compatibility with other devices and security qualification are also open. Build checks to date cover the package and source checksums. Independent clean rebuild and binary-to-source comparison remain open.
