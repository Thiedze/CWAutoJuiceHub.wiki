# How the 13 motors share their pins

## Context and Problem Statement

13 motors need 26 pins for STEP and DIR, plus ENABLE, the scale and 12 bay LEDs. The [Nano motor controller](nano-motor-controller) has far fewer pins.

## Considered Options

* A bigger board or GPIO expanders for all STEP and DIR lines.
* **Shared STEP and DIR:** only one bay pours or tilts at a time, so all 12 bay drivers share one STEP and one DIR line, and each driver is switched on through its ENABLE pin. ENABLE and LED lines go through shift registers.

## Decision Outcome

Chosen option: "Shared STEP and DIR". STEP, DIR and the ENABLE lines run through an SX1509 I/O expander on the Nano's I2C bus (2 pins). Bay 1: STEP = I/O 1, DIR = I/O 2, ENABLE = I/O 3.

## Consequences

* Only one bay can move at a time. The Nano answers `busy` to anything else.
* A bay that is tilted keeps its driver on, so it would follow the shared STEP line: it must go back to 0 before another bay can move.
* STEP over I2C limits the step rate to about 320 steps per second.
* Wiring: [docs/hardware.md](https://github.com/Thiedze/CWAutoJuiceHub/blob/main/docs/hardware.md). Bay 1 is wired and tested; LEDs and more bays (a second SX1509 if 16 I/Os are not enough) come later.
