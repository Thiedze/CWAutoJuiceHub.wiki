# Nano over USB serial, all logic on the Pi

## Context and Problem Statement

The first design had an ESP32 with its own machine logic (pour stop by weight, lift, busy rules) talking MQTT over Wi-Fi to the Pi. The hardware that is now on the bench is an Arduino Nano with an SX1509 I/O expander and DRV8825 drivers. The Nano has no network and only 2 KB of RAM.

## Considered Options

* **Nano over USB serial, logic on the Pi:** the Nano only moves motors on request; the Pi decides everything.
* **Nano plus a Wi-Fi bridge** (ESP32 or ESP-01) to keep MQTT.
* **Nano with an Ethernet shield** and an MQTT client.

## Decision Outcome

Chosen option: "Nano over USB serial, logic on the Pi". The Nano sits next to the Pi anyway, USB gives it power and a reliable link, and keeping the logic in Python makes it easy to change and to test with a simulated Nano.

## Consequences

* No MQTT, no broker, no Wi-Fi setup. The protocol is a small line protocol: [docs/protocol.md](https://github.com/Thiedze/CWAutoJuiceHub/blob/main/docs/protocol.md).
* The Nano firmware is small and generic: move bay x to position y, stop, report positions.
* Angles, pour times, limits and error handling live in the backend (`cwjh/hub.py`).
* Opening the serial port resets the Nano, and positions start at 0 after every reset. Each bay therefore gets a home switch that is pressed at rest; the backend homes the bays on every connect, using the Nano's find (`F`) and zero (`Z`) requests. The search strategy lives on the Pi, the stop at the switch on the Nano (checked before every step).
* STEP and DIR go through the SX1509, which limits the step rate to about 320 steps per second.
* Until there is a scale, a pour is timed with a calibrated flow. When the scale comes, the pour stop by weight runs on the Pi (supersedes [pour stop by weight](pour-stop-by-weight)).
* Supersedes [step motor control](step-motor-control).
