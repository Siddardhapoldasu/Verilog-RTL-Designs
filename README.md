# Verilog RTL Designs

A collection of Verilog HDL exercises covering combinational and sequential digital logic. The repository currently contains working RTL and testbench files for a 4-bit ALU and a 4-bit up counter.

## Implemented Designs

### 1. 4-bit Arithmetic Logic Unit (ALU)

**Files:** [alu.v](ALU/alu.v), [alu_tb.v](ALU/alu_tb.v)

The combinational ALU accepts two 4-bit operands (`a`, `b`) and a 3-bit select input (`sel`). The RTL implements these operations:

| `sel` | Operation in RTL |
|---|---|
| `000` | Addition: `a + b` |
| `001` | Subtraction: `a - b` |
| `010` | Bitwise AND |
| `011` | Bitwise OR |
| `100` | Bitwise XOR |
| `101` | Bitwise NOT of `a` |
| `110` | Left shift of `a` by one |
| `111` | Right shift of `a` by one |

[ALU simulation waveform](ALU/waveform.jpg)

### 2. 4-bit Up Counter

**Files:** [up_counter.v](Counters/up_counter.v), [up_counter_tb.v](Counters/up_counter_tb.v)

A 4-bit counter that increments on each rising edge of the clock. It has an **active-high asynchronous reset**, implemented with `posedge reset` in the sensitivity list.

[Counter simulation waveform](Counters/waveform%20_counter.jpg)

## Repository Structure

```text
.
├── ALU/
│   ├── alu.v
│   ├── alu_tb.v
│   ├── README.md
│   └── waveform.jpg
├── Counters/
│   ├── up_counter.v
│   ├── up_counter_tb.v
│   ├── README.md
│   └── waveform _counter.jpg
├── FSM/
├── Sequence_Detector/
├── UART/
└── up_counter.v
```

The `FSM`, `Sequence_Detector`, and `UART` directories are placeholders at present; they do not yet contain RTL implementations. The root-level `up_counter.v` is also present alongside the counter implementation in `Counters/`.

## Tools

- Verilog HDL
- EDA Playground / EPWave for the documented waveform exercises

## Next Steps

Planned additions include finite-state machines, sequence detectors, and UART RTL modules with their own testbenches and simulation waveforms.
