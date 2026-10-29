# Porting to 7.2.13

> **Done:** the port followed this plan. See [[Linux 7.2.13|Linux-7.2.13]]
> for the result, and for where it differed (fsl_ssi instead of imx-ssi,
> a new keypad-port GPIO driver, the pwm-imx1 rework, an mxc_nand fix).
> This page is kept as the background.

Linux 7.2.13 is a stable release from 26 October 2026. Moving these
drivers there is not a simple rebase. **Mainline dropped i.MX21 support
right after 5.9**, so the board file and several drivers it depends on no
longer exist. This page lists what is gone, what survives, and a
suggested plan.

> Most API details below come from knowledge of upstream as of the 6.x
> series. Items marked **(verify)** should be checked against a 7.2.13
> tree before relying on them.

## What upstream removed (5.10 / 5.11)

| Removed | When | Notes |
|---|---|---|
| i.MX21 SoC and board files (`mach-mx21ads.c`, `mm-imx21.c`, …) | commit `4b563a066611` "ARM: imx: Remove imx21 support", 5.11 cycle | Rationale: i.MX21 was never converted to device tree, and only one board was supported. The commit invited DT support patches. |
| `drivers/clk/imx/clk-imx21.c` | "clk: imx: imx21: Remove clock driver", Sept 2020 (5.10 cycle) | The 5.9 version already has a DT entry point: `CLK_OF_DECLARE(..., "fsl,imx21-ccm", mx21_clocks_init_dt)` |
| `drivers/usb/host/imx21-hcd.c` (+ `imx21-dbg.c`) | "usb: host: imx21-hcd: Remove the driver", Nov 2020 | The Chumby's three USB ports (Wi-Fi, USB sticks) depend on it |
| `include/linux/platform_data/usb-mx2.h` | 2021 | imx21-hcd's platform data |
| i.MX21 pinctrl driver | after the SoC removal | pinctrl-imx1-core, which i.MX1 and i.MX27 use, survives **(verify)** |

i.MX27 is the nearest surviving relative. It is ARM926, DT-only
(`imx27.dtsi`, `mach-imx27.c`), and shares most of its IP blocks with the
i.MX21: AVIC, GPT, GPIO, CSPI, UART, LCDC, SSI, AUDMUX, DMA, NFC and
WDOG.

## What survives

In 5.9 these drivers already match `fsl,imx21-*` compatibles, and i.MX27
keeps them in use **(verify each in 7.2.13)**:

| Block | Driver | 5.9 compatible |
|---|---|---|
| UART | `serial/imx.c` | `fsl,imx21-uart` |
| GPIO | `gpio-mxc.c` | `fsl,imx21-gpio` |
| CSPI | `spi-imx.c` | `fsl,imx21-cspi` |
| DMA | `dma/imx-dma.c` | `fsl,imx21-dma` |
| LCDC | `fbdev/imxfb.c` | `fsl,imx21-fb` |
| NAND | `mtd/nand/raw/mxc_nand.c` | `fsl,imx21-nand` |
| Watchdog | `imx2_wdt.c` | `fsl,imx21-wdt` |
| AUDMUX | `sound/soc/fsl/imx-audmux.c` | `fsl,imx21-audmux` |
| SSI | `sound/soc/fsl/imx-ssi.c` | `fsl,imx21-ssi` (verify) |
| PWM | `pwm/pwm-imx1.c` | `fsl,imx1-pwm` (check that the i.MX21 PWM is register-compatible, which it is in 5.9) |
| Timer | `clocksource/timer-imx-gpt.c` | i.MX21 GPT match (verify) |
| Interrupts | mach-imx AVIC (`fsl,avic`) | used by i.MX27 |

## Suggested plan

Bring the i.MX21 back as a **device-tree** platform and turn the board
file into a `.dts`. Reviving the board file isn't recommended: the
non-DT `mach-imx/devices/` infrastructure has largely been removed along
with the board files **(verify)**.

1. **The SoC.**
   - Add a DT machine for the i.MX21 (`fsl,imx21`), modelled on
     `mach-imx27.c`: AVIC init, `mxc_set_cpu_type`, and the i.MX21 SoC-ID
     constants if they were dropped.
   - Restore `clk-imx21.c` with its DT entry point, and its
     `dt-bindings/clock/imx21-clock.h` if that was removed.
   - Add the clock lookups this board needed: KPP, SSI1/SSI2 (`imx-ssi.0`
     and `.1`), the PWM (`ipg`/`per`), and a NULL-con_id lookup for the USB
     host (see patch 1). In DT these become `clocks` and `clock-names` on
     each node.
   - Restore the i.MX21 pinctrl driver on top of pinctrl-imx1-core.
   - Write `imx21.dtsi`, starting from `imx27.dtsi`: the same addresses for
     most blocks, but the i.MX21 has its own memory map and IRQ numbers.
     5.9's `arch/arm/mach-imx/mx21.h` is the reference.
2. **Boot.** Chumby's boot loader passes ATAGs and machine number 851,
   and no DTB. Use `CONFIG_ARM_APPENDED_DTB` and `CONFIG_ARM_ATAG_DTB_COMPAT`
   (for the command line and memory), and append the DTB to the zImage. With
   an appended DTB the kernel matches the machine by compatible, so the
   MX21ADS machine number no longer matters.
3. **USB host.** Restore `imx21-hcd` from 5.9/5.10 and port it to the
   current HCD and DMA APIs. Add a DT match, `fsl,imx21-usb`, with
   properties for what `mx21_usbh_platform_data` carried: the transceiver
   mode per port (all `TXDIF_RXDIF` here) and the ports enabled (host1,
   host2, OTG-as-host). This is the largest piece of the port.
4. **The board's `.dts`**, translating `mach-chumby-classic.c`:
   - **Pins:** every `chumby_pins[]` entry goes into a pinctrl group.
   - **Panel:** an imxfb node with `display-timings` (the values on the
     driver page), `fsl,pcr`, `fsl,lpccr = <0x00a903c0>`, and
     `lcd-supply` from a `regulator-fixed` switched by keypad column 2.
   - **Keypad port as GPIO:** gpio-mmio's DT support only binds specific
     compatibles **(verify whether 7.2 has a generic one)**. Otherwise
     write a ~50-line `gpio-imx21-kpp` driver: 16 lines over KDDR/KPDR,
     with KPCR = 0.
   - **Button:** `gpio-keys-polled`, row 0, active low, `KEY_ENTER`, 20 ms.
   - **Backlight:** a `pwm-backlight` node on the PWM. Check `pwm-imx1`
     in 7.2 before reusing the 5.9 workarounds: by now it may implement
     `.apply` with proper polarity and set PWMC and PWMP itself, which
     would make the descending level table and the board's PWM setup
     unnecessary.
   - **SPI3:** a TSC2100 node: `spi-max-frequency = <8000000>`, `spi-cpha`
     (mode 1), the interrupt from GPIO PE19 (falling edge), and a binding
     YAML for `ti,tsc2100`.
   - **SPI1:** `cs-gpios = <&gpio4 28 GPIO_ACTIVE_LOW>, <&gpio4 27
     GPIO_ACTIVE_LOW>` (the card decodes them), a `kionix,kxp74` node on
     CS 0 with `spi-cpol` and `spi-cpha`, and optionally an `atmel,at25`
     EEPROM on CS 1. In DT the board file's `dev_id = "spi0"` subtlety
     goes away.
   - **Sound:** the SSI1 and AUDMUX nodes, plus a sound node for the
     machine driver with an `ssi-controller` phandle, an `audio-codec`
     phandle, the speaker GPIO (column 4, active low) and the MCLK rate.
     `imx-audmux` can take its port configuration from DT
     (`fsl,audmux-port`) **(verify)**. That would move the AUDMUX values out
     of the machine driver: SSI1 TX clock and FS from the SSI2 pins, RX from
     its own.
5. **The drivers themselves.** These need small updates for API changes
   since 5.9. All are **(verify)** against the 7.2.13 tree:
   - **Every platform/SPI driver:** `.remove` returns `void` (the
     `remove_new` transition finished in 6.x). Add `of_match_table`s.
   - **MFD core:** add `of_match_table` (`ti,tsc2100`). Keep the
     single-transfer `reg_read`/`reg_write`: it's needed on real hardware,
     not just in QEMU (see the testing page).
   - **Touch:** add DT matching on the cell via `of_compatible` in
     `mfd_cell`, or keep using the parent's IRQ. Optionally use
     `touchscreen_parse_properties()` for axis inversion and calibration.
   - **ASoC codec:** `non_legacy_dai_naming` was removed and is now the
     default.
   - **ASoC machine driver:**
     - `asoc_rtd_to_codec()`/`asoc_rtd_to_cpu()` are now
       `snd_soc_rtd_to_codec()`/`snd_soc_rtd_to_cpu()`.
     - `SND_SOC_DAIFMT_CBM_CFM` is now `SND_SOC_DAIFMT_CBP_CFP` (codec is
       clock and frame provider).
     - Get the SSI and codec from DT phandles instead of fixed names.
   - **imx-ssi:** check whether 7.2 still registers both the FIQ and DMA
     PCMs on one device. If it does, patch 7 still applies; consider
     sending it upstream.
   - **IIO:** little has changed for a direct-mode, raw-only driver. Use
     `spi_get_device_match_data()`/`device_get_match_data()` for the name
     once it has an OF table.
   - **SPI:** `spi->chip_select` is now `spi_get_chipselect(spi, 0)`.
     These drivers don't touch it.
   - **GPIO:** drop the legacy integer-GPIO calls (`gpio_to_irq`) and use
     DT interrupts and `gpiod`.
6. **Config.** Check that ARMv5 (`ARCH_MULTI_V5`, ARM926) is still
   supported in 7.2 **(verify)**. Start from `imx_v4_v5_defconfig` plus
   the fragment on the driver page, with `MACH_CHUMBY_CLASSIC` replaced by
   the new i.MX21 DT option.

## Order of work

To get a booting console fastest:
1. SoC: clk, AVIC, GPT, UART, pinctrl, plus the appended DTB.
2. GPIO, then SPI, then the TSC2100 touchscreen, which proves interrupts
   and SPI.
3. LCDC, then the backlight.
4. NAND.
5. Sound: DMA, SSI, AUDMUX, codec.
6. Accelerometer.
7. USB host, the largest job. Wi-Fi (rt73usb) depends on it.

The same QEMU machine works for each step: its CSPI, GPIO, LCDC, PWM,
DMA, SSI, AUDMUX and keypad models aren't tied to a kernel version, and
the tests on [[Testing in QEMU|Testing-in-QEMU]] can be reused unchanged
once the userspace paths match.

## Sources

- "ARM: imx: Remove imx21 support" (4b563a066611): https://git.zx2c4.com/linux-dev/log/arch/arm/mach-imx/mm-imx21.c?showmsg=1
- "clk: imx: imx21: Remove clock driver": https://git.zx2c4.com/linux-dev/log/drivers/clk/imx/clk-imx21.c?showmsg=1
- "usb: host: imx21-hcd: Remove the driver": https://git.zx2c4.com/linux-dev/log/drivers/usb/host/imx21-hcd.c
- Linux 7.2.13 release: https://news.tuxmachines.org/n/2026/10/27/Stable_kernels_Linux_7_2_13_and_Linux_6_18_59.shtml
