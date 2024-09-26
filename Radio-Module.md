## Cyber-Physical System Description
### 1. Sensing
The onboard radio module receives GPS signals. It may also receive rocket state data from other flight computer modules, such as altitude from the pyro/valve module, but this is currently being researched/discussed.
### 2. Computing
The onboard radio module uses GPS timestamps to calculate location of rocket. It may also perform calculations using data received from other flight computer modules, but this is currently being researched/discussed. 
### 3. Actuating
### 4. Communicating
The radio module will be using [APRS (Automatic Packet Reporting System)](https://en.wikipedia.org/wiki/Automatic_Packet_Reporting_System) protocol to communicate between rocket and ground.

## Hardware Overview