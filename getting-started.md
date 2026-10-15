# getting started

## without hardware

The backend can run with a simulated hub inside the same process. No MQTT broker and no ESP32 are needed.

```sh
cd backend
python3 -m venv .venv
.venv/bin/pip install -e '.[dev]'
CWJH_MQTT_HOST=sim .venv/bin/uvicorn cwjh.main:app --port 8000
```

Open http://localhost:8000. Tap the gear, fill a few bays (for example Orange Juice and Grenadine), go home, pick "without alcohol", and make a Virgin Sunrise.

## tests

```sh
cd backend && .venv/bin/pytest        # backend, end to end against the simulator
cd firmware && pio test -e native     # firmware parsing and pour logic, on your computer
```

## with a real broker, still without the ESP32

```sh
mosquitto &
cd backend
.venv/bin/python -m cwjh.sim.hub_sim --host localhost &
.venv/bin/uvicorn cwjh.main:app --port 8000
```

## on the machine

On the Pi:

```sh
sudo apt install mosquitto
cd backend && .venv/bin/uvicorn cwjh.main:app --host 0.0.0.0 --port 8000
chromium-browser --kiosk http://localhost:8000
```

ESP32: copy `firmware/src/secrets.example.h` to `secrets.h`, fill in Wi-Fi and the Pi's address, then `cd firmware && pio run -t upload`.

Before the first real drink, calibrate the scale and the pour offset: [docs/hardware.md](https://github.com/Thiedze/CWAutoJuiceHub/blob/main/docs/hardware.md#calibration).

No Wi-Fi? Let the Pi open a hotspot: `sudo nmcli device wifi hotspot ifname wlan0 ssid CWAutoJuiceHub password <password>`. The Pi is then `10.42.0.1`.
