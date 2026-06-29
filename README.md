# PLC Conveyor Sorter

A simulated conveyor-sorting system built in **TIA Portal (SCL)** on an S7-1212C. A box sensor triggers a routing decision, and the system diverts the box left, right, or straight through based on which gate sensors are active.

This was the second of three self-study PLC projects, built to move from single-path sequencing (a traffic light) into a system with real branching decisions — the first project in the track where "what happens next" actually depends on more than just a timer.

---

## What it does

| State | Behavior |
|---|---|
| **IDLE** | Waiting state. Transitions in once a box is detected by `Box_Sensor`. |
| **ROUTE_STRAIGHT** | Neither gate is active — the box passes straight through to `Out_Straight`. |
| **ROUTE_LEFT** | `Gate1` is active — diverts the box to `Out_Left`. |
| **ROUTE_RIGHT** | `Gate2` is active — diverts the box to `Out_Right`. |
| **RESET** | Clears the routing outputs and returns the system to IDLE, ready for the next box. |

Routing is a single `CASE`-based state machine, built as a standalone function block (`Block_1`, `FB1`), checked against `Box_Sensor`, `Gate1`, and `Gate2` to decide which of the three output paths to activate.

## Why this one mattered

Compared to the traffic light before it, this was the first project where the state machine had to make an actual decision rather than just advance on a timer — the routing logic had to read sensor state and branch correctly to one of three outputs, with no ambiguity about which path should be active at any given moment. It's a small step in scope, but a meaningful one: most real industrial logic is decision-driven, not just sequence-driven, and this was the first build that practiced that directly.

## Project structure

```
/src
  ConveyorSorter.scl       — main function block (5-state CASE routing logic)
/docs
  state-diagram.png         — visual overview of the routing states
```

## Built with

- Siemens TIA Portal (SCL / Structured Control Language)
- S7-1212C (simulated via PLCSIM)

## Background

This is one of three self-study PLC projects — alongside a [traffic light controller](#) (the starting point, built in both ladder logic and SCL) and a [batch-mixing process capstone](#) (PID control, UDTs, and a full safety-fault layer) — built while teaching myself industrial control fundamentals from the ground up.

## Status

Logic is complete and compiles clean with zero errors. Live force-testing in PLCSIM is the one remaining step before calling this fully verified end-to-end.
