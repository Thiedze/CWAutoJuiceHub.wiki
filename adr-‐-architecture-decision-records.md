# architecture decision records

| ADR | Decision |
|---|---|
| [Nano motor controller](nano-motor-controller) | An Arduino Nano on USB serial only moves the motors; all logic runs on the Pi. |
| [shared bay step lines](shared-bay-step-lines) | The bay drivers share one STEP and one DIR line and are selected through their ENABLE pins. |
| [step motor control](step-motor-control) | Superseded by [Nano motor controller](nano-motor-controller). The step motors were to be driven by an ESP32. |
| [pour stop by weight](pour-stop-by-weight) | Superseded: until there is a scale a pour is timed; with the scale the Pi will stop it by weight. |

Other decisions, without their own page:

* **Monorepo:** backend, firmware and docs live in one repository.
* **Pi software:** Python with FastAPI and SQLite. The UI is a web page shown in Chromium kiosk mode, so it also works from a phone.
* **Nano firmware:** PlatformIO with the Arduino framework and the SparkFun SX1509 library.
