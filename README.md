# 8-Bit Barrel Shifter (Combinational Logic)

An **8-bit logical left barrel shifter** built on breadboards using six **74157 (2×1 MUX) ICs**. It shifts an 8-bit input left by 0 to 7 positions in a single combinational step, with no clock. Built as a 2-member group project for *Digital Logic Design*.

## Key Features

* **3-Stage MUX Network:** Uses 24 `2×1` multiplexers (`6 ICs × 4`) across three stages controlled by `S0`, `S1`, and `S2` (shifting by 1, 2, and 4 bits) so any shift from 0 to 7 happens in one step. Vacated bits are filled with logic `0`.
* **Hardware Setup:** Built across three breadboards with 8 data switches (`D0–D7`), 3 select switches (`S0–S2`), and 8 output LEDs with `440 Ω` resistors on a 5 V supply.

## Repository Contents

* `barrel_shifter_report.pdf` — Full project report with block/circuit diagrams, component pinouts, working explanation, and breadboard test photos for each shift case.
