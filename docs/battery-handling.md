# Battery handling

Rules for charging, storing, transporting and disposing of the lithium batteries used in this lab.
They apply to every pack, from the radio's cells to the flight packs. The manufacturer's
instructions for a specific battery or charger always take precedence over this document.

## Battery types in use

| Use | Chemistry | Cells | Notes |
| --- | --- | --- | --- |
| 5" quad flight packs | LiPo | 6S | XT60 discharge connector, JST-XH balance lead |
| Cinewhoop flight packs | LiHV | 3S | XT30 discharge connector, JST-XH balance lead |
| Radio transmitter | Li-ion (18650) | 2 cells | Charged in the radio over USB-C |
| Toy drone (teardown) | LiPo | 1S | Charged over micro-USB on the pack itself (built-in charge and protection circuit), not with the balance charger. Inspected and measured before any charging. |
| Goggles and other devices | Li-ion, built in | | Charged over USB-C as specified by the manufacturer |

### Voltages per cell

| Chemistry | Full | Storage | Lowest after a flight (rested) | Absolute minimum |
| --- | --- | --- | --- | --- |
| LiPo | 4.20 V | 3.80–3.85 V | 3.50 V | 3.30 V |
| LiHV | 4.35 V | 3.80–3.85 V | 3.50 V | 3.30 V |
| Li-ion (18650) | 4.20 V | about 3.6–3.7 V | 3.0 V | 2.5 V |

A LiHV pack can be charged in LiPo mode (it will just hold less charge), but a LiPo pack must
**never** be charged in LiHV mode.

## Labelling and log

Every flight pack gets an ID written on the pack, for example `B6-01` for the first 6S pack and
`B3-01` for the first 3S pack. The log below records each pack's condition, so that a pack that
degrades can be identified and retired.

| ID | Chemistry | Cells | Capacity | Bought | Internal resistance per cell (new) | Status |
| --- | --- | --- | --- | --- | --- | --- |
| B3-01 | LiHV | 3S | 580 mAh | 2026-11 | 40 / 33 / 34 mΩ | In use |
| B3-02 | LiHV | 3S | 580 mAh | 2026-11 | 44 / 51 / 43 mΩ | In use |
| B3-03 | LiHV | 3S | 580 mAh | 2026-11 | 28 / 47 / 40 mΩ | In use |
| B3-04 | LiHV | 3S | 580 mAh | 2026-11 | 25 / 29 / 37 mΩ | In use |

Intake checks: [B3-01 – B3-04](../test-data/2026-11-19-cinewhoop-battery-intake/NOTES.md).

### What is logged

Exact cycle counts are not tracked: internal resistance (IR) says more about a pack's condition
than the number of cycles. The log is kept light so that it is actually kept:

- **IR now and then**, about every tenth charge or once a month. The charger shows it only during
  a balance charge. Readings vary by up to about 10 mΩ between attempts, so take two readings and
  average them.
- **Always log anomalies:** a crash, swelling, a pack that got hot, a flight that ended unusually
  early, or one cell that differs clearly from the others.
- **Approximate use** is enough, for example "about 20 cycles".

Warning signs: IR clearly above the value when new (for example doubled), or one cell drifting
away from the others. Such a pack is on its way out.

### Condition log

| Date | ID | IR per cell | Approx. cycles | Note |
| --- | --- | --- | --- | --- |
| 2026-12-16 | B3-01 | – | 1 | Six short hover sessions back to back. 4.00 V/cell resting afterwards, stored at 3.85 V/cell. |
| 2026-12-13 | B3-04 | – | 1 | First flights. Resting voltage after landing 11.68 V (3.89 V/cell). |

## Receiving new batteries

1. Check the pack visually: no swelling, dents, torn wrap or damaged leads.
2. Measure each cell on the balance lead with a multimeter. New packs are shipped at storage
   voltage, about 3.7–3.9 V per cell, with less than 0.05 V between cells.
3. A cell below 3.5 V, or a large difference between cells, is reported to the seller before use.
4. Label the pack and add it to the log.
5. Store it at storage voltage until it is used.

Measurements go in `test-data/YYYY-MM-DD-battery-intake/`.

Every cinewhoop pack carries the operator ID label (public part only), since there is no room
on the frame. Label new packs before their first flight.

## Charging

- **Always balance charge.** Both the discharge lead and the balance lead are connected.
- **Check chemistry and cell count** on the charger before starting: LiPo or LiHV, and the
  number of cells, must match the pack.
- **Charge current 1C** as the default, meaning the capacity in Ah as amps (a 1.38 Ah pack is
  charged at 1.4 A). Higher only if the manufacturer allows it.
- **Never unattended.** Someone stays in the room while a pack is charging.
- **Fireproof surface.** Charge on a non-flammable surface (stone, tile, metal) or in a LiPo bag,
  away from curtains, paper and other flammable material.
- **Room temperature.** A pack that is hot after a flight, or cold from outside, is left to reach
  room temperature before charging.
- **Charge shortly before flying.** Full packs are not left lying around. A pack charged but not
  flown is returned to storage voltage within a day or two.
- **Adapters.** Only adapters with the correct polarity are used. A new or home-made adapter is
  checked with a multimeter before the first charge.

![Two 3S LiHV packs in storage mode on the charger](images/battery-charger-storage-3s-lihv.jpg)

*Two cinewhoop packs in storage mode: chemistry LiHV, 3S, target 3.85 V per cell, charged
through XT60-to-XT30 adapters with the balance leads connected. The charger shows the lowest and
highest cell voltage (3.825–3.832 V and 3.843–3.849 V), so the cells stay within 0.01 V of each
other.*

## Flying

- The flight controller shows battery voltage in the OSD. The flight is ended at about
  3.5 V per cell under light load.
- After landing, disconnect the battery before handling the drone.
- Check the pack after a crash. A pack that is dented, punctured or swollen is retired, see
  below.

## Storage

- **Storage voltage** (3.80–3.85 V per cell for LiPo and LiHV) whenever the pack will not be
  flown within a day or two. Use the charger's storage mode.
- **Fire-resistant container.** Packs are stored in a LiPo bag or a metal box with a lid that
  is not airtight, so that gas can escape. The lab uses a steel ammunition box (cal. 50, inner
  size about 28 × 14 × 18 cm) with the rubber gasket removed from the lid. A sealed box would
  build up pressure if a pack vents, which is more dangerous than a box that leaks. The box
  stands on a non-flammable surface, away from paper and textiles.
- **Cool and dry, room temperature.** Not in a car, a cold garage or direct sunlight.
- **Connectors protected** so that they cannot short-circuit against each other or metal.
- A smoke alarm in the room where batteries are stored and charged.
- **Long storage.** Check the voltage about once a month and top up to storage voltage if needed.

## Transport

- At storage voltage, in a LiPo bag, with connectors covered.
- In a car: not in direct sun and not left in a parked car.
- Flying commercially: lithium batteries go in hand luggage only, never in checked baggage, and
  the airline's limits apply (usually up to 100 Wh per pack without approval).

## Damaged or worn-out batteries

A pack is retired if it is swollen, punctured, has damaged wrap or leads, cannot hold a balanced
charge, or has been discharged below the absolute minimum.

1. Move it to a non-flammable place outdoors or into a metal container, away from other packs.
2. Do not charge it.
3. Tape over the connectors.
4. Hand it in for recycling as a battery (the battery container at a recycling centre or in a
   shop that sells batteries).

A pack that becomes hot, smokes or starts to swell during charging or storage: disconnect the
charger if it can be done safely, move away and keep the room ventilated. Never carry a burning
battery through the house.

## In case of fire

1. Get people out and call 112.
2. Lithium battery fires cannot be smothered effectively and can re-ignite. Water cools the
   surroundings and the pack. Sand or a fire blanket limits the spread.
3. Ventilate afterwards. The smoke is toxic.

## Related

- [01 – Regulations](01-regulations.md)
- [test-data](../test-data/README.md) for battery measurements
