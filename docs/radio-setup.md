# Radio setup

Setup of the main radio (RadioMaster Boxer, EdgeTX 2.12.6, internal ExpressLRS 2.4 GHz). The spare T8L is
only used as a USB joystick for the simulator.

## Models

One model per aircraft, plus one for the simulator. Each real aircraft gets its own receiver
number, so that with ELRS Model Match enabled a drone cannot be flown with the wrong model
selected on the radio.

| Model | Internal RF | Receiver number | Aircraft |
| --- | --- | --- | --- |
| Sim | Off | – | Liftoff over USB (joystick mode) |
| Pavo20 | CRSF, CH1–16 | 1 | [Cinewhoop](02-build-cinewhoop.md) |
| *(5")* | CRSF, CH1–16 | 2 (planned) | 5" freestyle, spring 2027 |

Model Match is enabled in the ELRS Lua script and verified on 2026-12-09: with the Sim model
selected the Pavo20 receiver drops the link, with the Pavo20 model it reconnects. The receiver stores the receiver
number when Model Match is switched on while it is connected, so after flashing or binding a new
receiver, toggle Model Match off and on with the link up.

The Sim model is made as a copy of the Pavo20 model with RF set to Off, so that switches and
rates trained in the simulator match the real aircraft (recreated this way on 2026-12-09). Redo the
copy whenever the Pavo20 model changes.

## Channel order

Betaflight expects AETR on channels 1–4. The AUX assignments below are the factory modes in the
Pavo20 configuration ([factory diff](../config/cinewhoop/betaflight-2025.12.5-factory.txt)).

| Channel | Betaflight | Function | Boxer switch |
| --- | --- | --- | --- |
| CH1 | Roll (A) | | Right stick |
| CH2 | Pitch (E) | | Right stick |
| CH3 | Throttle (T) | | Left stick |
| CH4 | Yaw (R) | | Left stick |
| CH5 | AUX1 | Arm (high) | SA (2-position) |
| CH6 | AUX2 | Angle (low), Horizon (mid), Acro (high) | SB (3-position) |
| CH7 | AUX3 | Beeper (high) | SF |
| CH8 | AUX4 | Turtle mode / flip over after crash (high) | SD (2-position) |
| CH9 | AUX5 | LED low: switches Betaflight's LED output off (high). Only affects the strip when the NightFire controller is in Betaflight Mode | SE |
| CH10 | AUX6 | Rate profile selection: up = 1 (A1, throttle limit), middle = 2 (A3, no limit), down = 3 (SLOW: low rates, throttle limit 50 %, A1) | SC (3-position) |


## Binding

1. Check that the ELRS major version on the radio (Tools → ExpressLRS) matches the receiver.
2. Put the receiver in bind mode: `bind_rx` in the Betaflight CLI, or connect and disconnect the
   battery three times.
3. Select **[Bind]** in the ExpressLRS script. A solid LED on the receiver means bound.
4. Check in the Betaflight Receiver tab that every stick and switch moves the right channel in the
   right direction.

## Firmware options

Both the radio module and every receiver are built with the same options in ExpressLRS
Configurator, otherwise they will not bind.

| Option | Choice | Reason |
| --- | --- | --- |
| Version | 3.6.4 (latest 3.x) | Stays compatible with 3.x receivers; 4.x needs every device moved at once |
| Regulatory domain | EU CE 2400 (LBT) | Listen Before Talk and max 100 mW EIRP, as required in Sweden/EU. ISM 2400 (FCC) is not permitted here |
| Binding phrase | Yes (kept in a password manager, never in this repo) | New receivers connect without bind mode |
| Packet rate (Lua, per model) | 250 Hz | Default; more range and robustness. 500 Hz may be tried later for lower latency |

The Pavo20 receiver shipped with the ISM (FCC) domain and would not have bound to an LBT radio,
so it had to be reflashed. BetaFPV warns that flashing the wrong target can damage the hardware;
the web UI only checks the firmware family (`Unified_ESP8285_2400_RX`), so the target must be
chosen correctly in the Configurator.

The manual bind procedure above is the fallback when no binding phrase is set.

| Item | Value |
| --- | --- |
| ELRS version, radio | 3.6.4 (internal module, updated from 3.3.1 on 2026-12-09) |
| ELRS version, Pavo20 receiver | Factory 3.5.6 (ISM2G4), now 3.6.4 (CE_LBT). Target BETAFPV 2.4GHz AIO RX (`Unified_ESP8285_2400_RX`) |
| Flashed 3.6.4 LBT + binding phrase, radio | 2026-12-09, via EdgeTX Passthrough |
| Flashed 3.6.4 LBT + binding phrase, Pavo20 receiver | 2026-12-09, via WiFi (receiver hotspot, 10.0.0.1) |
| Bound | Pavo20 connected via binding phrase, 2026-12-09 |

## Firmware updates

- **EdgeTX:** updated from the factory 2.8.4-RM-Build to **2.12.6** on 2026-12-09 with EdgeTX
  Buddy (buddy.edgetx.org) in DFU mode (radio switched off, USB plugged in), after backing up the
  SD card. On Windows the DFU device "STM32 BOOTLOADER" needs the WinUSB driver, installed with
  Zadig (Options → List All Devices, select STM32 BOOTLOADER only). Update the SD card contents to
  the matching version afterwards. Fallback without drivers: put the firmware in `FIRMWARE/` on
  the SD card and flash from the bootloader (trims outward while powering on).
- **SD card and voice pack:** EdgeTX Buddy did not write the SD card pack, so it was installed by
  hand: `bw128x64.zip` from EdgeTX/edgetx-sdcard (the Boxer is not listed by name; it shares the
  128×64 mono pack with Zorro, TX12 and Pocket) and the `en_gb-libby` voice from
  EdgeTX/edgetx-sdcard-sounds, both unpacked into the SD card root. The voice folder must be
  renamed from `SOUNDS/en_gb-libby` to `SOUNDS/en`, otherwise the radio is silent. Check with
  `edgetx.sdcard.version` in the SD card root.
- **ELRS, internal module:** WiFi update of the Boxer failed with "Could Not Activate The Firmware"
  (both from the Configurator and the web UI), most likely a partition layout issue. Flashing via
  **EdgeTX Passthrough** over USB worked. On Windows this needs the ST VCP driver (STSW-STM32102);
  without it the radio shows up as "Radiomaster Boxer Serial Port" with a warning triangle and the
  COM port cannot be opened. On the radio: SYS → Hardware → USB-VCP = CLI, the Pavo20 model
  selected (internal RF on), and "USB Serial (VCP)" chosen when plugging in.
- **ELRS Lua script:** update after the module. The new ExpressLRS Lua package needs EdgeTX
  2.12.1+ and ELRS 3.5.4+, and is unpacked into the SD card root; older EdgeTX uses the legacy
  script in `/SCRIPTS/TOOLS/`.
- **ELRS:** major versions are not compatible over the air. ELRS 4.x cannot bind with 3.x, so the
  radio module and every receiver must be moved to 4.x together. Until then the radio stays on
  3.x; updating within 3.x (latest 3.6.x) is safe.
