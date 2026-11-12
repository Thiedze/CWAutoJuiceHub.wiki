# How a pour knows when to stop

**Superseded** by [Nano motor controller](nano-motor-controller): there is no scale yet, so a pour is timed with a calibrated flow. When the scale is fitted, the stop by weight below will run on the Pi instead of the ESP32.

## Context and Problem Statement

Each bay pours until the glass has the amount the recipe asks for. How does the machine know it is there?

## Considered Options

* **Scale weight on the ESP32:** a load cell (HX711) under the glass; the ESP32 stops the motor at the target weight.
* **Motor steps only:** calibrate ml per step for each bay and count steps.
* **Scale on the Pi:** the Pi reads the scale and sends stop commands to the ESP32.

## Decision Outcome

Chosen option: "Scale weight on the ESP32", because it is accurate whatever the bottle level or viscosity, and the stop decision does not have to cross the network.

## Consequences

* Each ingredient has a density (`g_per_ml`) so ml can be turned into grams.
* The ESP32 stops a little early (`INFLIGHT_OFFSET_G`) for the liquid that still falls after the valve closes. This must be calibrated.
* An empty bottle is detected for free: if the weight stops rising, the hub reports `bay_empty`.
* If the glass is lifted off the scale, the hub reports `no_glass`.
