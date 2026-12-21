# 2026-12-21 – Logic analyser first test: micro:bit UART

First end-to-end test of the [Pico logic analyser](../../docs/logic-analyser.md).

| Item | Value |
| --- | --- |
| Analyser | Raspberry Pi Pico H, gusmanb/logicanalyzer firmware `LOGIC_ANALYZER_PICO_V6_0`, software 6.0.1 |
| Source | BBC micro:bit, program in [logic-analyser.md](../../docs/logic-analyser.md#program-makecode) |
| Wiring | micro:bit P0 (TX) → resistor lead → GP2 (channel 1, named `TX`); micro:bit GND → GND rail |
| Signal | UART 115200 baud, 8N1, idle high, 3.3 V |
| Capture | 2 MHz, 400 pre-trigger + 8 000 post-trigger samples (4.2 ms), the recommended settings |
| Trigger | Edge, negative (falling), channel 1 |
| File | `microbit-uart-hello.lac` (LogicAnalyzer capture, JSON) |

## Result

Decoded with the UART decoder in LogicAnalyzer, and cross-checked by decoding the samples in
the file directly (start bit at the falling edge, bits sampled mid-bit at 17.4 samples per bit):

```
"Hello UAV" + 20 spaces + CR LF   (32 bytes, 0 framing errors)
48 65 6C 6C 6F 20 55 41 56 20 … 20 0D 0A
```

- The line starts at sample 399, right after the 400 pre-trigger samples, and the last byte
  starts at sample 5 785 (2.7 ms later); the remaining 1.2 ms of the capture is idle high.
- This capture replaces a first one at 1 MHz with 100 000 post-trigger samples (100 ms), which
  decoded identically but was almost all idle time.
- MakeCode's `write_line` padded the 11-byte line to 32 bytes with spaces before CR LF.

## Lessons

- Channels must be named in the capture settings before the sigrok decoders can select them.
- The decoder shows hex by default; `48 65 6C` is `Hel`.
- At 10 MHz with too few post-samples the line was cut short; the capture length has to cover
  the whole message (about 2.8 ms here).
- Repeated "Hello" lines make it hard to catch a button press; slow or remove the loop for that.
