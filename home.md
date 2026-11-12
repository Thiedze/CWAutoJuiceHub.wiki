# CWAutoJuiceHub

An automatic cocktail and juice machine. A Raspberry Pi runs the touch UI, the cocktail
database and all the logic. An Arduino Nano, plugged into the Pi over USB, moves the
stepper motors of the liquid dispensers when the Pi tells it to.

* [getting started](getting-started): run it, with or without hardware
* [architecture](architecture)
  * [user interface](user-interface)
  * [backend](backend)
  * [liquid dispenser](liquid-dispenser)
  * [protocol](protocol)
  * [cocktail database](cocktail-database)
* [adr](adr-‐-architecture-decision-records)

The detailed specs live in the repository, next to the code, so they stay in sync with it:

* [docs/protocol.md](https://github.com/Thiedze/CWAutoJuiceHub/blob/main/docs/protocol.md): the serial protocol between the Pi and the Nano
* [docs/hardware.md](https://github.com/Thiedze/CWAutoJuiceHub/blob/main/docs/hardware.md): wiring, firmware, calibration
