## Cyber-Physical System Description
### 1. Sensing
The onboard radio module will constantly receive GPS signals. It will also receive rocket state, pressure, and acceleration from the recovery module. It may receive additional data from the other modules, but this is currently being researched/discussed. 
### 2. Computing
The onboard radio module uses GPS timestamps to calculate GPS coordinates of rocket. It will convert GPS data and state, accelerometer, and pressure data to an APRS packet.
### 3. Actuating
### 4. Communicating
The radio module currently will be using [APRS](https://en.wikipedia.org/wiki/Automatic_Packet_Reporting_System) (Automatic Packet Reporting System) protocol to transmit data from the rocket to ground. Communication using APRS will likely occur on [440 MHz band](https://en.wikipedia.org/wiki/70-centimeter_band), but this is in discussion. APRS requires an [Amateur Radio License](https://www.fcc.gov/wireless/bureau-divisions/mobility-division/amateur-radio-service), but is open-[standard](https://nu.kz.libguides.com/standards_guide) (no paywall). The [TeleMetrum](https://altusmetrum.org/TeleMetrum/), a COTS flight computer (and the team's current planned backup), has an [existing wire diagram](https://altusmetrum.org/TeleMetrum/v4.0/telemetrum-sch.pdf) for using APRS. and An alternative to APRS is [LoRa](https://en.wikipedia.org/wiki/LoRa) (Long Range) protocol which is transmitted in the 800-900 MHz frequencies, and LoRa does not require a license. Disadvantages are being closed-standard (standards behind a paywall) and current lack of wire diagrams for using LoRa.

Currently, the radio module (and subsequently each flight computer module) will be using [UART](https://www.rohde-schwarz.com/us/products/test-and-measurement/essentials-test-equipment/digital-oscilloscopes/understanding-uart_254524.html#:~:text=What%20is%20UART%3F,and%20receive%20in%20both%20directions.) (Universal Asynchronous Receiver Transmitter) to communicate. Use of [CAN](https://kvaser.com/can-protocol-tutorial/) (Controller Area Network) was originally considered, but UART was selected due to CAN's more complicated programming to avoid bus collisions. UART devices are directly wired to every other device, resulting in many wires, so the team is currently planning on having only two devices communicating with one another to avoid relatively complex wiring.


## Hardware Overview

### 1. Microcontroller
Part Number: STM32H503RBT6<br />
Planned Vendor: STMicroelectronics<br />
Manufacturer: STMicroelectronics<br />

### 2. Radio Transceiver
Part Number: CC1200<br />
Planned Vendor: DigiKey<br />
Manufacturer: Texas Instruments<br />

### 3. GPS Antenna
Part Number: APAE 1590R2540AKDB1-T<br />
Planned Vendor: DigiKey<br />
Manufacturer: Abracon LLC<br />

### 4. Front End Saw Filter
Part Number: B39162B8813P810<br />
Planned Vendor: DigiKey<br />
Manufacturer: Qualcomm<br />

### 5. GPS Transceiver
Part Number: MAX-8C-UBLOX<br />
Planned Vendor: DigiKey<br />
Manufacturer: U Blox<br />

### 6. Flash Memory
Flash 128 MBIT<br />
Part Number: W25Q128JVS<br />
Planned Vendor: DigiKey<br />
Manufacturer: Winbond Electronics<br />

### 7. USB-C/Power
Part Number: USB4105-GF-A<br />
Planned Vendor:<br />
Manufacturer: <br />

### 8. PCB
Purchasing from JLCPCB


