---
name: pimoroni-pico-plus-2
description: Pimoroni Pico Plus 2 (PIM724; RP2350B, 16 MB flash, 8 MB PSRAM, USB-C, Qw/ST, SP/CE and debug connectors) with MicroPython and Thonny on Windows. Use whenever the user asks to program, flash, wire, reset, or troubleshoot a Pimoroni Pico Plus 2, or write MicroPython code for it.
---

# Pimoroni Pico Plus 2

Facts checked 2026-12-05 against the Pimoroni product page, the Pimoroni pinout diagram, and the Pico SDK board header `pimoroni_pico_plus2_rp2350.h`.

- Board: **Pimoroni Pico Plus 2**, SKU **PIM724**. MCU is **RP2350B** (the 80-pin package with 48 GPIOs), not the RP2350A used on the Raspberry Pi Pico 2.
- Memory: 16 MB QSPI flash and 8 MB PSRAM. PSRAM chip select is **GP47**.
- USB-C handles power, programming and data. Input range is 3 V to 5.5 V. The 3V3 regulator supplies up to 600 mA.
- Size is about 53 × 21 × 9 mm including connectors. It fits the Pico footprint and works with Pico add-ons.
- It has no mounting holes and has parts on the underside, so it can't be soldered flat onto a PCB. Use headers and a socket.
- There's no wireless chip. "Pico Plus 2 W" is a separate board, and this skill doesn't cover it.

Write code for MicroPython (not C/C++ SDK, not CircuitPython) unless the user asks otherwise.
Give run/save steps in Thonny terms; `mpremote` is the CLI alternative.

## Board-specific rules (do not get these wrong)
- **Onboard LED is GP25**, like the plain Pico. Use `Pin(25, Pin.OUT)`. Don't copy the Pico 2 W's wireless-chip LED code.
- **BOOT button = user button on GP45, active low.** Read it with `Pin(45, Pin.IN, Pin.PULL_UP)`, where `value() == 0` means pressed. Holding it during plug-in or reset still enters the bootloader.
- **Header GPIO** matches the Pico pinout: **GP0–GP22 and GP26–GP28**. The code uses **GP numbers**, not physical pin numbers (for example, GP15 is physical pin 20).
- **The analog pins work differently from a normal Pico.** On RP2350B the ADC inputs are **GPIO40–47**. Header pins GP26/A0, GP27/A1 and GP28/A2 are each linked through an internal 1 kΩ resistor to **GP40, GP41 and GP42** (ADC0, ADC1, ADC2).
  - Read analog with `ADC(Pin(40))`, `ADC(Pin(41))` or `ADC(Pin(42))`.
  - `ADC(Pin(26))` raises an error, because GP26 has no ADC on this chip.
  - Don't drive GP26–28 as outputs while using them as analog inputs.
- **Qw/ST (Qwiic/STEMMA QT) connector = I2C0, SDA GP4, SCL GP5.** These are also on the header, so don't use GP4/GP5 for anything else while a breakout is connected. Use `I2C(0, sda=Pin(4), scl=Pin(5), freq=400_000)`.
- **SP/CE connector** (8-pin JST-SH) uses GPIOs that aren't on the header. Each pin has an SPI name and a serial name:

  | GPIO | SPI name | Serial name |
  |---|---|---|
  | GP32 | MISO | TX |
  | GP33 | CS | RX |
  | GP34 | SCK | NETLIGHT |
  | GP35 | MOSI | RESET |
  | GP36 | BL | PWRKEY |

  The default SPI bus is SPI0 on these pins: `SPI(0, sck=Pin(34), mosi=Pin(35), miso=Pin(32))`, with CS on `Pin(33)`. Check the breakout's own pin labels, because buyers report the SP/CE pin numbering is easy to get wrong.
- **Pins used internally (don't reassign):**
  - GP24 senses VBUS (USB power present).
  - GP43 measures VSYS through ADC3; use `ADC(Pin(43))`. The divider ratio isn't confirmed here, so check the schematic before turning the reading into volts.
  - GP45 is the BOOT/user button.
  - GP47 is the PSRAM chip select.
- **Debug connector:** 3-pin JST-SH for SWD (Raspberry Pi Debug Probe or a J-Link).
- **3.3 V logic only.** Never put 5 V on a GPIO.
- **RP2350-E9 erratum (A2 silicon in current stock):** when a pin uses an internal pull-down, its input can stay high once it has been driven high. If a design relies on pulling inputs low, fit an external pull-down of **8.2 kΩ or less**, or use a pull-up and active-low logic.
- Power pins follow the Pico layout: 3V3(OUT) pin 36, 3V3_EN pin 37, VSYS pin 39, VBUS pin 40, RUN pin 30 (connect to GND to reset). There's also a RESET button.
- References:
  - Pinout PDF: https://cdn.shopify.com/s/files/1/0174/1800/files/ppico_plus_2_pinout_diagram.pdf
  - Schematic: https://cdn.shopify.com/s/files/1/0174/1800/files/Pimoroni_Pico_Plus_2_Schematic.pdf
  - Product page: https://shop.pimoroni.com/products/pimoroni-pico-plus-2

## Firmware
- micropython.org has **no official build** for this board. Use **Pimoroni's MicroPython**, which adds PSRAM support and the Pimoroni breakout and display libraries.
  - Download from https://github.com/pimoroni/pimoroni-pico/releases/latest
  - Pick the file named `pico_plus2-vX.Y.Z-N-pimoroni-micropython.uf2`, for example `pico_plus2-v1.29.0-2-pimoroni-micropython.uf2`.
  - Don't use the `pico2`, `pico2b`, `pico2_w` or `tiny2350` files.
  - The older `pimoroni/pimoroni-pico-rp2350` repository is archived and no longer released.
- The generic Raspberry Pi `RPI_PICO2` UF2 boots, but it treats the board as RP2350A with 4 MB flash and no PSRAM, and it can't reach GP30–GP47 (SP/CE, GP45 button, ADC on GP40+). Don't use it.
- CircuitPython: https://circuitpython.org/board/pimoroni_pico_plus2/
- Pico SDK (C/C++): `-DPICO_BOARD=pimoroni_pico_plus2_rp2350`. The board file sets the flash size and PSRAM CS pin. It doesn't map PSRAM into the heap for you; your code has to set up XIP CS1 itself.

## Workflows
**Thonny setup:** go to Tools → Options → Interpreter and choose "MicroPython (Raspberry Pi Pico)" plus the board's COM port.

**Run / auto-start in Thonny:** F5 runs the open file on the board. To run at power-up without a PC: File → Save as → Raspberry Pi Pico → `main.py`.

**mpremote (CLI):**
- `mpremote run file.py` runs a file without saving it
- `mpremote cp file.py :main.py` installs it as the boot script
- Ctrl+] exits the REPL

**Bootloader / reflash:**
- Either hold **BOOT** while plugging in USB-C, or hold BOOT and press RESET.
- An `RP2350` USB drive appears. Drag the `.uf2` onto it.
- Full wipe: `flash_nuke.uf2` from the Raspberry Pi Pico docs ("Resetting flash memory"). Then reflash the Pimoroni UF2.

**Check memory after flashing:**
```python
import gc, os
gc.collect(); print(gc.mem_free())       # should be several MB if PSRAM is in the heap
s = os.statvfs('/'); print(s[0]*s[3])    # free flash bytes; roughly 14 MB on a fresh install
```
If `mem_free()` shows only about 0.5 MB, the build isn't using PSRAM. Check that the `pico_plus2` UF2 is installed.

## Troubleshooting
- No drive and no COM port: the USB-C cable is probably charge-only, so try another.
- The board is stuck on old code or Thonny can't connect: press Ctrl+C in the Thonny shell, or delete or rename `main.py`. As a last resort, use BOOT plus a reflash.
- `ADC(Pin(26))` raises an error: use GP40/41/42 (see the analog rule above).
- `Pin(32)` to `Pin(47)` raise an error: the generic Pico 2 firmware is installed. Flash the `pico_plus2` build.
- A button or sensor input won't read low with `Pin.PULL_DOWN`: this is erratum E9. Add an external pull-down (8.2 kΩ or less) or switch to a pull-up and active-low wiring.
- An I2C scan finds nothing on Qw/ST: use bus 0 on GP4/GP5. Most Qw/ST breakouts already have pull-ups, and `i2c.scan()` should list their addresses.

## Known-good examples
```python
from machine import Pin
import time

led = Pin(25, Pin.OUT)
btn = Pin(45, Pin.IN, Pin.PULL_UP)   # BOOT/user button, active low

while True:
    if btn.value() == 0:
        led.on()
    else:
        led.toggle()
    time.sleep(0.25)
```

```python
from machine import ADC, I2C, Pin

pot = ADC(Pin(40))                   # header pin GP26/A0 -> ADC0 on GP40
print(pot.read_u16() * 3.3 / 65535)

i2c = I2C(0, sda=Pin(4), scl=Pin(5), freq=400_000)   # Qw/ST connector
print([hex(a) for a in i2c.scan()])
```

External LED: GP15 (pin 20) → 220–330 Ω resistor → LED anode (long leg); LED cathode → GND (pin 18). Use `Pin(15, Pin.OUT)`.
