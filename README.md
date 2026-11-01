> **Archived.** This project is superseded by
> [prefix-adder-alu-sky130](https://github.com/vikyathhj-ui/prefix-adder-alu-sky130). Its STA work, with
> per-corner critical paths of a signed-off SKY130 design, a timing fix and its measured effect, is
> in [`docs/STA_REPORT.md`](https://github.com/vikyathhj-ui/prefix-adder-alu-sky130/blob/main/docs/STA_REPORT.md).
> The original content below is kept unchanged for reference.


# Complete VLSI STA & Timing Closure Project (SKY130 + OpenLane)

## Project Overview
This project demonstrates a complete ASIC Physical Design and Static Timing Analysis (STA) flow using:
- OpenLane
- OpenROAD
- OpenSTA
- SKY130 PDK
- Yosys
- Magic VLSI
- KLayout

## Flow Covered
1. RTL Design
2. Synthesis
3. Floorplanning
4. Placement
5. Clock Tree Synthesis
6. Routing
7. RC Extraction
8. Static Timing Analysis
9. Timing Closure
10. Physical Verification
11. GDSII Generation

---

## Project Structure

```
sta_timing_closure_project/
├── designs/
│   └── alu32/
│       ├── src/
│       ├── config.json
│       ├── constraints/
│       ├── scripts/
│       ├── reports/
│       └── docs/
├── opensta/
├── timing_reports/
├── automation/
└── final_metrics/
```

---

## RTL Design Used
32-bit ALU

Operations:
- ADD
- SUB
- AND
- OR
- XOR
- Shift

---

## Important Timing Concepts

### Setup Timing
Data must arrive BEFORE the setup window.

Setup Slack:
```
Setup Slack = Required Arrival Time - Actual Arrival Time
```

### Hold Timing
Data must remain stable AFTER the clock edge.

Hold Slack:
```
Hold Slack = Actual Arrival Time - Required Hold Time
```

### Critical Path
The longest combinational delay path.

### Timing Closure
Process of fixing:
- Setup violations
- Hold violations
- Excessive fanout
- Poor clock skew

---

## Commands

### Start Docker
```bash
make mount
```

### Run OpenLane Flow
```bash
./flow.tcl -design alu32
```

### Run OpenSTA
```bash
sta opensta/run_sta.tcl
```

---

## Metrics To Analyze
- Propagation Delay
- Critical Path Delay
- Setup Slack
- Hold Slack
- Area
- Power
- Wire Length
- Fanout
- Frequency
- PDP
- ADP

---
In conclusion this project demonstrates:
- ASIC backend flow understanding
- Timing closure methodology
- Open-source ASIC toolchain expertise
- Multi-corner STA
- Physical design optimization

