# How the 13 motors fit on the ESP32 pins

## Context and Problem Statement

[step motor control](step-motor-control) counts 26 pins for 13 motors. An ESP32 DevKit only has about 21 GPIOs that are safe as outputs, and the scale (2 pins) and 12 bay LEDs need more.

## Considered Options

* A bigger board or GPIO expanders for all STEP and DIR lines.
* **Shared STEP and DIR:** only one bay pours or tilts at a time, so all 12 bay drivers share one STEP and one DIR line, and each driver is switched on through its ENABLE pin. ENABLE and LED lines go through shift registers.

## Decision Outcome

Chosen option: "Shared STEP and DIR". The 12 ENABLE lines and 12 LEDs run through 4x 74HC595 (3 GPIOs). The lift has its own STEP, DIR and ENABLE. With the HX711, that is 10 GPIOs in total.

## Consequences

* Only one bay can move at a time. The hub answers `busy` to anything else.
* A bay that is tilted for bottle insertion must go back to 0 before another bay can move.
* Pin map: [docs/hardware.md](https://github.com/Thiedze/CWAutoJuiceHub/blob/main/docs/hardware.md).
* **Still to confirm against the real wiring.**
