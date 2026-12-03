# 8-Bit Barrel Shifter (Combinational Logic)

A purely combinational **8-bit logical left barrel shifter** built from scratch using **six 74157 (Quad 2×1 Multiplexer) ICs** across three breadboards. Executes **0-to-7 bit shifts** in a single step without clock pulses or sequential shift registers.

## Key Features

* **3-Stage Binary-Weighted MUX Network:** Uses 24 `2×1` multiplexers ($8 \times 3$) arranged in three cascaded stages controlled by selection lines `S2:S0`:
  i. **Stage 1 (`S0`):** Shifts input data `D0–D7` left by **1 bit** with logic-`0` (GND) padding.
  ii. **Stage 2 (`S1`):** Shifts Stage 1 outputs left by **2 bits** with 2 grounded LSB inputs.
  iii. **Stage 3 (`S2`):** Shifts Stage 2 outputs left by **4 bits** with 4 grounded LSB inputs.
* **Single-Step Combinational Execution:** Routes bits directly through combinational logic paths, eliminating multi-cycle clock delays.
* **Hardware Build & Validation:** Tested across three breadboards with 11 toggle switches (`D0–D7` inputs and `S0–S2` select lines), eight $440\,\Omega$ current-limiting resistors, and an 8-LED output array verified across 1-bit (`001`), 2-bit (`010`), and 4-bit (`100`) shift states.

## Repository Contents

* `barrel_shifter_report.pdf` — Complete project report with MUX gate diagrams, truth tables, 74157 pinouts, and breadboard hardware test photos.
