![cwautojuicehub_overview](https://github.com/user-attachments/assets/c5d16ac5-8cfa-41a1-b5e9-cb10d3d274d2)

# brainstorm section
* both, esp and raspberry, are connected to a wifi
* they communicate over MQTT
 * the pi is the main broker
* if there is no wifi available, the raspberry pi opens a wifi hotspot and the esp connect to it
* the raspberry pi pulls the current state and informations from the esp
* the raspberry pi sends control commands to the esp
* the esp controls the stepper motors