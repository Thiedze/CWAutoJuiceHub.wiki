* [user interface](user-interface)
* [liquid dispenser](liquid-dispenser)
* [backend](backend)
* [protokol](protocol)
* [cocktail database](cocktail-database)

# general architecture

```mermaid
graph LR;
    A[Raspberry Pi] -- commands --> B;
    B[esp32] -- controlls --> C((Juice Hub));
```

```mermaid
sequenceDiagram
    Alice->>John: Hello John, how are you?
    John-->>Alice: Great!
    Alice-)John: See you later!
```

# brainstorm section
* both, esp and raspberry, are connected to a wifi
* they communicate over MQTT
 * the pi is the main broker
* if there is no wifi available, the raspberry pi opens a wifi hotspot and the esp connect to it
* the raspberry pi pulls the current state and informations from the esp
* the raspberry pi sends control commands to the esp
* the esp controls the stepper motors