# Samsung Source Attribution

This project incorporates and adapts portions of Samsung Electronics' original Exynos5420 downstream display implementation for the Samsung S6TNMR7 AMOLED panel used in the Galaxy Tab S 10.5 (SM-T800).

The following source components are acknowledged.

## 1. Dynamic AID implementation

**Original source:** `linux/drivers/video/backlight/dynamic_aid.c`

**Copyright:** Copyright (c) 2013 Samsung Electronics.

**License:** GNU General Public License v2.0 (GPL-2.0-only).

The original Samsung Dynamic AID implementation was incorporated into the Linux DRM panel driver as:

`drivers/gpu/drm/panel/panel-samsung-s6tnmr7-dimming.c`

## 2. S6TNMR7 panel calibration data

The following files incorporate panel-specific definitions and calibration data from Samsung's Exynos5420 downstream S6TNMR7 display sources:

- `s6tnmr7-dynamic_aid.h`
- `s6tnmr7-dynamic_aid_gamma_curve.h`
- `s6tnmr7-dynamic_aid_s6tnmr7.h`
- `s6tnmr7-dynamic_aid_s6tnmr7_RevC.h`
- `s6tnmr7-dynamic_aid_s6tnmr7_RevF.h`
- `s6tnmr7-s6tnmr7_param.h`

These components provide gamma curves, Dynamic AID parameters, revision-specific calibration tables, AOR values, ELVSS parameters, and panel command definitions.

**Source:** Samsung Electronics, Exynos5420 downstream S6TNMR7 display implementation.

**License designation:** GPL-2.0-only.

## 3. S6TNMR7 panel driver

The Linux DRM panel implementation:

`drivers/gpu/drm/panel/panel-samsung-s6tnmr7.c`

is an adaptation based on Samsung's downstream sources:

- `s6tnmr7_mipi_lcd.c`
- `board-chagall-display.c`

**Copyright:** Copyright (c) 2012 Samsung Electronics.

**Original panel driver:** Haowei Li (haowei.li@samsung.com).

**License:** GPL-2.0-only.

The adapted implementation provides Linux DRM/DSI integration, panel identification, initialization, power sequencing, and display control.

## 4. Acknowledgment

Samsung Electronics' original hardware-specific implementation and calibration data provided the reference material necessary to develop native Linux display support for the S6TNMR7 panel.

Original copyright notices and applicable license identifiers are retained in the corresponding source files.

This attribution applies to the identified Samsung-derived components. It does not imply Samsung endorsement of this project or claim Samsung authorship of independently developed Linux DRM, Exynos5420 integration, or device-tree modifications.