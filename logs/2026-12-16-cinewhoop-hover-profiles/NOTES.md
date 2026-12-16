# 2026-12-16 – Cinewhoop hover and rate profile test

Replaces the log from the first hover on 2026-12-13: that flash dump was full and mixed with
bench sessions. This log was recorded on an erased flash.

| Item | Value |
| --- | --- |
| Aircraft | BetaFPV Pavo20 Pro II with DJI O4 Wide, 138 g take-off weight |
| Firmware | Betaflight 2025.12.5, target `BETAFPVF435` |
| Configuration | [betaflight-2025.12.5.txt](../../config/cinewhoop/betaflight-2025.12.5.txt) (saved 2026-12-16) |
| PID profile | 2 (DJI O4) |
| Flight mode | Angle |
| Battery | B3-01 (LAVA II 3S 580 mAh LiHV), one pack for all sessions; 4.00 V/cell resting afterwards |
| Props | Gemfan 2218, props in |
| Conditions | Indoors, line of sight |

## What was tested

Hovering and gentle turns in all three rate profiles, switched with SC between sessions:

| Rate profile | Name | Rates (Actual) | Throttle limit |
| --- | --- | --- | --- |
| 1 | A1 | 120 / 500 / 0.40 | Scale 70 % |
| 2 | A3 | 120 / 500 / 0.40 | none |
| 3 | SLOW | 60 / 250 / 0.40 | Scale 50 % |

All three behaved as expected; SLOW was noticeably calmer and still climbed.

## Sessions

Summary made with the `orangebox` parser. Motor output is 0–2047, voltage is the pack voltage (3S).
The rate profile per session is taken from the log header (`rates`, `throttle_limit_percent`).

| Session | Profile | Length | Voltage | Mean motor output (M1–M4) | Max motor output |
| --- | --- | --- | --- | --- | --- |
| 1 | SLOW | 2 s | 12.90 → 12.46 V | 209–417 | 700 (armed, no take-off) |
| 2 | SLOW | 52 s | 12.90 → 10.56 V | 644–684 | 2047 |
| 3 | A1 | 39 s | 12.59 → 9.47 V | 656–696 | 2047 |
| 4 | SLOW | 28 s | 12.34 → 10.15 V | 615–710 | 2047 |
| 5 | A1 | 24 s | 12.18 → 10.21 V | 620–702 | 2047 on M3/M4 |
| 6 | A3 | 28 s | 12.07 → 11.34 V | 641–729 | 1118 |

## Observations

- Hover needs about 31–35 % motor output, consistent with the first hover.
- The throttle limit scales the throttle command only. Motors still reach 100 % briefly when the
  PID loop corrects attitude (take-off, landing, sharp turns), also in the SLOW profile. That is
  expected and does not affect the sustained speed that the A1 limit is meant to cap.
- M2 and M4 (front) run a few percent higher than M1 and M3 (rear) on average: the centre of
  gravity sits slightly forward, as expected with the camera at the front.
- Gyro noise is low in calm flight. Session 3 shows large gyro variance from the turns flown.
- Voltage sags to about 3.2 V per cell at the lowest point in session 3 (9.47 V). The sessions ran
  back to back on one pack, which started at 4.30 V per cell; land earlier when doing several
  sessions on one pack.
