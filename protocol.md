# protocol

The Pi and the ESP32 talk MQTT. The broker (Mosquitto) runs on the Pi. All topics start
with `cwjh/`, all payloads are JSON. The full contract, with every field, error code and
rule, is [docs/protocol.md](https://github.com/Thiedze/CWAutoJuiceHub/blob/main/docs/protocol.md)
in the repository.

# events

Every command carries an `id`. The hub answers on `cwjh/hub/ack` with the same `id`:
first `accepted`, then `done` or `error` with a code.

## default behavior
### glass initialized (glass added)
`cwjh/cmd/glass/init`: raise the lift, tare the scale, check that a glass is there.

### pour x ml from bay y
`cwjh/cmd/pour {bay, ml, g_per_ml}`: pour until the scale gained `ml * g_per_ml` grams.
While pouring the hub sends `cwjh/hub/progress` about 5 times a second.

Limit 400ml in total per glass. A pour that would go over is rejected with `limit`.

### glass released
`cwjh/cmd/glass/release`: lower the lift so the glass can be taken.

## initialize bays
### move x degrees
`cwjh/cmd/move {bay, degrees}`

Limit at 30 degrees.
Everything over 30 degrees -> cut (not rejected).

### bottle initialized (bottle added)
Not a hub event: the user confirms in the UI, and the Pi moves the bay back to 0 and
remembers what is in it.

## always
### state
`cwjh/hub/state` (retained): busy, scale weight, glass, lift, poured ml, bay angles.
The Pi can ask for it with `cwjh/cmd/state`.

### online
`cwjh/hub/online` (retained): `1` when the hub is connected, `0` (MQTT last will) when it drops.

### stop
`cwjh/cmd/stop`: emergency stop, all motors off at once.

## errors

| Code | Meaning |
|---|---|
| `invalid` | bad payload |
| `busy` | another command is running |
| `no_glass` | no glass on the scale, or it was removed while pouring |
| `bay_empty` | the scale stopped rising while pouring |
| `limit` | over 400 ml |
| `timeout` | took too long |
| `stopped` | cancelled by `stop` |
