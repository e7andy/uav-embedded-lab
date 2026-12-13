# 2026-12-13 – Cinewhoop first hover

| Item | Value |
| --- | --- |
| Aircraft | BetaFPV Pavo20 Pro II with DJI O4 Wide, 138 g take-off weight |
| Firmware | Betaflight 2025.12.5, target `BETAFPVF435` |
| Configuration | [betaflight-2025.12.5.txt](../../config/cinewhoop/betaflight-2025.12.5.txt) |
| PID / rate profile | 2 (DJI O4) / 1 (A1, throttle limit 70 %) |
| Flight mode | Angle |
| Battery | B3-04 (LAVA II 3S 580 mAh LiHV), charged to 4.35 V/cell; 11.68 V resting after landing |
| Props | Gemfan 2218, props in |
| Conditions | Indoors, line of sight (no goggles) |

## What was tested

First hovers at 0.5–1 m with small roll, pitch and yaw inputs, repeated a few times.

## Observations

- Correct response on roll, pitch, yaw and throttle.
- Fairly stable. Drift was caused by the drone's own prop wash moving it around indoors;
  later hovers were steadier.

## Log file

`BTFL_BLACKBOX_LOG_PAVO20_PRO_II_20261213_165331_BETAFPVF435.BBL` is a full dump of the 16 MB
onboard flash. It holds 17 log sessions, including bench arming from the configuration days, and
the flash was full when it was read out, so the last hover may be cut short. The flash was to be
erased after the download.

## Quick analysis

Per-session summary made with the `orangebox` parser (sessions 5–17 shown; 1–4 are short bench
sessions). Motor output is 0–2047, voltage is the pack voltage (3S).

| Session | Length | Max throttle | Voltage | Mean motor output | Comment |
| --- | --- | --- | --- | --- | --- |
| 7 | 82 s | 1644 | 12.70 → 11.02 V | 371–636 | Flight |
| 9 | 66 s | 1593 | 12.79 → 10.65 V | 378–888 | Flight |
| 11 | 9 s | 1000 | 12.14 → 9.85 V | 453–531 | Throttle at zero but motors at 100 %: the bench I-term wind-up without props |
| 13 | 56 s | 1276 | 11.64 → 10.13 V | ~260 | Low throttle |
| 16 | 73 s | 1501 | 12.77 → 9.71 V | 613–677 | Flight |

Observations:

- Hover needs roughly 25–35 % motor output, which leaves plenty of headroom.
- Gyro noise is low (standard deviation of a few tens of raw units in flight), with no sign of
  vibration problems.
- Voltage sags to about 3.2–3.3 V per cell at the lowest points under load. The packs recover
  afterwards, but landing at about 3.5 V per cell (resting) protects them.
- All four motors reach 100 % in several sessions: punches on take-off, plus the bench wind-up.
