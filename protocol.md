# protocol

The Pi and the Nano talk over USB serial (115200 baud) in short text lines. The Nano only
moves motors; the Pi decides everything. The full contract is
[docs/protocol.md](https://github.com/Thiedze/CWAutoJuiceHub/blob/main/docs/protocol.md)
in the repository.

# requests

Every request starts with a number chosen by the Pi; the reply carries the same number.

| Pi sends | Nano answers | |
|---|---|---|
| `7 G 1 267` | `7 OK 267` | move bay 1 to step 267, answered when it is there |
| `8 S` | `8 OK` | stop: every driver off at once |
| `9 Q` | `9 STATE 0 267` | busy flag and the position of each bay |
| `10 V 300` | `10 OK` | step rate |
| `11 H 1 1` | `11 OK` | keep bay 1's torque on at rest |
| `12 F 1 200 1` | `12 OK 172 1` | find: move toward step 200, stop where the home switch is pressed (1) or released (0) |
| `13 Z 1` | `13 OK` | the current position of bay 1 becomes 0 |
| `14 W` | `14 SW 1` | home switch of each bay: 1 pressed, 0 released, - none |

After a reset the Nano says `READY <firmware> <bays>`.

## errors

| Code | Meaning |
|---|---|
| `invalid` | unknown request or value out of range |
| `busy` | a move is running |
| `no_motor` | no motor wired for that bay |
| `no_switch` | find on a bay without a home switch |
| `stopped` | the move was cancelled by `S` |

## what the Pi does with it

* **Initialize a bay:** tilt to 30 degrees (`G`), the user inserts the bottle, tilt back to 0. Angles above 30 degrees are cut, not rejected.
* **Pour x ml from bay y:** open (`G` to the pour position), wait x ml / flow, close (`G` to 0). Limit 400 ml per glass; a pour that would go over is rejected with `limit` before anything moves.
* **Abort:** `S`, then the pour closes its dispenser.
* **Homing:** after every connect, each bay with a home switch is searched slowly in growing steps to both sides, moved off the switch toward the tilt side and back onto it; that edge becomes position 0 (`Z`).
* **Online:** the Pi pings with `Q` every 5 s. No answer or no USB port means the hub is offline; the Pi reconnects on its own.
