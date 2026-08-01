# Half Adder using Verilog

## Overview

A Half Adder is a combinational logic circuit that adds two single-bit binary numbers. It has two inputs (A and B) and produces two outputs:

- Sum (S)
- Carry (C)

## Truth Table

| A | B | Sum | Carry |
|---|---|-----|-------|
| 0 | 0 |  0  |   0   |
| 0 | 1 |  1  |   0   |
| 1 | 0 |  1  |   0   |
| 1 | 1 |  0  |   1   |

## Logic Equations

- Sum = A XOR B
- Carry = A AND B

## Files

- `half_adder.v` – Verilog design
- `half_adder_tb.v` – Testbench
- `simulation_result.png` – Simulation waveform

## Software Used

- Xilinx Vivado / ModelSim / Icarus Verilog
- GTKWave (optional)

## Expected Output

| A | B | Sum | Carry |
|---|---|-----|-------|
|0|0|0|0|
|0|1|1|0|
|1|0|1|0|
|1|1|0|1|

## Author

Your Name