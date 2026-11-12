## brainstorm

one liquid dispenser has:
* one stepper motor
* one led

a quarter of the juicer hub has: 
* three liquid dispenser
* an input and output connection

## as built

* 12 dispensers (bays), numbered 1 to 12.
* The motor tilts the bay up to 30 degrees to insert a bottle, and turns the other way to open the dispenser for pouring.
* The LED is on while the bay is pouring or tilted.
* All 12 bay drivers share one STEP and one DIR line; see [shared bay step lines](shared-bay-step-lines). So only one bay moves at a time.
* The glass will stand on a scale on a lift (the 13th motor). Until the scale exists, pours are timed; see [Nano motor controller](nano-motor-controller).

Pins and calibration: [docs/hardware.md](https://github.com/Thiedze/CWAutoJuiceHub/blob/main/docs/hardware.md).

## open questions

* Real dispenser mechanics: how many steps open the valve (`POUR_OPEN_STEPS`)?
* Wiring of the 74HC595 chain still has to be confirmed.
