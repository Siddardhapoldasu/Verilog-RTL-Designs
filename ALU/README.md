# 4-bit ALU using Verilog HDL

This project implements a combinational 4-bit Arithmetic Logic Unit using Verilog HDL. Two 4-bit operands (`a`, `b`) and a 3-bit select signal (`sel`) control the operation.

## Operations Implemented

| Select (`sel`) | Operation |
|---|---|
| `000` | Addition (`a + b`) |
| `001` | Subtraction (`a - b`) |
| `010` | Bitwise AND |
| `011` | Bitwise OR |
| `100` | Bitwise XOR |
| `101` | Bitwise NOT of A (`~a`) |
| `110` | Left shift A by one (`a << 1`) |
| `111` | Right shift A by one (`a >> 1`) |

This table reflects the current case statements in `alu.v`.

## Files

- `alu.v` — ALU RTL module
- `alu_tb.v` — testbench that applies all eight select values
- `waveform.jpg` — saved simulation waveform

## Simulation

The design was simulated using EDA Playground and inspected with EPWave, as documented for this project.
