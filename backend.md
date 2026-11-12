# backend

Runs on the Raspberry Pi. Python, in `backend/` in the repository.

```mermaid
graph LR;
    UI[touch UI<br/>browser] -- REST + WebSocket --> API[FastAPI];
    API --> S[services<br/>bays, cocktail];
    S --> DB[(SQLite)];
    S --> H[Hub];
    H --> L[NanoLink];
    L -- USB serial --> N[Nano];
```

| Part | File | Job |
|---|---|---|
| protocol | `cwjh/protocol.py` | commands and state models, limits (400 ml, 30 degrees) |
| hub | `cwjh/hub.py` | the machine logic: degrees to steps, timed pour, stop, timeouts, hub state |
| Nano link | `cwjh/nano_link.py` | serial line protocol: numbered requests, replies, pings, reconnect |
| serial log | `cwjh/serial_log.py` | every line to and from the Nano, for the UI (`?serial`) |
| bays | `cwjh/services/bays.py` | fill, empty, tilt a bay |
| cocktail | `cwjh/services/cocktail.py` | plan a recipe on the bays, run it step by step |
| API | `cwjh/api.py` | REST for the UI, one WebSocket for live updates |
| simulator | `cwjh/sim/nano_sim.py` | a fake Nano, for tests and for running without hardware |

## making a cocktail

The cocktail service is a state machine:

```mermaid
stateDiagram-v2
    [*] --> await_glass: start
    await_glass --> init_glass: next
    init_glass --> pouring: liquid step
    init_glass --> await_manual: solid step
    pouring --> pouring: next liquid
    pouring --> await_manual: next solid
    await_manual --> pouring: next
    await_manual --> await_manual: next
    pouring --> releasing: last step
    await_manual --> releasing: next on last step
    releasing --> done
    done --> [*]: next
    init_glass --> error
    pouring --> error
    releasing --> error
    error --> [*]: next
```

* Before starting, each liquid is matched to a bay with enough left. Otherwise the recipe is not available.
* After each pour, the poured ml are subtracted from the bay, also when a pour failed half way.
* Abort stops the motors and closes the open dispenser.

## REST API

| | |
|---|---|
| `GET /api/status` | hub online, hub state, cocktail state |
| `GET /api/serial` | the last lines between the Pi and the Nano |
| `GET /api/ingredients` | |
| `GET /api/recipes?alcoholic=true` | with `available` and what is `missing` |
| `GET /api/recipes/{id}/plan?strength=1.2` | the steps, bays and ml it would use |
| `GET /api/bays` | |
| `POST /api/bays/{id}/fill/start` | tilt to 30 degrees |
| `POST /api/bays/{id}/fill/confirm` | `{ingredient_id, volume_ml}`, tilt back |
| `POST /api/bays/{id}/fill/cancel` | tilt back |
| `POST /api/bays/{id}/empty` | |
| `POST /api/cocktail/start` | `{recipe_id, strength}` |
| `POST /api/cocktail/next` | glass placed, manual step done, drink taken |
| `POST /api/cocktail/abort` | |
| `WS /api/ws` | events `online`, `state`, `cocktail`, `serial` |

## tests

`cd backend && .venv/bin/pytest`. The tests run the real services, hub and serial link against the simulated Nano, including the error cases (bay without motor, Nano busy, unplugged and silent Nano, timeout, abort).
