# CWAutoJuiceHub

An automatic cocktail and juice machine. A Raspberry Pi runs the touch UI, the cocktail
database and the logic. An ESP32 drives 12 liquid dispensers and a glass lift, and stops
each pour by weight using a scale. Both talk MQTT.

* [getting started](getting-started): run it, with or without hardware
* [architecture](architecture)
  * [user interface](user-interface)
  * [backend](backend)
  * [liquid dispenser](liquid-dispenser)
  * [protocol](protocol)
  * [cocktail database](cocktail-database)
* [adr](adr-‐-architecture-decision-records)

The detailed specs live in the repository, next to the code, so they stay in sync with it:

* [docs/protocol.md](https://github.com/Thiedze/CWAutoJuiceHub/blob/main/docs/protocol.md): the MQTT contract
* [docs/hardware.md](https://github.com/Thiedze/CWAutoJuiceHub/blob/main/docs/hardware.md): pins, wiring, calibration, network
