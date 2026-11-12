# How we control our step motors

**Superseded** by [Nano motor controller](nano-motor-controller).

## Context and Problem Statement

We have to control 13 step motors. 12 for each liquid dispenser unit and one for the scale lift. The problem is that we have to deal with 2 pins for each step motor (In total 26).

## Considered Options

* Controlling the step motors over a raspberry pi (zero)
* Controlling the step motors over an esp32

## Decision Outcome

Chosen option: "Controlling the step motors over an esp32", because it is easier to control 26 pins.

## Consequences

An ESP32 DevKit only has about 21 GPIOs that are safe as outputs, so 26 pins plus the scale and the LEDs do not fit. This is solved in [shared bay step lines](shared-bay-step-lines).
