# getting started

## without hardware

The backend can run with a simulated Nano inside the same process.

```sh
cd backend
python3 -m venv .venv
.venv/bin/pip install -e '.[dev]'
CWJH_SERIAL_PORT=sim .venv/bin/uvicorn cwjh.main:app --port 8000
```

Open http://localhost:8000. Tap the gear, fill a few bays (for example Orange Juice and Grenadine), go home, pick "without alcohol", and make a Virgin Sunrise. Open http://localhost:8000/?serial to see every line between the Pi and the Nano.

## tests

```sh
cd backend && .venv/bin/pytest        # backend, end to end against the simulated Nano
cd firmware && pio test -e native     # firmware line parser, on your computer
```

## with the Nano

Wire it as in [docs/hardware.md](https://github.com/Thiedze/CWAutoJuiceHub/blob/main/docs/hardware.md), then flash it once:

```sh
cd firmware && pio run -t upload
```

Plug the Nano into the Pi, or for testing into your computer, and start the backend. It finds the Nano on the first USB serial port:

```sh
cd backend && .venv/bin/uvicorn cwjh.main:app --host 0.0.0.0 --port 8000
chromium-browser --kiosk http://localhost:8000
```

Before the first real drink, calibrate the tilt angle, the pour direction and the pour flow: [docs/hardware.md](https://github.com/Thiedze/CWAutoJuiceHub/blob/main/docs/hardware.md#calibration).
