## Cyber-Physical System Description
### 1. Sensing
The onboard radio module receives GPS signals. It may also receive rocket state data from other flight computer modules, such as altitude from the pyro/valve module, but this is currently being researched/discussed.
### 2. Computing
The onboard radio module uses GPS timestamps to calculate location of rocket. It may also perform calculations using data received from other flight computer modules, but this is currently being researched/discussed. 
### 3. Actuating
### 4. Communicating
The radio module will currently be using [APRS (Automatic Packet Reporting System)](https://en.wikipedia.org/wiki/Automatic_Packet_Reporting_System) protocol to communicate between rocket and ground. Communication using APRS will likely occur on [440 MHz band](https://en.wikipedia.org/wiki/70-centimeter_band), but this is in discussion. APRS requires an [Amateur Radio License](https://www.fcc.gov/wireless/bureau-divisions/mobility-division/amateur-radio-service), but is open-[standard](https://nu.kz.libguides.com/standards_guide) (no paywall). The [TeleMetrum](https://altusmetrum.org/TeleMetrum/) has an [existing wire diagram](https://altusmetrum.org/TeleMetrum/v4.0/telemetrum-sch.pdf) for using APRS. and An alternative to APRS is [LoRa](https://en.wikipedia.org/wiki/LoRa) (Long Range) protocol which is transmitted in the 800-900 MHz frequencies, and LoRa does not require a license. Disadvantages are being closed-standard (standards behind a paywall) and current lack of wire diagrams for using LoRa.

## Hardware Overview

