# Linux kernel for the Chumby Classic

neochumby's sideload image runs Linux 7.2.13 with board support for the
**Chumby Classic** (hardware
3.8): a Freescale **i.MX21** (ARM926EJ-S, ARMv5, no FPU) with 64 MiB of
SDRAM, 64 MiB of small-page NAND, a 320x240 TFT, a TI TSC2100 touchscreen
controller and audio codec, a Kionix accelerometer and a top button.

The stock firmware runs Linux 2.6.16 ("2.6.16-csb", firmware 1.7.1). The
work here brings the board up on **Linux 5.9.16**, the last mainline
release with i.MX21 board-file support, and every driver uses its standard
Linux subsystem (evdev, ALSA/ASoC, IIO, backlight) instead of the stock
kernel's `/proc` and character-device interfaces.

**7.2.13.** The board now also runs on Linux 7.2.13, with the i.MX21
brought back as a device-tree platform: see [[Linux 7.2.13|Linux-7.2.13]].
The sideload image builds 7.2.13; the 5.9.16 series below stays in
`dist/patches/linux/5.9.16/` for reference.

## Pages

- [[Linux 7.2.13|Linux-7.2.13]]: the 13-patch series on 7.2.13, the device
  tree, and what changed from 5.9.16.

- [[Drivers (5.9.16)|Drivers-5.9.16]]: every driver that was added or
  wired up, with the hardware facts behind it and where each one came from
  in Chumby's GPL source.
- [[Testing in QEMU|Testing-in-QEMU]]: how each driver was checked in the
  `chumby-classic` QEMU machine, and the bugs that testing found.
- [[Porting to 7.2.13|Porting-to-7.2.13]]: what changed upstream since 5.9
  (i.MX21 support was removed in 5.10 and 5.11), and a plan for carrying
  these drivers forward.

## Status at a glance (5.9.16)

| Hardware | Linux interface | Driver | Checked in QEMU |
|---|---|---|---|
| Board (pins, clocks, panel, USB, SPI, sound wiring) | board file `mach-chumby-classic.c` | new | yes |
| Touchscreen (TSC2100 on CSPI3) | evdev `tsc2100_ts` | new: MFD core + `tsc2100_ts` | yes: positions, pressure, release |
| Audio codec (TSC2100 over SSI1) | ALSA card `TSC2100` | new: ASoC codec + i.MX21 machine driver | yes: an 8 s tone captured intact, in real time |
| Speaker mute (keypad column 4) | DAPM "Speaker" widget | machine driver | yes: unmuted only while playing |
| Top button (keypad row 0) | evdev `chumby-button` (`KEY_ENTER`) | `gpio-keys-polled` | yes |
| Backlight (PWM on PE5) | `/sys/class/backlight/pwm-backlight` | `pwm-backlight` + `pwm-imx1` | yes: PWM sample register per level |
| Accelerometer (Kionix, on CSPI1) | IIO `kxp74` | new | yes: three axes against set values |
| USB host (3 ports) | USB core | `imx21-hcd`, newly registered | yes: a USB stick reads and writes byte-exact |
| Panel 320x240 16 bpp | fbdev | `imxfb` | yes: screenshot |

The kernel patches are a 7-patch series against `v5.9.16`, listed on the
driver page. They live in `dist/patches/linux/5.9.16/`, with their config
in `dist/board/chumby-classic/linux.fragment`, and `dist/build` applies
them. The defconfig fetches the kernel by version
(`BR2_LINUX_KERNEL_CUSTOM_VERSION`), so Buildroot applies that folder to
5.9.16 only. A different kernel version would need its own folder.

After changing a patch, run Buildroot's `linux-dirclean` in the build
volume first, because Buildroot doesn't re-apply changed patches to a
kernel it has already extracted.

Unverified details are marked as such on the driver
page; the biggest are the accelerometer's exact part number and the
codec's MCLK, neither of which the stock source states outright.
