# Linux 7.2.13

Mainline removed the i.MX21 after 5.9 because it had never been converted
to device tree. The 7.2.13 series brings it back as a **device-tree**
platform, like the i.MX1 and i.MX27, and carries the Chumby Classic's
drivers forward. The board file becomes `imx21-chumby-classic.dts`.

The patches are in neochumby's `dist/patches/linux/7.2.13/` (PR #82).
`dist/build` still builds 5.9.16 by default; `NEOCHUMBY_DIST_KERNEL=7.2.13
dist/build OUT` builds 7.2.13 (`chumby_classic_linux7_defconfig`,
`linux7.fragment`), with the DTB appended to the zImage. The default stays
5.9.16 until 7.2.13 has run on real hardware. The 7.2.13 fragment also
turns off `MEDIA_SUPPORT`: 7.2's `imx_v4_v5_defconfig` would
otherwise put about 150 DVB/tuner modules in the initramfs. The kernel
branch is `neochumby-7.2` on top of `v7.2.13`.

## The series

| # | Patch | What |
|---|---|---|
| 1 | `ARM: imx: add device-tree support for the i.MX21` | `SOC_IMX21` and `mach-imx21.c`, a DT machine like `mach-imx1.c` |
| 2 | `clk: imx: bring back the i.MX21 clock driver` | `clk-imx21.c`, DT entry point only (upstream removal: 805837740d01) |
| 3 | `pinctrl: imx: bring back the i.MX21 driver` | `pinctrl-imx21.c` on pinctrl-imx1-core (removal: 8d1e4f90ce44) |
| 4 | `dmaengine: imx-dma: bring back i.MX21 support` | `fsl,imx21-dma`: the i.MX27's DMA without hardware chaining (removal: 39dc2a4929f7) |
| 5 | `pwm: imx1: program the period and divider, and fix the duty cycle` | see [Backlight](#backlight) |
| 6 | `gpio: add the i.MX21 keypad port as GPIO` | `gpio-imx21-kpp.c`, new |
| 7 | `usb: host: imx21-hcd: revive the driver for the device-tree i.MX21` | `fsl,imx21-usbh` (removal: e625f3dede4a) |
| 8 | `mfd: add the TI TSC2100 SPI core` | `ti,tsc2100` |
| 9 | `Input: add the TSC2100 touchscreen` | |
| 10 | `ASoC: add the TSC2100 codec and an i.MX21 machine driver` | `ti,tsc2100-codec`, `chumby,imx21-tsc2100-audio`, on `fsl_ssi` |
| 11 | `iio: accel: add the Kionix KXP74` | `kionix,kxp74` |
| 12 | `ARM: dts: imx: add the i.MX21 and the Chumby Classic` | `imx21.dtsi`, `imx21-chumby-classic.dts` |
| 13 | `mtd: rawnand: mxc: accept a lone wait for ready` | fix to an existing driver |

Every new compatible has a binding YAML. They have **not** been run
through `dt_binding_check`, because the build container has no dtschema.

## Booting

Chumby's boot loader (and the kernel sideloader) pass ATAGs and machine
number 851, with no device tree. The kernel has `ARM_APPENDED_DTB` and
`ARM_ATAG_DTB_COMPAT`. The DTB is concatenated onto the zImage (Buildroot's
`BR2_LINUX_KERNEL_APPENDED_ZIMAGE`), and the decompressor merges the ATAGs'
command line, memory and initrd into it. The machine is matched by
`fsl,imx21`, so the machine number no longer matters, and no board
code remains.

## What changed from 5.9.16

- **Pins.** `mach-chumby-classic.c`'s `chumby_pins[]` became pinctrl
  groups. Each entry was converted mechanically from the 5.9 `iomux-mx21.h`
  encoding to `fsl,pins = <pin mux_id pull-up>`, with the same direction,
  output and input configuration and pull-ups.
- **Keypad port.** The 5.9 board drove it as a `basic-mmio-gpio` chip with
  board code that cleared KPCR. That is now a small driver,
  `fsl,imx21-kpp-gpio`: rows are lines 0-7 and columns lines 8-15. The
  columns the stock kernel drives high are gpio-hogs (Wi-Fi on, unused
  columns). LCD_PWRON belongs to a `regulator-fixed` and SPK_OFF to the
  sound card.
- **Audio.** `imx-ssi` no longer exists, and the i.MX21 SSI is driven by
  `fsl_ssi` (`fsl,imx21-ssi`). It registers only a dmaengine PCM, so 5.9's
  patch 7 (FIQ vs DMA PCM) is gone. The SSI's DMA channels must be named
  `rx` and `tx`: the dmaengine PCM looks them up by those names.
  `imx27.dtsi`'s `rx0/tx0/rx1/tx1` would silently fall back to the wrong
  request line. The AUDMUX routing stays hard-coded in the machine driver,
  because it uses two peripheral ports, which `fsl,mux-int-port` and
  `fsl,mux-ext-port` can't express.
- **USB host.** The driver now enables its AHB clock itself (5.9's board
  code did that), takes its port configuration from DT properties (all
  optional, defaulting to this board's), and fixes two teardown bugs from
  5.9.
- **Backlight.** <a name="backlight"></a>5.9's `pwm-imx1` relied on the boot loader for
  the period and divider, and wrote PWMS = PWMP − duty. The output is high
  for PWMS cycles, so that was inverted, and the 5.9 board worked around it
  with a descending level table. That workaround breaks in 7.2:
  pwm-backlight keeps a PWM that has no enable GPIO running at duty 0 for
  brightness 0, which the inverted driver turned into full brightness.
  `pwm-imx1` now programs the period from PERCLK1 (CLKSEL and the
  prescaler) and PWMS as the duty cycle. The DT asks for the stock period
  (PWMP 0xfffc at PERCLK1/2, 2.956 ms), and brightness b is b % duty.
- **LCD supply.** imxfb switches its `lcd` supply only through the LCD
  class, which nothing does at boot. So the regulator core turned the
  panel's power off as unused at late init ("LCD: disabling"). The
  regulator is now `regulator-always-on`. 5.9's board file had the same
  latent problem; QEMU doesn't model the panel's power, so nothing showed
  it.
- **NAND.** Small-page chips (the Chumby's 64 MiB Hynix) wait for ready
  after every page read with an operation of only a WAITRDY instruction.
  `mxc_nand`'s op parser had no pattern for it, which raised a WARN on every
  read. Patch 13 accepts it.

## Tested in QEMU

All 31 checks of the driver test pass, on the image `dist/build` produces, on the `chumby-classic` machine
(qemu-chumby stable), the same checks as on 5.9.16
([[Testing in QEMU|Testing-in-QEMU]]), plus a framebuffer check:

- touch at four positions, with pressure and release
- button press and release
- USB stick: enumerates as `sda`, reads byte-exact, and a write lands in
  the image
- accelerometer, three axes at three settings, within one count
- backlight: PWMP 0xfffc, PWMS = PWMP × b / 100 at 100/50/10/1 %, and 0 %
  drives the output low
- audio: an 8 s 400 Hz tone through `/dev/dsp`, captured intact in real
  time, with the speaker unmuted only while playing
- fb0 at 320x240, 16 bpp, and a screendump
- no warnings and no probe failures in the boot log

The test changes for 7.2: the backlight is `/sys/class/backlight/backlight`
(the DT node's name), and brightness 0 is checked as "output low" rather
than "PWM disabled" (see above).

## Open

- **Real hardware.** Everything above was checked in the emulator only.
- **Sideloader payload size.** The kernel sideloader's container must fit
  below 0xc2700000 (`mkpayload.py` `LIMIT`, 7 MiB), with the initramfs at
  0xc2800000. The 5.9.16 zImage with the drivers is already 7.9 MB, and
  7.2.13's is larger. The flashed and recovery paths are unaffected; the
  sideloaded path needs a new layout.
- **Bindings.** Run `dt_binding_check` and `dtbs_check` somewhere with
  dtschema.
- **Upstream.** Patches 5 and 13 fix existing drivers and could go
  upstream as they are. The SoC revival (1-4, 6, 7, 12) would need an
  upstream user, and this board would be it.
