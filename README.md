# DCS CALCA Motor Fault & Mode Control Logic

A fault-tolerant motor control sequence built on the **Schneider Electric Foxboro I/A Series** platform, translating a customer-style control narrative into working **CALCA** (Advanced Calculator) program logic — configured in **ArchestrA IDE**, deployed to a live Control Processor, and validated with a self-built test harness in **FoxView/FoxSelect**.

The project takes four plain-English control rules for a single motor and turns them into a working, testable piece of industrial control logic — the same translation process used in real commissioning work, just with a simulated motor standing in for physical hardware.

---

## The narrative logic

The starting point was a set of customer-style control statements, not a diagram or code:

- If the motor is in **Local** mode, `AUTDSR` = the actual running signal, to prevent a mismatch alarm.
- If the motor is in **Remote** mode and flow (`FI0007A`) drops below **72 m³/hr**, an **AUTOSTART** signal forces the motor to start.
- If the motor is in **Remote** mode and flow rises above **288 m³/hr**, an **AUTOSTOP** signal forces the motor to stop.
- If the motor has an electrical **FAULT** at any time, it must stop immediately — with no exceptions for mode.

That last rule is the one that matters most: it applies regardless of Local or Remote, which turned out to expose a real gap in the first pass of the design (see [Design iteration](#design-iteration-catching-the-local-mode-gap) below).

---

## Logic design

The control behavior naturally maps onto a **Set/Reset latch with hysteresis**, plus one override stage added after the fact:



- **Set** (low flow) and **Reset** (high flow OR fault) drive a latch that *holds* its last state whenever flow sits between the two thresholds — deliberate hysteresis, not a gap in the spec.
- **Reset is dominant**: if Set and Reset are both true in the same scan, Reset wins, because a fault should never lose a tie-break against a start condition.
- **Mode Switch** picks between the latch's calculated answer (Remote) and live running feedback (Local).
- **Override** is a second, independent path straight from FAULT into the final output stage — added specifically because Mode Switch alone couldn't guarantee a fault stops the motor while in Local.

### Design iteration: catching the Local-mode gap

Tracing the design by hand with real 1/0 values surfaced a real flaw: if a fault occurred while the motor was in **Local** mode, Mode Switch would faithfully mirror the running feedback (per the Local rule) — and since that feedback has no concept of "fault," `AUTDSR` could end up saying *keep running* during an active fault. The fix was the **Override** block: a second wire from FAULT, bypassing Mode Switch entirely, applied as the last step before the output. This is the difference between code that passes the easy cases and code that actually satisfies "at any time, no exceptions."
<p align="center">
  <img src="https://github.com/user-attachments/assets/68a2849c-5ebb-4ba2-8404-253f8a9e0809" width="600">
</p>


---

## CALCA program

The logic above compiles to a 31-step CALCA program on block `CALCA_005`.

**Tag map**

| Tag | Signal |
|---|---|
| `BI01` | FAULT |
| `BI02` | MODE (1 = Remote, 0 = Local) |
| `BI03` | RUNNING (feedback) |
| `RI01` | FI0007A (flow) |
| `BO01` | AUTDSR (output to GDEV) |

**Memory registers**

| Register | Role |
|---|---|
| `M01` | Latch state (Q) — persists across scans |
| `M02` | Scratch: is flow > 288? |
| `M03` | Scratch: is flow < 72? |
| `M04` | Scratch: combined reset condition |
| `M05` | Scratch: Mode Switch's chosen candidate, held for the override check |
| `M06` | Constant: 288 |
| `M07` | Constant: 72 |

*(Constants live in registers rather than as inline literals because CALCA's literal operands are limited to roughly 0–127 — a real constraint hit and worked around during development.)*

```
SUB RI01 M06        ; flow − 288
SSP M02              ; M02 = 1 & skip if positive
CLR M02
SUB RI01 M07        ; flow − 72
SSN M03              ; M03 = 1 & skip if negative
CLR M03
IN BI01
OR M02
OUT M04              ; M04 = reset condition (fault OR high flow)
IN M04
BIF 14                ; not reset → check set condition
CLR M01               ; reset-dominant: force latch off
GTO 17
IN M03
BIF 17                ; not low-flow → hold state
SET M01               ; set latch on
IN BI02
BIT 21                ; Remote → use latch
IN BI03               ; Local → use running feedback
GTO 22
IN M01
OUT M05               ; save Mode Switch's candidate
IN BI01                ; fault override check
BIF 27
CLR BO01              ; fault → force stop, bypassing everything above
GTO 29
IN M05
OUT BO01
END
```
<p align="center">
  <img src="https://github.com/user-attachments/assets/2432db8a-751c-4dc2-8f85-a906c174943c" width="600">
</p>


## Supporting blocks

| Block | Type | Purpose |
|---|---|---|
| `CALCA_005` | CALCA | The control logic itself |
| `GDEV_002` | GDEV (general device) | Simulated motor — accepts `AUTDSR` as its desired-state input while in Auto |
| `FAULT_TEST` | CIN | Manually forceable FAULT input, `IOMOPT = 0` (no FBM required) |
| `MODE_TEST` | CIN | Manually forceable Local/Remote input |
| `RUNNING_TEST` | CIN | Manually forceable running-feedback input |
| `FI0007A_TEST` | AIN | Manually forceable flow value, `IOMOPT = 2` (input from another block, not an FBM) |
<p align="center">
  <img src="https://github.com/user-attachments/assets/85d864ad-145e-4b6e-bc1d-b868388d74bb" width="600">
</p>


Since no physical hardware existed to drive real signals, the four test blocks stand in for field instrumentation — a technique explicitly supported by CIN/AIN's "permit configuration without FBM" option, letting every input be forced directly from a FoxView faceplate during testing.

---

## Test matrix

Each case was traced by hand first, then verified live against `GDEV_002`'s `AUTDSR` and `CALCA_005`'s memory registers:

| # | FAULT | Mode | Flow | Expected `AUTDSR` | Validates |
|---|---|---|---|---|---|
| 1 | 0 | Remote | 50 | **1** | Low-flow Set path |
| 2 | 0 | Remote | 350 | **0** | High-flow Reset path |
| 3 | 0 | Remote | 150 | *unchanged* | Hysteresis / hold behavior |
| 4 | 0 | Local | RUNNING = 1 → 0 | mirrors RUNNING | Local-mode bypass |
| 5 | 1 | Remote | 50 | **0** | Fault beats a start condition |
| 6 | 1 | Local | RUNNING = 1 | **0** | The Override fix — fault beats Local mode too |

Test 6 is the case that matters most: without the Override block, this test fails, since Mode Switch alone has no path to react to FAULT while in Local.

---

## Deployment notes

Two real configuration issues were hit and resolved during this build, worth documenting since they aren't obvious from the block diagrams alone:

- **CALCA and GDEV blocks default to Manual mode** on this template — the program will not execute (and `AUTDSR` will have no effect on the motor) until both blocks are explicitly set to **Auto** on their Mode tab, then redeployed.
- **Memory register constants (`M06`, `M07`) are configuration-time values**, set on the block's *Memory Registers* tab in ArchestrA IDE — not something a FoxView operator display can write to. A misconfigured constant here (left at its 0.0 default) silently breaks every threshold comparison downstream without throwing an error.

---

## Tech stack

`Schneider Electric Foxboro I/A Series` · `ArchestrA IDE` · `CALCA Programming` · `FoxView` · `FoxSelect` · `System Manager`



## Notes

Built in a hardware-free training environment — `FAULT_TEST`, `MODE_TEST`, `RUNNING_TEST`, and `FI0007A_TEST` simulate field inputs that would otherwise arrive from real instrumentation and a physical Local/Remote selector switch. The control logic, CALCA programming, and Auto/Manual deployment behavior are otherwise representative of a real Foxboro I/A Series commissioning workflow.
