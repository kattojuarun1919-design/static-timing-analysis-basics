# Static Timing Analysis Basics

## Objective
This repository documents my learning and practice of timing analysis concepts used in ASIC Physical Design.


## What is Static Timing Analysis (STA)?

Static Timing Analysis is a method used to verify whether a digital design meets timing requirements **without simulation**.

It checks:
- Setup violations
- Hold violations
- Critical paths
- Timing slack

STA ensures the chip works correctly at the target clock frequency.


## Timing Path Model

A typical synchronous timing path:

Launch Flip-Flop → Combinational Logic → Capture Flip-Flop

The goal is to ensure data arrives **on time and stable** before the next clock edge.


## Setup Time Condition

To avoid setup violation:

Data Arrival Time ≤ Required Time

Where:

Arrival Time = Clock-to-Q + Combinational Delay  
Required Time = Clock Period − Setup Time

Slack = Required − Arrival

If Slack < 0 → Setup Violation.


## Hold Time Condition

To avoid hold violation:

Data Arrival Time ≥ Hold Time Requirement

If data changes too early after clock edge → Hold violation occurs.


## Example Calculation

Given:

Clock Period = 5 ns  
Clock-to-Q Delay = 0.5 ns  
Combinational Delay = 3 ns  
Setup Time = 0.5 ns  

Arrival Time = 0.5 + 3 = 3.5 ns  
Required Time = 5 − 0.5 = 4.5 ns  

Slack = 4.5 − 3.5 = 1 ns

Result: No timing violation.


## Why STA is Important in Physical Design

During backend implementation:
- Placement changes wire length → affects delay.
- Routing introduces parasitics (R and C).
- Clock Tree introduces skew.

STA is used repeatedly to achieve **timing closure** before tapeout.

---

## Learning Outcome

Through this study I aim to:
- Understand timing mathematically.
- Build intuition for delay and violations.
- Prepare for ASIC Physical Design roles.
