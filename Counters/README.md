# 4-bit Up Counter in Verilog

## Description

This project implements a 4-bit up counter. The count increments on each rising edge of the clock.

## Reset Behaviour

The reset is **active-high and asynchronous**. It is included in the event control as `posedge reset`, so asserting reset clears the count without waiting for a clock edge.

## Files

- `up_counter.v` — RTL counter module
- `up_counter_tb.v` — clock and reset testbench
- `waveform _counter.jpg` — saved simulation waveform

## Tools

- Verilog HDL
- EDA Playground
- EPWave
