---
name: pimoroni-pico-plus-2
description: Pimoroni Pico Plus 2 (PIM724; RP2350B, 16 MB flash, 8 MB PSRAM, USB-C, Qw/ST, SP/CE and debug connectors) with MicroPython and Thonny on Windows. Use whenever the user asks to program, flash, wire, reset, or troubleshoot a Pimoroni Pico Plus 2, or write MicroPython code for it.
---

# Pimoroni Pico Plus 2

Facts checked 2026-12-05 against the Pimoroni product page, the Pimoroni pinout diagram, the Pico SDK board header `pimoroni_pico_plus2_rp2350.h`, and the Pimoroni schematic (PIM724, dated 29/08/2024, 3 sheets).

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
- **The analog pins work differently from a normal Pico.** On RP2350B the ADC inputs are **GPIO40–47**. Header pins GP26/A0, GP27/A1 and GP28/A2 are each linked through a 1 kΩ on-board resistor network (RN2) to **GP40, GP41 and GP42** (ADC0, ADC1, ADC2). Each header pin is therefore wired to two GPIOs at once.
  - Read analog with `ADC(Pin(40))`, `ADC(Pin(41))` or `ADC(Pin(42))`.
  - `ADC(Pin(26))` raises an error, because GP26 has no ADC on this chip.
  - Don't drive GP26–28 as outputs while using them as analog inputs.
- **Qw/ST (Qwiic/STEMMA QT) connector = I2C0, SDA GP4, SCL GP5.** These are also on the header, so don't use GP4/GP5 for anything else while a breakout is connected. Use `I2C(0, sda=Pin(4), scl=Pin(5), freq=400_000)`.
  - The connector's power pin is 3V3. The schematic shows no I2C pull-up resistors on the board, so rely on the breakout's own pull-ups.
- **SP/CE connector** (8-pin JST-SH) uses GPIOs that aren't on the header. Each pin has an SPI name and a serial name:

  | Connector pin | GPIO | SPI / display name | Serial (modem) name |
  |---|---|---|---|
  | 1 | — | GND | GND |
  | 2 | GP36 | BL (backlight) | PWRKEY |
  | 3 | GP32 | MISO, or DC for displays | TX from the Pico (the device's RX) |
  | 4 | GP35 | MOSI | RESET |
  | 5 | GP34 | SCK | NETLIGHT |
  | 6 | GP33 | CS | RX into the Pico (the device's TX) |
  | 7 | — | VDDIO = 3V3 | VDDIO = 3V3 |
  | 8 | — | VDD "5V" = **VSYS** | VDD = VSYS |

  Pin 8 carries VSYS, not regulated 5 V. On USB power that's VBUS minus the drop across diode D2; on battery it's the battery voltage.

  The default SPI bus is SPI0 on these pins: `SPI(0, sck=Pin(34), mosi=Pin(35), miso=Pin(32))`, with CS on `Pin(33)`. Check the breakout's own pin labels, because buyers report the SP/CE pin numbering is easy to get wrong.
- **Pins used internally (don't reassign):**
  - GP24 senses VBUS (USB power present).
  - GP43 measures VSYS through ADC3; use `ADC(Pin(43))`. The divider is R17 = 150 kΩ (upper) over R16 = 75 kΩ (lower), so GP43 sees **VSYS / 3**: `vsys = adc.read_u16() * 3.3 / 65535 * 3`. MOSFET Q1 (SSM3K35AMFV), with its gate on 3V3, switches the divider, so it only draws current while the board is powered up.
  - GP45 is the BOOT/user button.
  - GP47 is the PSRAM chip select.
- **Debug connector (X2, JST-SH BM03B-SRSS-TB):** pin 1 = SWCLK, pin 2 = GND, pin 3 = SWDIO. This is the same order as the Raspberry Pi Debug Probe's SWD cable. Works with the Debug Probe or a J-Link.
- **3.3 V logic only.** Never put 5 V on a GPIO.
- **RP2350-E9 erratum (A2 silicon in current stock):** when a pin uses an internal pull-down, its input can stay high once it has been driven high. If a design relies on pulling inputs low, fit an external pull-down of **8.2 kΩ or less**, or use a pull-up and active-low logic.
- Power pins follow the Pico layout: 3V3(OUT) pin 36, 3V3_EN pin 37, VSYS pin 39, VBUS pin 40, RUN pin 30 (connect to GND to reset). There's also a RESET button, which grounds RUN. GND is on pins 3, 8, 13, 18, 23, 28, 33 and 38. Pin 33 is plain GND here; the schematic shows no separate AGND.

## Connections from the schematic
Read from the Pimoroni schematic.

**Power**
- VBUS reaches VSYS through Schottky diode **D2 (PMEG40T30ERX, 40 V, 3 A)**. Powering VSYS from a battery won't back-feed USB.
- 3V3 comes from LDO **U8 (AP7366, 3.3 V version)**. VIN is VSYS and VOUT (U8 pin 4) is the 3V3 rail. Its enable pin (CTRL) is on **3V3_EN** (header pin 37) and is pulled up to VSYS through R5 (100 kΩ), so the regulator is on by default. Pull pin 37 to GND to switch 3V3 off.
- ADC_VREF (header pin 35) feeds the RP2350's ADC supply from 3V3 through R3 (220 Ω), with a 2.2 µF capacitor filtering it.
- USB-C: CC1 and CC2 each have a 5.1 kΩ pull-down (R7, R9), so USB-C to USB-C cables and chargers will supply 5 V. D+ and D− have 27 Ω series resistors (R1, R2).

**Sensing**
- **GP24 = VBUS_SENSE**: a divider from VBUS, R14 = 10 kΩ (upper) over R15 = 10 kΩ (lower), so GP24 sees **VBUS / 2**, about 2.5 V on USB. It reads as a digital high when USB power is present: `Pin(24, Pin.IN).value() == 1`.
- **GP43 = VSYS_SENSE**: see the GP43 note above.

**Memory**
- Flash **U2 = Winbond W25Q128JVPIQ** (16 MB) on QSPI, with its CS pin (FCS) pulled up to 3V3.
- PSRAM **U1 = APS6404L-3SQR-ZR** (8 MB) shares the QSPI data and clock lines. Its CS is **GP47**, pulled up to 3V3 through R12 (100 kΩ). The schematic notes that "PSRAM_CS can be GP0, GP8, GP19 or GP47"; those are the RP2350's XIP_CS1-capable pins. Only GP47 is wired on this board.

**User LED**
- GP25 drives a green LED through R6 (470 Ω). High = on.

**BOOT / user button**
- The BOOT switch connects to flash CS (FCS) through diode D1 (NSR0530HT1G) and R4 (1 kΩ), so holding it at reset selects the USB bootloader.
- The same switch also drives **GP45 (USER_SW)**. GP45 has its own pull-up to 3V3 on the board, so `Pin.PULL_UP` is optional.

**Unconnected GPIO**
- The schematic shows no connection on GP23, GP29, GP30, GP31, GP37, GP38, GP39, GP44 or GP46. They aren't available anywhere on the board.

**Crystal**
- X1 is the RP2350's XIN/XOUT crystal, with 10 pF load capacitors and a 1 kΩ resistor (R13) on XOUT.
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
