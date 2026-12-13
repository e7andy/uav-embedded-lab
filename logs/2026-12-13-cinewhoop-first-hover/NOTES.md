# 2026-12-13 – Cinewhoop first hover

| Item | Value |
| --- | --- |
| Aircraft | BetaFPV Pavo20 Pro II with DJI O4 Wide, 138 g take-off weight |
| Firmware | Betaflight 2025.12.5, target `BETAFPVF435` |
| Configuration | [betaflight-2025.12.5.txt](../../config/cinewhoop/betaflight-2025.12.5.txt) |
| PID / rate profile | 2 (DJI O4) / 1 (A1, throttle limit 70 %) |
| Flight mode | Angle |
| Battery | LAVA II 3S 580 mAh LiHV, charged to 4.35 V/cell |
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

Analysis (gyro noise, motor output, voltage sag) still to be done in Blackbox Explorer.
