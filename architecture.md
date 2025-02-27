* [user interface](user-interface)
* [liquid dispenser](liquid-dispenser)
* [backend](backend)
* [protokol](protocol)
* [cocktail database](cocktail-database)

# general architecture

Raspberry Pi -> RP

esp32 -> ESP32

Juice Hub -> JH

```mermaid
graph LR;
    A[RP] -- commands --> B;
    B[esp32] -- controlls --> C((JH));

    B[esp32] -- ack--> A[RP];
```

## Initialising a bay
```mermaid
sequenceDiagram
    actor Connoisseur
    RP->>ESP32: Move bay x to 30 degress
    activate RP
    ESP32->>JH: Move bay x to 30 degress
    ESP32--)RP: Done
    deactivate RP

    Connoisseur-->>JH: Insert bottle to bay x
    Connoisseur->>RP: Confirm insertion

    RP->>ESP32: Move bay x to 0 degress
    activate RP
    ESP32->>JH: Move bay x to 0 degress
    ESP32--)RP: Done
    deactivate RP
```

## Pour out from bay
```mermaid
sequenceDiagram
    RP->>ESP32: Pour out 100ml from bay X
    ESP32->>JH: Pour out 100ml from bay X
    ESP32--)RP: Done
```

## Default behavior
```mermaid
sequenceDiagram
    actor Connoisseur
    Connoisseur->>RP: Choose a cocktail
    RP-->>Connoisseur: Request to add glass to juice hub
    Connoisseur-->>JH: Add glass
    JH->>RP: Glass initiaize
    RP-->>Connoisseur: Shows picture that glass is added to the juice hub
    Connoisseur->>RP: Click next step
    loop From bays
        RP-->JH: Pour liquids to glass
    end
    JH->>RP: Finished
    RP-->>Connoisseur: Add optional solid ingrediens
    Connoisseur->>RP: Finish 
```



# brainstorm section
* both, esp and raspberry, are connected to a wifi
* they communicate over MQTT
 * the pi is the main broker
* if there is no wifi available, the raspberry pi opens a wifi hotspot and the esp connect to it
* the raspberry pi pulls the current state and informations from the esp
* the raspberry pi sends control commands to the esp
* the esp controls the stepper motors