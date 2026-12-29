# 4-Bit Synchronous Up/Down Counter

A 4-bit counter simulated and studied in DSCH as part of VLSI Design Laboratory work. It is based on the `CounterUpDown` example schematic for DSCH.

![Simulation](counter.gif)

## Circuit
Four D flip-flops share one clock and store the count. Four full adders calculate the next value by adding 1 to count up, or subtracting 1 to count down.

| Signal | Direction | Description |
|---|---|---|
| Clock | Input | Common clock |
| Reset | Input | Clears the count to 0000 |
| UpDown | Input | 0 = count up, 1 = count down |
| Q3–Q0 | Output | 4-bit count |

| UpDown | Sequence |
|---|---|
| 0 | 0, 1, 2 … 15, then 0 |
| 1 | 0, 15, 14 … 1, then 0 |

## Tools
- DSCH: schematic, logic simulation and Verilog export
- Microwind: layout

## Files
| File | Description |
|---|---|
| `CounterUpDown.sch` | DSCH schematic |
| `CounterUpDown.v` | Verilog netlist, edited from the DSCH export |
| `CounterUpDown.MSK` | Microwind layout |
| `counter.gif` | Simulation recording |

## How to Run
Open `CounterUpDown.sch` in DSCH, start the simulation, and use the Reset and UpDown switches.
