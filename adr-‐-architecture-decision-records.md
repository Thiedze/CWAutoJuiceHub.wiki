# architecture decision records

| ADR | Decision |
|---|---|
| [step motor control](step-motor-control) | The step motors are driven by an ESP32, not the Raspberry Pi. |
| [pour stop by weight](pour-stop-by-weight) | A pour stops when the scale reaches the target weight, not after a fixed number of steps. |
| [shared bay step lines](shared-bay-step-lines) | The 12 bay drivers share one STEP and one DIR line and are selected through their ENABLE pins. |

Other decisions, without their own page:

* **Monorepo:** backend, firmware and docs live in one repository.
* **Pi software:** Python with FastAPI and SQLite. The UI is a web page shown in Chromium kiosk mode, so it also works from a phone.
* **ESP32 firmware:** PlatformIO with the Arduino framework (AccelStepper, PubSubClient, ArduinoJson, HX711).
