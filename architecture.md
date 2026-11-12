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
    A[RP] -- "USB serial: G, S, Q, V" --> B;
    B[Nano] -- controls --> C((JH));
    B[Nano] -- "OK, ERR, STATE" --> A[RP];
```

* **RP:** [backend](backend) with all machine logic, [cocktail database](cocktail-database), [user interface](user-interface).
* **Nano:** moves the bay motors to the positions the RP asks for, through an SX1509 and DRV8825 drivers. Nothing else ([Nano motor controller](nano-motor-controller)).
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
    RP->>RP: Glass init (later: lift up, tare the scale)
    loop Steps of the recipe
        alt liquid
            RP->>JH: Open bay y
            JH->>RP: Done
            RP->>RP: Wait x ml / flow (later: until the scale has the weight)
            RP->>JH: Close bay y
            JH->>RP: Done
        else solid
            RP-->>Connoisseur: Add ice / fruit / ...
            Connoisseur->>RP: Next
        end
    end
    RP->>RP: Glass release (later: lift down)
    RP-->>Connoisseur: Enjoy, take the glass
    Connoisseur->>RP: Finish
```

Solid ingredients are steps in the recipe in their own place (ice often comes first), not only at the end.

# status

* Done: serial protocol, Nano firmware, backend with a simulated Nano and tests, touch UI.
* Tested on real hardware: one bay (Nano, SX1509, DRV8825) tilts for filling and does a timed pour, abort included. It homes on its microswitch at rest after every connect.
* Open: calibration (steps per degree, pour direction and flow), the other bays and the LEDs, lift and scale.
