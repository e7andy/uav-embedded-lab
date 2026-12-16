# 02 – Build: cinewhoop

The first platform of the lab: a 2.2" cinewhoop flown indoors over the winter, before the 5"
build in the spring. It arrives as a PNP kit (plug and play, no camera or video transmitter),
so the build is about fitting the digital video system, wiring, configuration and verification
rather than soldering a frame from scratch.

> **Status:** built and configured; first hover indoors 2026-12-13.

## Platform

| Part | Choice |
| --- | --- |
| Kit | BetaFPV Pavo20 Pro II PNP, ELRS 2.4 GHz |
| Flight controller | 2-3S 20A AIO, Artery AT32F435 (Betaflight target `BETAFPVF435`), ICM-42605 gyro, barometer, 16 MB blackbox, built-in serial ELRS receiver (ESP8285, UART3) |
| Motors | 1104 7200 KV |
| Props | Gemfan 2218 3-blade, 1.5 mm shaft, with ducts |
| Video | DJI O4 Wide Air Unit |
| Battery | 3S LiHV, XT30 (see [battery handling](battery-handling.md), packs B3-01 – B3-04) |

## Unboxing

![Pavo20 Pro II PNP kit contents](images/02-build-cinewhoop-unboxing.jpg)

*Kit contents as delivered. Identification to be confirmed against the manual.*

| Item | Notes |
| --- | --- |
| Frame with ducts, motors, AIO board and props fitted | XT30 battery lead |
| Spare props, 4 pcs | One full set |
| Two TPU canopies with mounts | Presumably one for O4 Pro and one for O4 / O4 Wide (Bracket II) |
| Small TPU parts and two foam pads | Camera mount and damping for the air unit |
| Rubber dampers, O-rings and screws | Mounting of the air unit and canopy |
| Two antennas with U.FL connector | Presumably for the built-in ELRS receiver |
| USB-C adapter board with cable | External USB port to the flight controller |
| White coiled strip with connector | NightFire RGB LED strip, controlled from Betaflight |
| Hex key and screwdriver | |

## AIO board connectors

Photographed 2026-12-08 during the inspection. Items marked *to verify* will be checked in the
Betaflight Configurator Ports tab at first power-up.

![Top side: frame top plate with the LED controller board at the rear](images/02-build-cinewhoop-top.jpg)

*Top side, where the air unit and Bracket II mount. The motor connectors are visible through the
cut-outs in the top plate; the LED controller board sits at the rear.*

![Bottom side with the duct frame removed](images/02-build-cinewhoop-bottom.jpg)

*Bottom side with the duct frame removed.*

![Close-up of the UART pads on the right edge](images/02-build-cinewhoop-uart-pads.jpg)

*Close-up of the right edge with the UART pads.*

| Connector / part | Location | Function |
| --- | --- | --- |
| XT30 lead (red/black) | Soldered at the rear of the board | Battery input |
| 6-pin cable with black connector | Rear of the board | DJI O4 cable, plugs into the air unit |
| White plug-in connectors, 4 pcs | One per motor arm | Motor connectors (motors can be swapped without soldering) |
| Pads `5V G T6 R6` | Right edge | UART6 with 5 V and GND, free (not assigned in Betaflight) |
| Pads `5V G T1 R1` | Right edge | UART1 with 5 V and GND, free (not assigned in Betaflight) |
| `GND` and one further pad | Lower right edge | Ground and a supply pad (label unclear, *to verify*) |
| Twisted red/yellow/black lead | Red/black on the battery pads, yellow on a signal pad | Power and control signal to the LED controller board (*to verify* which pad) |
| LED controller board, buttons `K1 M&S` and `K2 C&B` | Rear of the top side | NightFire controller: K1 long press = mode, short = speed; K2 long press = brightness, short = colour (incl. off). 10 modes, one of them Betaflight Mode |
| Electrolytic capacitor | Bottom side | Damps voltage spikes from the motors |
| Buzzer | Bottom side | Alarm and lost-model beeper |
| Thin red wire | Front of the bottom side | Antenna for the built-in ELRS receiver (*to verify*) |
| TDK InvenSense ICM-42605 | Bottom side | Gyro/accelerometer (IMU) |
| Puya PY25Q128HA | Bottom side | 128 Mbit (16 MB) SPI flash for blackbox logging |

Betaflight Ports tab (2026-12-08): UART3 is Serial RX (the built-in ELRS receiver) and UART4 is the
VTX link to the O4 (MSP + DisplayPort). Both are internal, so UART1 and UART6 on the pads are free.
These are natural tap points for the [logic analyser](logic-analyser.md), or for a GPS later.
The LED strip is driven from pin A09 (TIM1 CH2) via `LED_STRIP` in Betaflight.

## References

- [BetaFPV product page](https://betafpv.com/products/pavo20-pro-ii-brushless-whoop-quadcopter):
  installation videos for the DJI O4 Air Unit (applies to the O4 Wide) and the O4 Air Unit Pro.
- [Pavo20 Pro II instruction manual](https://manuals.plus/asin/B0G6KTGCJ6.pdf): step-by-step
  assembly. Shows the O4 Pro; skip the steps that only apply to it. Tools: 1.5 mm hex key and
  tweezers.
- [O4 Wide installation video](https://www.youtube.com/watch?v=g812WKOZkf4): step-by-step
  mounting of the O4 Wide. Recommended for step 2.
- [Oscar Liang's review](https://oscarliang.com/betafpv-pavo20-pro-v2/): detail photos of the
  camera mount and rear antenna mount.

## Build plan

### 1. Inspection before power-up

- [x] Check that all screws are tight, props sit correctly and no wires touch the props (2026-12-08).
- [x] Weigh the frame without battery and air unit: 73.82 g (2026-12-08). BetaFPV specifies
      72.6 g for the PNP version.
- [x] Identify the connectors on the AIO board (air unit, USB, battery) and photograph both sides
      (2026-12-08). See [AIO board connectors](#aio-board-connectors).

### 2. Air unit

- [x] Watch the O4 Air Unit installation video before taking anything apart (2026-12-08).
- [x] Choose the canopy and mount matching the O4 Wide (2026-12-08).
- [x] Fit the camera at a low uptilt to start with (about 10–15°, matching the simulator setting).
      Set to the lowest position on the mount, presumably about 10° (2026-12-08).
- [x] Mount the air unit with the dampers, route the cable so it cannot reach the props (2026-12-08).
- [x] Fit the O4 antenna(s) away from the props and the ELRS antenna (2026-12-08).
- [ ] Never power the air unit without its antenna connected.
- [x] Weigh without battery, air unit fitted: 93.89 g (2026-12-08). The O4 Wide with bracket and
      canopy adds 20.07 g. With a 42 g LAVA II 580 mAh pack the take-off weight is about 136 g.

### 3. First power-up

- [x] Power up through the smoke stopper the first time (2026-12-08). No fault indicated; the LED
      strip lit and responded to K1/K2.
- [x] Check in Betaflight that the gyro, barometer and blackbox flash are detected (2026-12-08).
      Gyro, accelerometer and barometer detected; blackbox flash 16 MB.
- [x] Record firmware version and save the original configuration with `diff all` in
      `config/cinewhoop/` before changing anything (2026-12-08). Betaflight 2025.12.5, target
      `BETAFPVF435`, saved as
      [betaflight-2025.12.5-factory.txt](../config/cinewhoop/betaflight-2025.12.5-factory.txt).
- [x] Select PID profile 2 ("DJI O4", index 1) instead of the active profile 1 ("O4 Pro"), since
      the O4 Wide is the lighter air unit (2026-12-08).

### 4. Radio link and video

- [x] Bind the built-in ELRS receiver to the radio (see [radio setup](radio-setup.md)). Connected via
      binding phrase on 2026-12-09: solid green LED and RSSI shown on the radio.
- [x] Check the channel order and the switch layout: arm, flight modes, profile switch.
      Sticks verified in the Betaflight Receiver tab (AETR, centred about 1500, throttle low about
      1000) and switches verified in the Modes tab on 2026-12-09. Layout in
      [radio setup](radio-setup.md#channel-order). The PID profile is fixed in Betaflight, not on a
      switch.
- [x] Bind the O4 Wide to the goggles and check the image and OSD. Activated, updated and bound on
      2026-12-09; live image OK. OSD checked 2026-12-12 with the factory layout: battery voltage,
      current, mAh drawn, link quality (shown as `RF mode:LQ`, for example `7:98`), RSSI, flight
      timer and flight mode (follows SB).
- [x] Check that the transmit power settings follow EU limits: radio and receiver flashed with
      the EU CE 2400 (LBT) domain, see [radio setup](radio-setup.md#firmware-options) (2026-12-09).

### 5. Configuration

- [x] Rates from the simulator (see [04 – Simulator training](04-simulator-training.md)) (2026-12-12):
      rate profile 1, rates type Actual, same center sensitivity, max rate and expo as in Liftoff.
- [x] Motor direction and order checked with props off (2026-12-12). All four motors spin in the
      right position and direction in the Betaflight Motors tab and report RPM (bidirectional DShot).
- [x] Profile 1 with throttle limit for A1 (below 19 m/s), profile 2 without limit
      (see [01 – Regulations](01-regulations.md)) (2026-12-12). Implemented as **rate profiles**,
      since the PID profiles hold the O4 / O4 Pro tunes: rate profile 1 with throttle limit
      Scale 70 % (A1), rate profile 2 without limit (A3). Selected with SC (CH10 / AUX6) through
      Rate Profile Selection in the Adjustments tab (needs Expert Mode). The OSD shows
      `PID profile-rate profile`, for example `2-1`.
- [x] Rate profile 3 "SLOW" for beginners and for calm flying when tired (2026-12-16): Actual
      60 / 250 / 0.40, throttle limit Scale 50 % (hover needs about 32 %). Tested in flight; calm and
      still climbs. Also well within the A1 limit.
- [ ] Verify that rate profile 1 stays below 19 m/s and adjust the 70 % limit if needed. Plan:
      borrow the 5" quad's GPS (7.5 g) for a few measurement flights instead of carrying one
      permanently:
    - [ ] Solder a small connector to the UART1 pads (`5V G T1 R1`), matching the GPS cable:
          GPS TX → R1, GPS RX → T1.
    - [ ] Betaflight: GPS on UART1 in the Ports tab, GPS enabled, speed element in the OSD.
    - [ ] Fly several seconds of full throttle in rate profile 1 on a long straight, both
          directions (wind), and read the top speed from the OSD or the blackbox log.
- [x] OSD: battery voltage per cell, flight time, link quality (2026-12-12). Average cell voltage
      added next to the total voltage; the rest was in the factory layout.
- [x] Blackbox logging enabled (2026-12-12): onboard flash, 16 MB.

- [x] Save the configured setup with `diff all` (2026-12-12):
      [betaflight-2025.12.5.txt](../config/cinewhoop/betaflight-2025.12.5.txt), next to the
      [factory diff](../config/cinewhoop/betaflight-2025.12.5-factory.txt).

### 6. Before the first flight

- [x] Operator ID fitted (public part only) (2026-12-12). There is no room on the frame, so it is
      on the battery strap, which stays on the frame, and on every battery (B3-01 – B3-04).
      Transportstyrelsen accepts marking inside the battery compartment when the airframe is too
      small. New batteries must be labelled before use.
- [x] Take-off weight with battery and air unit: 138 g (2026-12-12), with a LAVA II 580 mAh pack.
      Well below 250 g.
- [x] Failsafe tested with props off: switch off the radio and check that the motors stop
      (2026-12-12). Armed on the bench, radio switched off: motors stopped (failsafe procedure Drop).
- [x] First hover indoors, then save the blackbox log in `logs/` (2026-12-13). Angle mode, rate
      profile 1: stable, correct response on roll, pitch, yaw and throttle. Log and notes in
      [logs/2026-12-16-cinewhoop-hover-profiles](../logs/2026-12-16-cinewhoop-hover-profiles/NOTES.md),
      recorded on 2026-12-16 with all three rate profiles; it replaces the first, full flash dump.

## Notes

- 2026-12-13: Landing. With airmode on, the motors spin up when the drone touches the ground
  (the PID loop keeps authority at zero throttle and fights the ground contact). Technique that
  works: descend slowly, cut throttle a few centimetres above the ground and disarm at touchdown.
  Airmode on a switch was considered and not needed.
- 2026-12-09: DJI O4 Wide setup. Use **DJI Assistant 2 (Consumer Drones Series)**; the plain
  "DJI Assistant 2 (Updates discontinued)" does not support the O4. Firmware updates work over the
  air unit's own USB-C port alone, but **activation needs the air unit powered by the battery**;
  without it no activation prompt appears and the goggles show "Air unit not activated" with no
  image after linking. Linking: goggles menu Status → Switch → O4 Air Unit, then the link button
  on both (Goggles 3: hold the power button until it beeps). Point a fan at the drone while powered
  on the bench.
- 2026-12-12: The NightFire controller runs its own effects and is set with K1/K2. Only in its
  Betaflight Mode does the strip follow the flight controller (and LEDLOW on SE); that mode is not
  used for now.
- 2026-12-08: The NightFire LED strip was too long for the frame and overlapped, so it was
  shortened at the far end (away from the connector) to fit.
