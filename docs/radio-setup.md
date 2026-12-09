# Radio setup

Setup of the main radio (RadioMaster Boxer, EdgeTX, internal ExpressLRS 2.4 GHz). The spare T8L is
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

The Sim model is made as a copy of the Pavo20 model with RF set to Off, so that switches and
rates trained in the simulator match the real aircraft.

## Channel order

Betaflight expects AETR on channels 1–4. The AUX assignments below are the factory modes in the
Pavo20 configuration ([factory diff](../config/cinewhoop/betaflight-2025.12.5-factory.txt)).

| Channel | Betaflight | Function |
| --- | --- | --- |
| CH1 | Roll (A) | |
| CH2 | Pitch (E) | |
| CH3 | Throttle (T) | |
| CH4 | Yaw (R) | |
| CH5 | AUX1 | Arm (high) |
| CH6 | AUX2 | Angle (low), Horizon (mid), Acro (high) |
| CH7 | AUX3 | Beeper (high) |
| CH8 | AUX4 | Turtle mode / flip over after crash (high) |
| CH9 | AUX5 | Further mode (to verify in the Modes tab) |

Switch positions on the radio are to be filled in once the mixes are done.

## Binding

1. Check that the ELRS major version on the radio (Tools → ExpressLRS) matches the receiver.
2. Put the receiver in bind mode: `bind_rx` in the Betaflight CLI, or connect and disconnect the
   battery three times.
3. Select **[Bind]** in the ExpressLRS script. A solid LED on the receiver means bound.
4. Check in the Betaflight Receiver tab that every stick and switch moves the right channel in the
   right direction.

A binding phrase (flashed into both ends) removes the need for step 2–3 and may be set up later.

| Item | Value |
| --- | --- |
| ELRS version, radio | *to be filled in* |
| ELRS version, Pavo20 receiver | *to be filled in* |
| Bound | *to be filled in* |
