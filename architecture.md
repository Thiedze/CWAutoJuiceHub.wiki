![cwautojuicehub_overview](https://github.com/user-attachments/assets/f2e4a719-2f1c-4934-8aae-5e3484963873)

```mermaid
graph LR;
    A[Raspberry Pi] --> B[esp32];
    B -- commands --> C[Raspberry Pi];
    C -- controlls --> E[Juice Hub];
```
https://github.com/Thiedze/CWAutoJuiceHub/wiki/_new
* [user interface](user-interface)
* [liquid dispenser](liquid-dispenser)
* [backend](backend)
* [protokol](protocol)
* [cocktail database](cocktail-database)

# brainstorm section
* both, esp and raspberry, are connected to a wifi
* they communicate over MQTT
 * the pi is the main broker
* if there is no wifi available, the raspberry pi opens a wifi hotspot and the esp connect to it
* the raspberry pi pulls the current state and informations from the esp
* the raspberry pi sends control commands to the esp
* the esp controls the stepper motors