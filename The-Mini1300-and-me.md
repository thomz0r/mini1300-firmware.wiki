[Français](Le-Mini1300-et-moi) · **English**

# The Mini1300 and me: why this firmware

## An instrument I have used for years

I have had this Mini1300 for a few years and I use it often: tuning HF antennas, checking cables, adjusting tuners,
small filters. It is a rather well designed unit: a real measurement bridge, a sturdy N connector, a readable
4.3-inch touch screen, a battery, a microSD card, and a rich firmware (sweep, Smith chart, TDR, crystal, L/C meter,
generator, even a voice keyer and a WSPR/FT8 transmitter).

Over time, though, the flaws added up: a few odd readings (a reactance flipping sign for no reason on a badly
mismatched antenna), crashes in some screens, a dated interface with pixelated fonts, and no comfortable way to work
from a computer. The hardware deserved better: it was time to give the product a facelift.

This wiki tells that story: what the instrument can do, its limits, how it compares with today's small VNAs, and
what was fixed and added up to version 2.4.2.

## What is in the box

The Mini1300 is a commercial clone of Yury Kuchura's **EU1KY AA v3** analyzer, an open project built on an
**STM32F746G-Discovery** board. The shipped firmware is **KD8CEC's 1.0A**, which builds on the work of EU1KY and
DH1AKF. The test signal comes from an **Si5351** synthesizer, and the bridge measures reflection on the ANT connector
(S11). A second connector (VNA) allows a simple transmission measurement (S21).

## Limits of the instrument

Knowing these limits is the key to using it well:

- **The Si5351 produces a square wave**, and its fundamental tops out around 200 to 300 MHz depending on the chip
  (the "Oscillator Test" screen in Settings measures it). Above that, the analyzer works on **harmonics** (3rd,
  5th…), which are much weaker. Up to 1300 MHz this is enough to find a resonance or compare two adjustments, but
  accuracy and dynamic range drop sharply in UHF. Take the "1300 MHz" in the name with a pinch of salt: the
  instrument is truly accurate in **HF and low VHF**.
- **Only one full measurement port.** S21 exists, with a simple reference calibration, but this is not a calibrated
  two-port VNA: to characterise a filter or an amplifier precisely, a real VNA does better.
- **Accuracy depends on the OSL calibration.** It must be redone at the end of the cable in use; without it,
  readings drift as frequency rises.
- **Modest speed**: about 50 points per second in a sweep, plenty for tuning an antenna, slow for very fine sweeps.
- **Low output power**, and no isolation between connectors: never measure with a nearby transmitter on the air.

## What about today's small VNAs?

In recent years very cheap VNAs have changed the picture. Orders of magnitude, from the manufacturers' data sheets
(clones vary a lot):

| Instrument | Range | Ports | Stated dynamic range | Notes |
|---|---|---|---|---|
| **Mini1300** | 0.1 – 1300 MHz | S11 + simple S21 | good in HF, weak above ~300 MHz | Si5351, harmonics above 200–300 MHz, large screen, N connector |
| **NanoVNA-H / H4** | 10–50 kHz – 1.5 GHz | 2 ports (S11, S21) | ~70 dB up to 300 MHz, ~60 dB up to 900 MHz, ~40 dB above | also Si5351, harmonics above 300 MHz; very common, many clones |
| **NanoVNA V2 (S-A-A-2, V2 Plus4)** | 50 kHz – 3 to 4.4 GHz | 2 ports | 70 dB without averaging, up to ~90 dB with averaging (< 1 GHz) | ADF4350 synthesizer, fundamental signal, far more accurate in UHF |
| **LiteVNA 62/64** | 50 kHz – 6.3 GHz | 2 ports | > 70 dB below 3 GHz, > 50 dB above | V2 descendant, compact, excellent range for the price |

The takeaways:

- In **HF**, the Mini1300 holds its own: its bridge is good, its N connector is sturdy and its large screen is
  comfortable in the field.
- In **upper VHF and UHF**, a NanoVNA V2 or a LiteVNA is far more accurate, because it generates the signal
  directly instead of using harmonics.
- Above all, the NanoVNAs have a **software ecosystem**: NanoVNA-Saver, port extension, Touchstone export, scripting.
  That is exactly what the Mini1300 lacked, and what version 2 brings to it.

## The work done

It all started with a full backup of the original flash, then rebuilding the 1.0A sources on a Mac and checking that
the rebuilt binary behaved like the original. Then, step by step, each version flashed, read back and tested on the
unit:

### Bug fixes (1.0B)

A code review found several real defects, fixed and proposed upstream:

- **Phase averaging**: phases near ±180° were averaged as plain numbers, giving about 0°; on high-SWR loads the
  reactance could flip sign. Phase is now unwrapped before filtering.
- **OSL calibration interpolation**: at the top of the band the code read one entry past the table and used the
  wrong frequencies.
- **Endless re-measure loop** with no signal, **serial buffer overflow**, spurious `ERROR` replies in the AA-600
  protocol, wrong clamping in the miniVNA emulation, audio flags shared with interrupts without `volatile`, and
  various smaller fixes.

### New interface (1.0D to 1.0F)

Anti-aliased **Roboto** fonts instead of pixelated ones, a new **main menu** with one vivid colour and one icon per
function, rounded buttons, a built-in boot screen. All graphics are generated by Python scripts, so they can be
changed. The 2.0 update extends this theme to the Settings, Quartz, TDR, RF Generator and Snapshots screens, with a
title bar in the function's colour.

### Crashes fixed

Some original screens drew outside the display: an empty rectangle gave a negative size, hence a huge fill that
overwrote the memory next to the screen. Harmless while that memory was unused, this bug crashed the unit
(Single Freq., Find Freq.) once the network used it. Drawing functions are now clipped to the screen.

A final code review fixed a few more things: the network API could lock up when the app abandoned requests, a
small memory overflow in the battery display (present since 1.0A), a full halt when the cable length was set
remotely without an SD card, and requests started by other web sites are now refused. The bugs already present in
the original 1.0A were proposed upstream to the KD8CEC / DH1AKF project.

## Version 2: functions taken from VNAs

The idea behind version 2 is simple: give the Mini1300 what makes the NanoVNAs so handy day to day.

- **NanoVNA-Saver compatibility**: the Mini1300 understands the NanoVNA shell commands (`info`, `sweep`, `scan`,
  `frequencies`, `data`…). NanoVNA-Saver drives it like a NanoVNA for S11 measurements: sweeps, Smith chart, SWR,
  Touchstone export.
- **Port extension (cable compensation)**: enter the length of the cable to the antenna, and the analyzer removes its
  phase shift from every measurement, like the "electrical delay" function of VNAs. You read the antenna itself, not
  cable plus antenna.
- **Ethernet**: the Discovery board has an unused RJ45 jack. Version 2.0 adds a network stack (LwIP), DHCP and the
  name `mini1300.local`. The serial protocol also runs over **TCP, port 5025**: NanoVNA-Saver connects directly,
  with no USB cable.
- **JSON API and desktop app**: rather than a web site inside the firmware, a light API and an app on the computer
  (`tools/mini1300_app.py`, Python with no dependency): sweeps with SWR, R/X, Smith chart and return loss, CSV and
  `.s1p` export, generator, and above all **the Mini1300 screen live**, where a mouse click is a touch on the
  screen. The whole instrument can be driven from the desk.
- **Memory**: calibration tables moved to SDRAM to make room for the network.
- **Audio and PTT over the network**: the app's Audio / PTT tab carries the sound both ways (UDP 5026) and keys the
  transmitter through the PB4 output, with safeties that drop PTT as soon as the stream stops.
- **Fixes from the official EU1KY firmware 1.04**: SD card lock-up in the DMA callbacks, screen buffers in the
  SDRAM heap, BMP header parsing, snapshot screens in the theme colour, `Z RI R 50` Touchstone format.

After 2.0, a few more steps:

- **2.1, no more flicker**: every screen update is drawn in the hidden display layer, then shown at the next
  vertical blanking, with each layer in its own SDRAM bank as in the original EU1KY firmware. Also the EU1KY 1.05 fixes.
- **2.2, cable length and Z0**: the electrical length of an open line in degrees in Single Freq., and a **Line Z0**
  button in the TDR screen that finds the quarter-wave frequency and gives the cable's Z0 and length. Also the audio
  codec loopback removed and an on-screen keyboard fix.
- **2.2-1, more robust**: if the Si5351 hangs the I2C bus, the firmware frees it and retries instead of failing; and
  the Audio DSP screen can be heard from the computer; the OSL calibration becomes a step-by-step assistant
  (instructions, progress, check of each standard, check before saving); the HW calibration is protected by
  backups; the clock is set by NTP, on demand or as soon as the Ethernet is connected.
- **2.2-2**: fixes found by reviewing the code (load value checked during calibration, no saving of an
  out-of-range HW calibration, NTP retried and re-synced every day).
- **2.3, new look**: dark theme and smooth curves on every screen, one bottom bar (Home, Back, ?), and a built-in
  help in English and French on the SD card.
- **2.4.0, updates from GitHub**: help, pictures and certificates downloaded over HTTPS, an orange dot when a new
  firmware is out; calculations reviewed (TDR step response as a running sum, median averaging with 3σ rejection,
  interpolated crystal Fs and Fp); new settings screens.
- **2.4.1, calibration made clear**: a Calibration menu in four tiles with their state, a warning before measuring
  with no calibration, drawings of the standard to screw on in the OSL assistant, and the web flasher address with
  a QR code when a new firmware is out.
- **2.4.2, help while tuning**: Tune SWR finds the resonance and tells you to shorten or lengthen the antenna, the
  sweep cursor goes to the minimum SWR, an attenuator setting in S21, named OSL files, a Settings > Info screen, and
  the same serial protocol on the board's USB port.

The result is an analyzer I keep using in the field with its own screen, and that I can also drive from the PC like a
NanoVNA, with its known limits in UHF.

## Links

- Code, firmware and manuals: [GitHub repository](https://github.com/thomz0r/mini1300-firmware) ·
  [latest release (2.4.2)](https://github.com/thomz0r/mini1300-firmware/releases/tag/v2.4.2)
- 2.4.2 user manual: [English PDF](https://github.com/thomz0r/mini1300-firmware/releases/download/v2.4.2/mini1300-2.4.2-manual-en.pdf) ·
  [PDF en français](https://github.com/thomz0r/mini1300-firmware/releases/download/v2.4.2/manuel-mini1300-2.4.2-fr.pdf)
- Original project: [EU1KY AA v3](https://github.com/EU1KY/eu1ky_aa_v3) ·
  [KD8CEC / DH1AKF version](https://github.com/maker99/antennaanalyzer-eu1ky-kd8cec---dh1akf)
- [NanoVNA-Saver](https://github.com/NanoVNA-Saver/nanovna-saver)
