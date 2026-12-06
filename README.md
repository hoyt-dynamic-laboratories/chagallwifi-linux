# chagallwifi Linux Development

```text
.-----------------------------------------------------------------------.
|                                   o                                   |
| ,-----=~------------------------------------------------------------. |
| |                                                                   | |
| |    *           SAMSUNG Galaxy Tab S (10.5) SM-T800                | |
| |                      _.-~ chagallwifi ~-._                        | |
| |                                                          *        | |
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

The objective is to make Samsung Galaxy Tab S (10.5) SM-T800 "chagallwifi" an OLED picture frame that can retrieve media from a media server using a Linux install.

A used Samsung AMOLED panel is much nicer than similarly priced consumer picture frames.

A native Linux kernel and console have been successfully brought up on the device's AMOLED display. Development is ongoing.

## Specifications

| Component | Specification |
|---|---|
| Device | Samsung Galaxy Tab S 10.5 Wi-Fi (SM-T800) |
| Board | `chagallwifi` |
| Operating System | postmarketOS (Alpine Linux) |
| OS Channel | `edge` |
| Kernel | Linux 6.18.63 (`postmarketos-exynos5`) |
| Kernel Status | EXPERIMENTAL — custom-patched Linux 6.18.63 build; may be unstable.|
| SoC | Samsung Exynos 5420 |
| Architecture | ARMv7 |
| Display | 10.5-inch Super AMOLED |
| Panel | Samsung S6TNMR7 |
| Native Resolution | 2560 × 1600 |
| Root Filesystem | ext4 |
| Storage | microSD |
| Init System | OpenRC |
| Wireless Backend | `wpa_supplicant` |
| Development Interface | USB gadget networking / SSH |
| Display Status | Native Linux console operational |
| Wi-Fi Status | Configuration pending |

## 01 Initial postmarketOS build

**24/11/26**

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

This established a reproducible, device-specific build target.

## 02 Installation and flashing

**24/11/26**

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

Installation command:

```sh
pmbootstrap install --sdcard=/dev/sdb
```

Target card and partition layout:

| Device | Size |
|---|---:|
| `/dev/sdb` | 29.1 GB |
| `/dev/sdb1` | 487 MB |
| `/dev/sdb2` | 28.6 GB |

An initial installation attempt failed during filesystem creation:

```text
mkfs.ext4 -F -q -L pmOS_root /dev/installp2
mkfs.ext4: No such device or address
while trying to determine filesystem size
```

Although `lsblk` detected the card, the expected `pmbootstrap` install device was unavailable. A subsequent SD installation succeeded.

`pmbootstrap export` produced the boot image, kernel and root filesystem artifacts required for deployment.

## 03 Linux boot and remote access

**25/11/26**

First successful boot configuration:

| Component | Observed value |
|---|---|
| Kernel | `6.18.63-postmarketos-exynos5` |
| Architecture | ARMv7 |
| Root device | `/dev/mmcblk2p2` |
| Root filesystem | ext4 |
| Storage | 29.1 GB microSD |
| Init system | OpenRC |

Internal eMMC was detected but remained unmounted.

USB gadget networking used the recorded placeholders `x.x.x.1` and `x.x.x.2`; ping succeeded.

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

**25/11/26**

### 04.1 Initial display state

At power-up, the OLED illuminated, reached maximum brightness over approximately 20 seconds with a granular gold hue, then went black.

Linux booted without native display output. Device-tree inspection showed:

```text
/soc/fimd@14400000       disabled
/soc/dsi@14500000        disabled
```

Also absent:

- No `/dev/fb*` device.
- No backlight class device.
- No working DRM CRTC.
- No usable native scanout.

Relevant DRM diagnostic:

```text
exynos-drm:
[drm] Cannot find any crtc or sizes
```

The device tree left the display pipeline disabled; these observations did not establish a panel hardware fault.

### 04.2 Vendor-source reverse engineering

The Samsung/LineageOS 18.1 Chagall kernel source served as the hardware reference.

Reference repository directory:

```text
~/t800-dev/samsung-kernel/
```

Relevant source files:

```text
arch/arm/mach-exynos/board-chagall-display.c
arch/arm/configs/lineageos_chagallwifi_defconfig
```

Reference only; not the deployment kernel.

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

The vendor tree supplied the board-specific reference for the complete display path.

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

This limited bring-up to the native mode and avoided unvalidated mode generality.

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

The code reproduces Samsung calibration and brightness programming rather than issuing arbitrary display commands.

**Validation boundary:** This patch establishes the dimming implementation. It does not establish that all brightness levels or automatic-brightness behavior were validated on the physical tablet.

### Patch 0004 Native panel driver

**File:** `t800-0004-s6tnmr7-panel-preparation.patch`

**Created file:**

```text
 drivers/gpu/drm/panel/panel-samsung-s6tnmr7.c
```

The patch introduced the S6TNMR7 DRM panel driver.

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

A fixed 60-nit initial setting avoids unverified voltage values.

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

Also added clock-count handling, runtime PM changes and CRTC integration.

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

All values were revised during the integrated audit.

### Patch 0007 Integrated audit

**File:** `t800-0007-integrated-audit.patch`

The audit corrected the DSI PLL interpretation.

The Samsung vendor driver specified the following PMS values:

```text
P = 3
M = 56
S = 0
```

At a 24 MHz reference, the calculated PLL output is 448 MHz. The earlier 896 MHz interpretation confused this frequency with the vendor comment's 896 Mbps data rate.

The experimental configuration was corrected to:

- Reference clock: 24 MHz.
- Software PLL output: 448 MHz.

Additional changes:

- Added vendor-derived D-PHY timing register values.
- Added explicit panel-readiness tracking.
- Added MIC-readiness tracking.
- Added scanout-readiness tracking.
- Added DSI checks to prevent display-on commands before video output is available.
- Added strict native-mode validation.
- Improved error propagation through the DSI host.

### Patch 0008 PLL lock timing

**File:** `t800-0008-pll-lock-timing.patch`

This patch implemented bounded PLL stabilization:

- Set the Chagall PLL stability timer to the vendor-derived value of `20,000`.
- Added bounded PLL stabilization polling.
- Set the polling interval to approximately 1 ms.
- Limited polling to 100 attempts.
- Added a stabilization-failure diagnostic.
- Disabled the PLL if lock was not achieved.

This replaces an unbounded wait with a defined failure path.

### Patch 0009 Chagall bring-up

**File:** `t800-0009-chagall-bringup.patch`

Enabled the experimental display configuration for hardware bring-up.

Changes:

- Enabled the MIC, FIMD and DSI nodes in the device tree.
- Set the FIMD clock to 266 MHz.
- Set the panel mode clock to 266 MHz.
- Applied the corrected 448 MHz software PLL request.
- Added validation of the expected FIMD clock.
- Added diagnostic messages throughout the display pipeline.

Stage diagnostics:

```text
Chagall PLL locked
Chagall DSI compressed transport configured
Chagall scanout configured
Chagall MIC configured
Chagall display-on command completed
```

This instrumentation made each major stage independently observable during bring-up.

### Patch 0010 MIC modeset ordering

**File:** `t800-0010-mic-modeset-order.patch`

**Critical r3 correction**

Corrected the modeset ordering that prevented display output in the preceding build.

The Exynos5 DRM fork enabled the CRTC before bridge preparation completed, an invalid order for the Chagall path.

The required Chagall sequence is:

1. MIC preparation.
2. DSI preparation.
3. Panel preparation.
4. CRTC enable.
5. Bridge enable.
6. Plane commit.

The patch introduced a custom `exynos_drm_commit_tail()` implementation using exported DRM atomic-helper stages to enforce this ordering for Chagall MIC modesets. The ordinary runtime-PM commit path remains in place for other modesets.

The patch also replaced:

```c
of_property_read_bool(node, "samsung,mic");
```

with:

```c
of_property_present(node, "samsung,mic");
```

`samsung,mic` is a phandle; test for property presence rather than a boolean value.

## 06 Build and hardware validation

**25/11/26**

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

Inspection confirmed that the package contained the Chagall DTB and kernel image.

### Build r2 Hardware identification and partial display initialization

Build r2 booted `6.18.63` over USB gadget networking and progressed through MIC configuration, PLL lock, DSI transport setup and panel communication.

Captured kernel output:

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

Panel identification and MTP calibration reads succeeded; initial brightness was 60 nits.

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

These timeouts led to patch 0010: panel identification succeeded, but the display pipeline activation order was incorrect.

### Build r3 First native Linux console

After the MIC modeset-order correction:

- r3 compiled successfully.
- The initial SD deployment encountered a `/dev/sdb2` bind-mount problem.
- The staged root filesystem was checked to confirm the r3 kernel.
- The boot image was flashed.
- The tablet booted successfully.

Observed console prompt:

```text
T800 login:
```

A native Linux console appeared on the physical Samsung AMOLED, confirming end-to-end display operation under the tested configuration.

## 07 Storage, USB, and Wi-Fi status

### Storage and USB

The microSD installation is the established deployment strategy. Internal eMMC is detected but is not used as the root filesystem. USB gadget networking remains the development and remote-access channel.

### Wi-Fi

**5/12/26**

The kernel module inventory includes the Broadcom wireless stack:

```text
brcmfmac
brcmutil
cfg80211
```

Module presence alone does not confirm association or connectivity.

```text
wlan0    DOWN    NO-CARRIER
```

The userspace wireless backend is `wpa_supplicant`. The current blocker is wireless credential/configuration setup. The available evidence does not establish a kernel or wireless-hardware failure.
