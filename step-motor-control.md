# How we control our step motors

## Context and Problem Statement

We have to control 13 step motors. 12 for each liquid dispenser unit and one for the scale lift. The problem is that we have to deal with 2 pins for each step motor (In total 26).

## Decision Outcome

* Controling the step motors over a raspberry pi (zero)
* Contolling the step motors over an esp32

## Decision Outcome

Chosen option: "Contolling the step motors over an esp32", because it is easyer to control 26 pins.