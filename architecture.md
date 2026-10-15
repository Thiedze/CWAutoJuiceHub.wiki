* [user interface](user-interface)
* [liquid dispenser](liquid-dispenser)
* [backend](backend)
* [protocol](protocol)
* [cocktail database](cocktail-database)

# general architecture

Raspberry Pi -> RP

Juice Hub -> JH

```mermaid
graph LR;
    A[RP] -- commands --> B;
    B[esp32] -- controls --> C((JH));

    B[esp32] -- ack, progress, state --> A[RP];
```

* **RP:** MQTT broker, [backend](backend), [cocktail database](cocktail-database), [user interface](user-interface).
* **esp32:** 12 bay motors, the lift motor, the scale. It decides when a pour is done ([pour stop by weight](pour-stop-by-weight)).
* Messages: [protocol](protocol).

## Initialising a bay
```mermaid
sequenceDiagram
    actor Connoisseur
    Connoisseur->>RP: Choose a bay and a liquid
    RP->>JH: Move bay x to 30 degrees
    activate RP
    JH--)RP: Done
    deactivate RP

    Connoisseur-->>JH: Insert bottle to bay x
    Connoisseur->>RP: Confirm insertion, enter approx volume

    RP->>JH: Move bay x to 0 degrees
    activate RP
    JH--)RP: Done
    deactivate RP
    RP->>RP: Remember liquid and volume of bay x
```

## Default behavior
```mermaid
sequenceDiagram
    actor Connoisseur
    Connoisseur->>RP: Choose a cocktail (and strength)
    RP-->>Connoisseur: Request to add glass to juice hub
    Connoisseur-->>JH: Add glass
    Connoisseur->>RP: Click next step
    RP->>JH: Glass init
    JH->>RP: Done (glass on the scale, scale tared)
    loop Steps of the recipe
        alt liquid
            RP->>JH: Pour x ml from bay y
            JH--)RP: Progress (grams)
            JH->>RP: Done, poured ml
        else solid
            RP-->>Connoisseur: Add ice / fruit / ...
            Connoisseur->>RP: Next
        end
    end
    RP->>JH: Glass release
    JH->>RP: Done
    RP-->>Connoisseur: Enjoy, take the glass
    Connoisseur->>RP: Finish
```

Solid ingredients are steps in the recipe in their own place (ice often comes first), not only at the end.

# brainstorm section
* both, esp and raspberry, are connected to a wifi
* they communicate over MQTT
 * the pi is the main broker
* if there is no wifi available, the raspberry pi opens a wifi hotspot and the esp connect to it
* the raspberry pi pulls the current state and informations from the esp
* the raspberry pi sends control commands to the esp
* the esp controls the stepper motors

# status

* Done: protocol, backend with simulator and tests, touch UI, ESP32 firmware.
* Not tested on real hardware yet. Open: wiring of the shift registers, dispenser mechanics, calibration.
