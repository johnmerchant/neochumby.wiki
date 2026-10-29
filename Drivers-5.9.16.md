# Drivers (5.9.16)

The series, oldest first, against `v5.9.16`:

| # | Patch | What |
|---|---|---|
| 1 | `ARM: imx21: add CSPI3 and the keypad, SSI, PWM and USB host clock lookups` | SoC plumbing 5.9 lacked |
| 2 | `mfd: add the TI TSC2100 SPI core` | `drivers/mfd/tsc2100.c`, `include/linux/mfd/tsc2100.h` |
| 3 | `Input: add the TSC2100 touchscreen` | `drivers/input/touchscreen/tsc2100_ts.c` |
| 4 | `ASoC: add the TSC2100 codec and an i.MX21 machine driver` | `sound/soc/codecs/tsc2100.c`, `sound/soc/fsl/imx-tsc2100.c` |
| 5 | `iio: accel: add the Kionix KXP74` | `drivers/iio/accel/kxp74.c` |
| 6 | `ARM: imx21: add the Chumby Classic` | `arch/arm/mach-imx/mach-chumby-classic.c` |
| 7 | `ASoC: fsl: imx-ssi: don't register the FIQ PCM on a DMA board` | fix to an existing driver |

Config on top of `imx_v4_v5_defconfig`:

```
# CONFIG_MACH_MX21ADS is not set
CONFIG_MACH_CHUMBY_CLASSIC=y
CONFIG_MFD_TSC2100=y
CONFIG_TOUCHSCREEN_TSC2100=y
CONFIG_SND_SOC_TSC2100=y
CONFIG_SND_SOC_IMX_TSC2100=y
CONFIG_GPIO_GENERIC_PLATFORM=y
CONFIG_KEYBOARD_GPIO_POLLED=y
CONFIG_BACKLIGHT_PWM=y
CONFIG_KXP74=y
```

Hardware facts come from Chumby's published GPL source for the stock
kernel (`linux-2.6.16`, firmware 1.7.1). The files cited below are paths
inside that tree.

---

## Board file: `mach-chumby-classic.c`

**Machine number.** Chumby's boot loader enters the kernel as an MX21ADS
(machine type 851, ATAGs, no device tree). The board file therefore uses
`MACHINE_START(MX21ADS, ...)`, and Kconfig makes `MACH_CHUMBY_CLASSIC`
depend on `!MACH_MX21ADS`, because two machine records with one number
can't coexist.

**Panel** (`drivers/video/imxfb.c`, the `chumby_hwversion == 0x38` branch):
stock hard-codes PCR `0xcad80084`, HCR `0x0800133e`, VCR `0x10001204` and
PWMR `0x00a903c0`. 5.9's imxfb writes HCR as `(hsync_len - 1,
right_margin - 1, left_margin - 3)` and VCR as `(vsync_len, lower_margin,
upper_margin)`, so the equivalent mode is:

| | value |
|---|---|
| resolution | 320x240, 16 bpp |
| pixclock | 150376 ps (6.65 MHz; stock: LSCLK 33.25 MHz / 5) |
| hsync / right / left | 3 / 20 / 65 |
| vsync / lower / upper | 4 / 18 / 4 |
| PCR flags | TFT, COLOR, FLMPOL, LPPOL, OEPOL, SCLKIDLE, SCLK_SEL |

The LCD's power is a fixed regulator switched by LCD_PWRON (keypad
column 2). It's registered before imxfb because 5.9's non-DT regulator
lookups can't defer.

**Keypad port as GPIO.** The stock board (`arch/arm/mach-imx/mx21ads.c`)
doesn't use the keypad port as a keypad. Its columns drive power switches
and its rows are inputs. It is exposed as a 16-bit `basic-mmio-gpio` chip
(`chumby-kpp`: rows 0-7, columns 8-15) over KPDR/KDDR:

| Pin | Use | Polarity |
|---|---|---|
| row 0 | top button | low = pressed |
| row 3 | headphone detect (not yet wired up) | low = plugged in |
| column 0 | WIFI_ON | high = on |
| column 2 | LCD_PWRON | high = on |
| column 4 | speaker shutdown | high = muted |

`imx_keypad` (`KEYBOARD_IMX`) **must not** be used on this board: it
rewrites every column while scanning, which would toggle Wi-Fi, the LCD
and the speaker. The KPP also has no key interrupt for a single row, so
the button is `gpio-keys-polled` (20 ms). At boot all columns are driven
high. That keeps Wi-Fi on, and the stock board only keeps it on through a
typo (`KPP_KPDR |= 400`, decimal).

**USB host.** There are three ports: host 1 (PB25-31), host 2 (PD19-24,
the AIN/AOUT mux) and the OTG port used as a host (PC8-13). All three are
differential TX and RX (`HOSTXCVR_TD_RD`). 5.9 had `imx21-hcd` but nothing
registered it for this board. The driver asks for its clock with a NULL
con_id, which clk-imx21 lacked, and its AHB clock has to be kept on by the
board.

**Other.** UART1 is the console and UART3 talks to the crypto processor.
NAND is `mxc_nand` (8-bit, hardware ECC). The watchdog is `imx2-wdt`.

## TSC2100 core: `drivers/mfd/tsc2100.c`

The TSC2100 is one SPI device holding both the touchscreen and the audio
codec. The core owns the SPI device and a regmap, and registers two cells,
`tsc2100-ts` and `tsc2100-codec`. A regmap register is the chip's own SPI
address, `TSC2100_REG(page, reg) = page << 11 | reg << 5`.

SPI is mode 1, 16-bit words, chip select active low. The stock driver
programs `SSP_PHA1 | SSP_POL0 | SSP_WS(16)` (`drivers/mfd/chumby-tsc2100.c`,
`spi_init()`).

**Important:** a register access must be **one SPI transfer**, with the
command word and data word in one chip-select frame. regmap's SPI bus and
`spi_write_then_read()` send them as two transfers, and spi-imx runs each
transfer as a separate exchange that releases chip select in between. The
reads then come back as 0. The core therefore uses `regmap_config.reg_read`
and `reg_write` and does one 2-word `spi_sync_transfer()` per access.

## Touchscreen: `drivers/input/touchscreen/tsc2100_ts.c`

- The input device is named `tsc2100_ts`, as on stock, with `BTN_TOUCH` and
  ABS X, Y and pressure, each 0-4095.
- The pen interrupt is PINTDAV on GPIO PE19 (stock `PENIRQ IRQ_GPIOE(19)`),
  falling edge. STATUS is set so that PINTDAV signals the pen only, not
  finished conversions.
- A threaded handler converts X (mode 3), Y (mode 4) and Z1/Z2 (mode 5) one
  at a time under host control, every 10 ms while the pen is down, as
  tsc2007 does.
- The ADC is set to 12-bit, a mean of 4, a 1 MHz clock and 500 us
  settling, as stock (`TSC2100_ADC_DEFAULT`).
- Pressure is `Z1 * 4096 / Z2`, clamped and never 0 while touched; it is 0
  on release. Stock reported a fixed fake pressure (`ersatz[]`).
- Raw ADC values are reported uncalibrated, and calibration belongs in
  userspace. On hardware 3.8, stock reports X and Y unswapped.

## Audio: `sound/soc/codecs/tsc2100.c` + `sound/soc/fsl/imx-tsc2100.c`

From `drivers/mfd/chumby-tsc2100.c`:
- The codec is the **TSC2100**. `sound/arm/imx21-wm8731.c` exists in the
  tree, but `CONFIG_SND_IMX21_WM8731` is off.
- The interface is **SSI1** (`imx-ssi.0`) in I2S, 16-bit, with **the TSC2100
  as master** (CONTROL3 bit 11, SSI `I2S_MODE_SLAVE`). The frame is 4 slots
  of 16 bits, using slots 0 and 2.
- **AUDMUX:** SSI1 takes its TX clock and frame sync from the SSI2 pins
  (PC24-27), and RX from its own pins (PC20-23).
- **PLL** (P = 1). For 16 MHz MCLK: 48 kHz is J=6, D=1440 and 44.1 kHz is
  J=5, D=6448. For 12 MHz: J=8, D=1920 and J=7, D=5264. CONTROL3 bit 13 = 1
  for 44.1 kHz, the opposite of tlv320aic26.
- **MCLK** is 16 MHz on hardware 1.6 and later. That is inferred: stock
  tells the two apart by `CSCR & CSCR_MCU_SEL`. It's a module parameter,
  `snd-soc-imx-tsc2100.mclk=`. CLKO (PF15, CLK48M) goes to the crypto
  processor, not the codec.
- **Speaker:** keypad column 4, active low. A DAPM "Speaker" widget drives
  it, so the speaker is unmuted only while a stream runs. The `mx21ads.c`
  comment "CPU_AUD_ENA 1 for on" is contradicted by both drivers that
  actually run (`chumby_sense1_v38.c`, `chumby-tsc2100.h`).

**Fix to `imx-ssi.c` (patch 7).** The SSI driver registers both a FIQ PCM
and a dmaengine PCM on the same device. Both bind to a card that names the
SSI as its platform, and each keeps its state in `runtime->private_data`.
The FIQ PCM's open overwrote the dmaengine PCM's, and the first playback
oopsed in `dmaengine_pcm_hw_params` on a NULL channel. Boards that set
`IMX_SSI_DMA` now get only the DMA PCM. This is probably worth sending
upstream if it's still present.

Not yet done: headphone detect (keypad row 3, which has no IRQ, so it
would need polling or a jack GPIO), and a capture input mux. Stock writes
ADCIN = 2 ("single-ended AUX"), but the 1.2 tree uses 3, so it is
unconfirmed.

## Backlight: `pwm-backlight` on `pwm-imx1`

From `drivers/char/chumby_sense1_v38.c`:
- The backlight is **the i.MX21 PWM on PE5** (PWMO). It is not the LCDC's
  contrast PWM and not a keypad column.
- PWMP is 0xfffc, the clock is PERCLK1 / 2, and brightness is proportional
  to PWMS.
- The stock minimum is about 1%, and it never switches the PWM off.

5.9's `pwm-imx1` has these limitations:
- It only rewrites PWMS, and depends on the boot loader for PWMC and PWMP.
  The board sets them up as stock does.
- It writes PWMS = PWMP − PWMP·duty/period, inverted relative to stock,
  and has no polarity support. The board therefore gives `pwm-backlight` a
  descending level table.
- It computes `max * duty_ns` in 32 bits, so the nominal period is 65536
  ns.
- It writes PWMS before enabling its clocks, so the board keeps the PWM
  clock on.

Brightness 1-100 maps to PWMS = PWMP × b / 100, and 0 disables the PWM.

## Accelerometer: `drivers/iio/accel/kxp74.c`

From `drivers/char/chumby_accel.c`:
- The source only says "Kionix". **KXP74** is inferred from the command
  protocol and is unconfirmed.
- It sits on **CSPI1**, SPI mode 3, at about 1 MHz.
- Chip select is decoded on the sensor card from two GPIOs, PD28 (SS0) and
  PD27 (SS1). SS0 low with SS1 high selects the accelerometer, and SS0 high
  with SS1 low selects an Atmel AT25080A ID EEPROM.
- In the board these are `cs-gpios` 0 and 1, both active low. **The
  lookup's `dev_id` must be `"spi0"`**, the SPI controller's device, not
  the CSPI's platform device.
- Protocol: the command byte 0x00/0x02/0x01 converts X/Y/Z. The driver
  waits 50 us with CS held, then reads 2 bytes, where the result is the
  12-bit value left-aligned. Writing 0x04 followed by 0x04 enables the part.
- Scale: ratiometric, 0 g at 2048 and ±2.5 g full scale, which is 819.2
  counts per g. This comes from the `GRANGE 2500` comment and is
  unconfirmed against a datasheet.
- It exposes `in_accel_{x,y,z}_raw`, `in_accel_offset` (-2048) and
  `in_accel_scale`, and uses no interrupt.
- The ID EEPROM ("DCID") could be added later as an `at25` device on chip
  select 1.
