---
name: raspberry-pico-2-w
description: The user's Raspberry Pi Pico 2 W (RP2350 + CYW43439 wireless) setup with MicroPython and Thonny on Windows. Use whenever the user asks to program, flash, wire, reset, or troubleshoot their Pico / Pico 2 W, or write MicroPython code for it.
---

# Raspberry Pi Pico 2 W — user's setup

## Known working state (confirmed 2026-11-28)
- Board: **Raspberry Pi Pico 2 W** (RP2350 MCU + Infineon CYW43439 Wi-Fi/BT chip).
- Firmware: **MicroPython** for `RPI_PICO2_W` installed.
- IDE: **Thonny** on Windows 10, interpreter set to "MicroPython (Raspberry Pi Pico)" + board's COM port.
- Onboard LED blink tested and working.

Write code for MicroPython (not C/C++ SDK, not CircuitPython) unless the user asks otherwise.
Give run/save steps in Thonny terms; `mpremote` is the CLI alternative.

## Board-specific rules (do not get these wrong)
- Onboard LED is on the wireless chip: use `Pin("LED", Pin.OUT)`. **Never `Pin(25)`** (that is the non-W Pico).
- GP23, GP24, GP25, GP29 are used internally by the wireless chip — not available on the header.
- Usable header GPIO: **GP0–GP22, GP26–GP28**. ADC: GP26=ADC0, GP27=ADC1, GP28=ADC2.
- **3.3 V logic only** — never put 5 V on a GPIO.
- Code uses **GP numbers**, not physical pin numbers (e.g. GP15 = physical pin 20).
- Power: 3V3(OUT) pin 36 (~300 mA), VSYS pin 39, VBUS pin 40 (USB 5 V). GND: 3, 8, 13, 18, 23, 28, 33 (AGND), 38. RUN pin 30 → GND resets.
- Pinout reference: https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html#pico2

## Workflows
**Run / auto-start in Thonny:** F5 runs the open file on the board. To run at power-up without a PC: File → Save as → Raspberry Pi Pico → `main.py`.

**mpremote (CLI):**
- `mpremote run file.py` — run without saving
- `mpremote cp file.py :main.py` — install as boot script
- Ctrl+] exits the REPL

**Bootloader / reflash:** unplug, hold BOOTSEL, plug in → `RP2350` USB drive appears. Drag a `.uf2` onto it.
- Full wipe: `flash_nuke.uf2` from the Pico docs page ("Resetting flash memory").
- MicroPython: latest `.uf2` from https://micropython.org/download/RPI_PICO2_W/ (must be the 2 W build).

## Troubleshooting
- No drive / no COM port → likely a charge-only USB cable; try another.
- Board stuck on old code / Thonny can't connect → stop with Ctrl+C in Thonny shell, or delete/rename `main.py`; last resort BOOTSEL + reflash.
- `Pin(25)` LED does nothing → use `Pin("LED")`.

## Known-good blink
```python
from machine import Pin
import time

led = Pin("LED", Pin.OUT)
while True:
    led.toggle()
    time.sleep(0.5)
```

External LED: GP15 (pin 20) → 220–330 Ω resistor → LED anode (long leg); LED cathode → GND (pin 18). Use `Pin(15, Pin.OUT)`.
