# backend

Runs on the Raspberry Pi. Python, in `backend/` in the repository.

```mermaid
graph LR;
    UI[touch UI<br/>browser] -- REST + WebSocket --> API[FastAPI];
    API --> S[services<br/>bays, cocktail];
    S --> DB[(SQLite)];
    S --> L[HubLink];
    L -- MQTT --> B[Mosquitto];
    B -- MQTT --> E[ESP32];
```

| Part | File | Job |
|---|---|---|
| protocol | `cwjh/protocol.py` | topics and message models, limits (400 ml, 30 degrees) |
| hub link | `cwjh/mqtt_link.py` | send a command, wait for its ack, keep hub state and online flag |
| bays | `cwjh/services/bays.py` | fill, empty, tilt a bay |
| cocktail | `cwjh/services/cocktail.py` | plan a recipe on the bays, run it step by step |
| API | `cwjh/api.py` | REST for the UI, one WebSocket for live updates |
| simulator | `cwjh/sim/hub_sim.py` | a fake ESP32, for tests and for running without hardware |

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
* After each pour, the measured ml are subtracted from the bay, also when a pour failed half way.
* Abort sends `stop` to the hub.

## REST API

| | |
|---|---|
| `GET /api/status` | hub online, hub state, cocktail state |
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
| `WS /api/ws` | events `online`, `state`, `progress`, `cocktail` |

## tests

`cd backend && .venv/bin/pytest`. The tests run the real services against the simulated hub over an in-process broker, including the error cases (empty bottle, no glass, hub offline, timeout, abort).
