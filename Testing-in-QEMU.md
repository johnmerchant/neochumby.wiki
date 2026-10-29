# Testing in QEMU

Every driver was tested on the `chumby-classic` machine from
[qemu-chumby](https://github.com/johnmerchant/qemu-chumby) (QEMU 11.1.2
plus patches), always booted with `-nic none`. The final run used a
build that models the DMA controller, SSI and AUDMUX, a TSC2100 that plays
to `-audiodev`, the PWM-driven backlight, the keypad lines and a KXP74 on
CSPI1.

```sh
qemu-system-arm -M chumby-classic,audiodev=snd0 \
  -audiodev wav,id=snd0,path=capture.wav -nic none \
  -kernel zImage -append "console=ttymxc0,115200 rdinit=/init" \
  -serial unix:serial.sock,server=on,wait=off \
  -qmp unix:qmp.sock,server=on,wait=off \
  -display none -monitor none -no-reboot -icount shift=auto,sleep=off
```

## What was checked

| Driver | Test | Result |
|---|---|---|
| Probing | `dmesg`: no driver errors | pass |
| Touch | taps at (160,120), (0,0), (319,239) and (80,200) through QMP; decode `struct input_event` from `/dev/input/event1` | X/Y match the expected ADC values exactly (e.g. 2053,2039), pressure > 0 while pressed, 0 and `BTN_TOUCH` 0 on release |
| Button | press and release over QMP | `KEY_ENTER` 1, then 0 |
| Accelerometer | set the model's x/y/z in milli-g over QMP, read `in_accel_*_raw` | all three axes within 1 count, e.g. (1000, −500, 0) mg reads (2867, 1638, 2048) |
| Backlight | `brightness` 100/50/10/1/0, then read PWMC/PWMS/PWMP | PWMS = PWMP × b / 100, and 0 disables the PWM |
| Audio | an 8 s 400 Hz square wave (8 kHz U8 mono) through OSS `/dev/dsp` | 8.0 s of a ~400 Hz tone captured, playback takes 8 s, speaker unmuted only while playing |
| Panel | screenshot | 320x240, correct colours |
| USB host | a 4 MiB `usb-storage` stick with a known pattern: enumerate, `md5sum /dev/sda`, write a block from the guest | enumerates as `sda`, reads back byte for byte, and the write lands in the image on the host |

Notes:
- busybox `od` can't read an evdev node directly ("read error"). Capture
  with `cat /dev/input/eventN > file &` and run `od` on the file.
- With `-audiodev wav` QEMU may leave the RIFF size fields at 0. Read the
  samples after the 44-byte header.

## Bugs the emulator found

Each of these would also have broken real hardware:

1. **TSC2100 reads returned 0.** Command and data went out as two SPI
   transfers, and the CSPI released chip select between them. The fix is
   one 2-word transfer per register access in the MFD core.
2. **The accelerometer read 0.** The chip-select GPIO lookup used the
   CSPI platform device's name, but the SPI core looks up `cs` GPIOs for
   the controller device (`spi0`).
3. **The first playback oopsed** (`dmaengine_pcm_hw_params`, NULL DMA
   channel). imx-ssi's FIQ PCM and DMA PCM both bound to the card and
   clobbered each other's runtime data. Fixed by patch 7.
4. **USB host never probed**, because of a missing NULL-con_id clock lookup
   for `imx21-hcd`. The backlight didn't probe either: without "full
   constraints", a non-DT regulator lookup can't fall back to a dummy.

## QEMU fixes for the USB host model

Linux 5.9's `imx21-hcd` needed two changes to the machine's USB host model
(`hw/usb/hcd-imx21.c`). Both were handed to the qemu-chumby maintainer:

1. An `ETDDMACHANLCLR` write also clears that ETD's `ETDDMAEN` bit. The
   driver sets `ETDDMAEN` by read-modify-write, and the model's
   toggle-on-1 semantics turned a stale enable off, so IN data went to
   DMEM instead of memory.
2. Control, bulk and interrupt ETDs start on the next 1 ms frame. The
   driver enables the next control stage from its interrupt handler, then
   acknowledges the interrupt status it read on entry. A transfer that
   completed synchronously had its done interrupt wiped.

## Not covered by the emulator

The emulator can't show that the hardware facts are right, only that the
drivers drive the modelled hardware consistently. To check on a real board:
- the codec's MCLK and audio quality
- the accelerometer's part number and scale
- the backlight's electrical polarity
- whether the KXP74's control byte really enables it
