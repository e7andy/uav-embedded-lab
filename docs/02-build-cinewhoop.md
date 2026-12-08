# 02 – Build: cinewhoop

The first platform of the lab: a 2.2" cinewhoop flown indoors over the winter, before the 5"
build in the spring. It arrives as a PNP kit (plug and play, no camera or video transmitter),
so the build is about fitting the digital video system, wiring, configuration and verification
rather than soldering a frame from scratch.

> **Status:** parts delivered 2026-11, inspection started.

## Platform

| Part | Choice |
| --- | --- |
| Kit | BetaFPV Pavo20 Pro II PNP, ELRS 2.4 GHz |
| Flight controller | F4 2-3S 20A AIO, STM32F405, ICM-42688-P gyro, barometer, 16 MB blackbox, built-in ELRS receiver |
| Motors | 1104 7200 KV |
| Props | Gemfan 2218 3-blade, 1.5 mm shaft, with ducts |
| Video | DJI O4 Wide Air Unit (to be fitted) |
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

## References

- [BetaFPV product page](https://betafpv.com/products/pavo20-pro-ii-brushless-whoop-quadcopter):
  installation videos for the DJI O4 Air Unit (applies to the O4 Wide) and the O4 Air Unit Pro.
- [Pavo20 Pro II instruction manual](https://manuals.plus/asin/B0G6KTGCJ6.pdf): step-by-step
  assembly. Shows the O4 Pro; skip the steps that only apply to it. Tools: 1.5 mm hex key and
  tweezers.
- [Oscar Liang's review](https://oscarliang.com/betafpv-pavo20-pro-v2/): detail photos of the
  camera mount and rear antenna mount.

## Build plan

### 1. Inspection before power-up

- [x] Check that all screws are tight, props sit correctly and no wires touch the props (2026-12-08).
- [x] Weigh the frame without battery and air unit: 73.82 g (2026-12-08). BetaFPV specifies
      72.6 g for the PNP version.
- [ ] Identify the connectors on the AIO board (air unit, USB, battery) and photograph both sides.

### 2. Air unit

- [ ] Watch the O4 Air Unit installation video before taking anything apart.
- [ ] Choose the canopy and mount matching the O4 Wide.
- [ ] Fit the camera at a low uptilt to start with (about 10–15°, matching the simulator setting).
- [ ] Mount the air unit with the dampers, route the cable so it cannot reach the props.
- [ ] Fit the O4 antenna(s) away from the props and the ELRS antenna.
- [ ] Never power the air unit without its antenna connected.

### 3. First power-up

- [ ] Power up through the smoke stopper the first time.
- [ ] Check in Betaflight that the gyro, barometer and blackbox flash are detected.
- [ ] Record firmware version and save the original configuration with `diff all` in
      `config/cinewhoop/` before changing anything.

### 4. Radio link and video

- [ ] Bind the built-in ELRS receiver to the radio (binding phrase).
- [ ] Check the channel order and the switch layout: arm, flight modes, profile switch.
- [ ] Bind the O4 Wide to the goggles and check the image and OSD.
- [ ] Check that the transmit power settings follow EU limits.

### 5. Configuration

- [ ] Rates from the simulator (see [04 – Simulator training](04-simulator-training.md)).
- [ ] Motor direction and order checked with props off.
- [ ] Profile 1 with throttle limit for A1 (below 19 m/s), profile 2 without limit
      (see [01 – Regulations](01-regulations.md)).
- [ ] OSD: battery voltage per cell, flight time, link quality.
- [ ] Blackbox logging enabled.

### 6. Before the first flight

- [ ] Operator ID fitted on the frame (public part only).
- [ ] Take-off weight with battery and air unit: ___ g.
- [ ] Failsafe tested with props off: switch off the radio and check that the motors stop.
- [ ] First hover indoors, then save the blackbox log in `logs/`.

## Notes

To be filled in during the build.
