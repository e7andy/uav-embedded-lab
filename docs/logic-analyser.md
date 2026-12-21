# Logic analyser

A home-built logic analyser on a Raspberry Pi Pico, used for bench measurements on the flight
controllers, receivers, GPS and ESCs, and for the toy drone teardown. Building it is part of the
lab: it is a small embedded project in itself and a tool for everything that follows.

## Why build one

| | Pico-based analyser | Typical 24 MHz USB analyser |
| --- | --- | --- |
| Sample rate | up to 100 MS/s | 24 MS/s |
| Channels | up to 24 | 8 |
| Input level | 3.3 V only | 3.3 V / 5 V |
| Enough for gyro SPI (10–24 MHz) | yes | no |

UART (CRSF, GPS, MSP), I²C (compass), DShot and SPI (gyro, blackbox flash) are all 3.3 V on
the flight controllers in this lab.

## Parts

- Raspberry Pi Pico H (RP2040, headers fitted). Not Pico 2: without the level-shifter board
  the RP2350 GPIO errata can affect captures.
- Breadboard, 400 points
- Jumper wires, male/female, 15 cm, 10 pcs
- Jumper wires, male/male, 10–25 cm, 65-pack, for breadboard links (added 2026-12-21)
- Micro test clips with male dupont pin, 10 pcs
- Resistors 330 Ω, 0.25 W, 10 pcs
- JST-SH 1.0 mm cable with open end, 6-pin (check the pin count against the flight controller)
- Pin header, 2.54 mm, breakable
- Heat-shrink tube Ø3 mm
- USB A to micro-B data cable

![Parts for the logic analyser](images/logic-analyser-parts.jpg)

*The parts on the soldering mat: heat-shrink assortment, micro test clips, jumper wires
(male/female), Raspberry Pi Pico H, JST-SH cable with open ends, pin header, 330 Ω resistors
and the 400-point breadboard.*

## Firmware and software

Two options, both free:

- [gusmanb/logicanalyzer](https://github.com/gusmanb/logicanalyzer): own capture program,
  24 channels, 100 MS/s, edge and pattern triggers. On a bare Pico the two trigger pins must be
  bridged (see the [hardware page](https://github.com/gusmanb/logicanalyzer/wiki/02---LogicAnalyzer-Hardware)).
- μLA: SUMP/OLS-compatible firmware, 16 channels, used with PulseView/sigrok. Same software as
  most commercial low-cost analysers, and `.sr` files as described in [test-data](../test-data/README.md).

Flashing: hold BOOTSEL, connect USB, release. The Pico mounts as a drive; copy the `.uf2` file to it.

**Chosen: gusmanb/logicanalyzer**, with GP0 and GP1 (physical pins 1 and 2) bridged on the
breadboard. Installed 2026-12-20: LogicAnalyzer software 6.0.1; the Pico reports itself as
`LOGIC_ANALYZER_PICO_V6_0` on its USB serial port.

The capture program loads the sigrok protocol decoders through Python. Without a usable Python it
shows "Cannot load Sigrok decoders" at start-up; captures still work, only decoding is missing.
Setup that works on Windows (2026-12-20):

- Python from python.org or the Python install manager, not the Microsoft Store.
- Python **3.13**. 3.15 was installed first and did not load; install 3.13 alongside with
  `py install 3.13`.
- A `python.cfg` file next to the LogicAnalyzer executable, holding the full path to the DLL,
  for example `C:\Users\<user>\AppData\Local\Python\pythoncore-3.13-64\python313.dll`.
- If loading still fails, the program writes `PythonInitLog` with the reason.

## Build

Built and working on 2026-12-20.

![The finished logic analyser](images/logic-analyser-built.jpg)

*The finished analyser: Pico H on the breadboard with the GP0–GP1 trigger bridge and GND to the
rail, eight probe leads with the 330 Ω resistors inside the heat-shrink, two plain leads, the
micro test clips, and the JST-SH adapter on a 6-pin header.*

### 1. Probe leads with series resistors

Each signal lead has a 330 Ω resistor built into the cable, so the protection follows the lead
and the breadboard layout stays simple.

1. Cut a male/female jumper wire in the middle.
2. Strip and tin both ends.
3. Slide on heat-shrink tube.
4. Solder one resistor leg to each half (inline splice).
5. Shrink the tube over the whole resistor.
6. Mark the lead (tape or colour) as a resistor lead.

Make 8 resistor leads. Keep 2 plain leads for ground and the trigger bridge.

Why 330 Ω: with the input capacitance of about 5 pF the cut-off is far above 24 MHz, so fast SPI
is not affected. A 5 V signal by mistake gives about 4 mA into the clamp diode, which the Pico
survives. The resistors do not protect against battery voltage.

### 2. Breadboard

- Pico H straddling the centre channel, USB connector towards the edge of the board.
- Pico GND to one of the rails. The ground lead to the device under test goes from that rail.
- Trigger bridge with a plain lead, if using the gusmanb firmware.
- Resistor leads plug directly into the free holes (columns a–b or i–j) of the GPIO rows used.
- Label the channels with tape along the edge.

### 3. JST-SH adapter

For UART, GPS and receiver ports on the flight controller:

1. Solder all six open wires of the JST-SH cable to a 6-pin piece of pin header, one wire per
   pin, keeping the connector's pin order. Keep the plastic carrier on the header and solder to
   the short side of the pins. Mark pin 1.
2. Heat-shrink each joint.
3. Check continuity from each pin of the connector to its header pin with the multimeter, and
   that neighbouring pins are not shorted. The wire colours follow no standard.

JST-SH has no standard pinout: the port it plugs into decides which pin carries power. A flight
controller UART or GPS port often has 5 V, while the DJI air unit connector carries battery
voltage (12.6 V on 3S). So no wire is isolated in advance. Instead, for every new source:

1. Find the pinout from the board's silkscreen or manual, or measure each pin against GND with
   the source powered.
2. On the breadboard, wire only GND and the signals to be measured on to the Pico. Rows that
   carry 5 V or battery voltage stay unconnected.

Plugging the adapter into a port replaces the device that normally sits there. To capture
traffic between the flight controller and a device, measure on the pads with test clips, or
build a Y-cable later.

## Power and safety

- The Pico is powered from the computer's USB port. The 5 V from USB only feeds the Pico's
  regulator; the GPIO inputs are 3.3 V.
- Connect only GND and signals between the Pico and the device under test. Never VBUS, VSYS,
  3V3, 5 V or VBAT.
- Never connect a channel to battery voltage (up to 25 V on 6S), the main power pads or the
  VBAT pin of the ESC connector.
- Power the device under test via USB or through the smoke stopper during bench tests.

## Channel plan

| Test | Signals | Channels |
| --- | --- | --- |
| Receiver ↔ flight controller (CRSF) | TX, RX | 2 |
| GPS ↔ flight controller (UART) | TX, RX | 2 |
| Compass (I²C) | SDA, SCL | 2 |
| DShot to ESC | 4 motor signals | 4 |
| DShot with ESC telemetry | 4 motors + telemetry | 5 |
| Gyro (SPI) | SCK, MOSI, MISO, CS (+ INT) | 4–5 |
| Blackbox flash (SPI) | SCK, MOSI, MISO, CS | 4 |

Every capture also needs a ground connection. Ten test clips cover every capture in the table
with ground, with spares.

### Pin mapping

GP0 and GP1 carry the trigger bridge, so the channels start at GP2. Verified 2026-12-20/21:
3V3(OUT) through a resistor lead on GP2 (physical pin 4) shows as **channel 1**, rising from low
to high on an edge trigger.

| Channel | GPIO | Physical pin |
| --- | --- | --- |
| 1 | GP2 | 4 |
| 2 | GP3 | 5 |
| 3 | GP4 | 6 |
| 4 | GP5 | 7 |
| 5 | GP6 | 9 |

Channels 1–5 tested 2026-12-21. The channels follow the GPIO numbers in order; the physical pins
skip the GND pins (3, 8, 13, 18, 23, 28, 33, 38). The remaining channels are to be confirmed as
they come into use.

### Self-test

A channel tied to GND never changes, so an edge trigger on it never fires and the capture just
waits. The trigger must sit on the channel that gets the edge. To check a channel, start a
capture with an edge trigger on it, then plug a resistor lead
from 3V3(OUT) (pin 36) to the channel's GPIO row. Never VBUS or VSYS (pins 40 and 39, 5 V).

A static level can be checked without an edge on that channel: hold the channel under test high
with 3V3, put the trigger on another channel and give that one the edge. The capture then shows
the triggered channel stepping up and the channel under test high throughout. Channel 5 was
checked this way, with the trigger on channel 2.

## First test: UART from a micro:bit

Before measuring on the drones, the analyser is verified on a known signal. A BBC micro:bit is
used as the source: it runs at 3.3 V like the Pico, so no level shifting is needed, and the
transmitted data is fully under control.

### Program (MakeCode)

In [MakeCode](https://makecode.microbit.org):

1. **on start:** `serial redirect to TX P0 RX P1 at baud rate 115200`
   (Advanced → Serial).
2. **forever:** `serial write line "Hello"`, then `pause (ms) 1000`.
3. Optional: **on button A pressed** → `serial write line "A"`, and the same for B, so that
   button presses show up in the capture.

Flash by copying the `.hex` file to the MICROBIT drive.

The program as written in MakeCode's Python view:

```python
serial.redirect(SerialPin.P0, SerialPin.P1, 115200)

def on_forever():
    serial.write_line("Hello UAV")
    pause(1000)
forever(on_forever)

def on_button_pressed_a():
    serial.write_line("A")
input.on_button_pressed(Button.A, on_button_pressed_a)

def on_button_pressed_b():
    serial.write_line("B")
input.on_button_pressed(Button.B, on_button_pressed_b)
```

`"Hello UAV"` plus the line ending is 11 bytes, but the capture shows 32: MakeCode's
`write_line` pads the text with spaces before CR LF (most likely to a 32-byte block). At
115200 baud with 8N1 framing (10 bits per byte, 86.8 µs) a line takes about 2.8 ms on the wire.

### Wiring

| micro:bit | Logic analyser |
| --- | --- |
| GND | GND rail |
| P0 (TX) | Channel 1, through a resistor lead |

The large edge rings P0 and GND take crocodile clips or the micro test clips.

### Capture and decode

1. Give channel 1 a name in the capture settings, for example `TX`. The sigrok decoders in
   LogicAnalyzer 6.0.1 only list named channels; an unnamed channel cannot be picked as RX or TX.
2. Recommended capture: **2 MHz, 400 pre-samples, 8 000 post-samples** (0.2 ms idle before the
   start bit, 4 ms after the trigger for the 2.8 ms line). Keep at least 8, preferably about 16,
   samples per bit; UART resynchronises on every start bit, so the rate need not be exact.
   1.8432 MHz (16 × 115200) gives exactly 16 samples per bit if the software accepts any
   frequency. Scale the post-samples with the sample rate, or the line is cut short; a much
   longer capture only adds idle time.

   | Sample rate | Samples per bit at 115200 baud | Use |
   | --- | --- | --- |
   | 1 MHz | 8.7 | Works, little margin |
   | 2 MHz | 17 | Default for decoding |
   | 4 MHz | 35 | Timing measurements (edges, exact baud rate) |
   | 10 MHz | 87 | Unnecessary for decoding |
3. Trigger on the negative (falling) edge of channel 1, the UART start bit.
4. Add a UART decoder on channel 1 (as TX; RX stays empty): 115200 baud, 8 data bits, no
   parity, 1 stop bit (8N1), idle high.
5. Expected result: `Hello UAV` followed by CR LF once a second. The decoder may show bytes in
   hex by default: `48 65 6C 6C 6F` is `Hello`. Switch its output format to ASCII to see text.

First run 2026-12-21: the full line decoded without framing errors; capture and notes in
[test-data/2026-12-21-logic-analyser-microbit-uart](../test-data/2026-12-21-logic-analyser-microbit-uart/NOTES.md).

### Further exercises

- **Baud rate:** repeat at 9600 baud and compare the bit time (about 104 µs at 9600, 8.7 µs at
  115200).
- **Sensor data:** send accelerometer values with `serial write value`. This mirrors what the
  flight controller does with gyro data, at a much lower rate.
- **Wrong settings on purpose:** decode at the wrong baud rate or with inverted polarity and
  note what the result looks like. Useful when debugging CRSF and other inverted or unusual
  serial links later.

Save the capture and a `NOTES.md` in `test-data/YYYY-MM-DD-logic-analyser-first-test/` as the
first entry.

### Alternatives

- **Raspberry Pi:** enable the serial console (`raspi-config` → Interface Options → Serial
  Port) and capture the boot messages on GPIO14 (pin 8) at 115200 baud. 3.3 V, no code needed.
- **Arduino (5 V):** use a voltage divider before the Pico input, for example 330 Ω in series
  and two 330 Ω to ground, giving about 3.3 V.

## Later: level-shifter board

The project's V6 board adds level shifters (1.6–5 V inputs) and protection, and supports the
Pico 2 at higher sample rates. A possible later soldering project. Schematics and design files
are in the [repository](https://github.com/gusmanb/logicanalyzer).
