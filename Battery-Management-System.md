## Philosopy
One goal of this project is to easily expose battery charging from outside the rocket. To accomplish this goal requires that battery charging be integrated into the avionics system.

Perhaps the most elegant way to accomplish this is to implement USB C charging capabilities. This makes sense, because a USB C port will already be installed on the board for microcontroller programming and data acquisition purposes.

We require that batteries be rechargeable, and to keep recurring costs down, have many charge/discharge cycles. The most prevalent batteries in the rechargeable realm are Lithium-Polymer (Li-Po) and Lithium-Ion (Li-Ion) batteries. Due to safety concerns, the manner in which Li-Po and Li-Ion batteries are used has been limited. Li-Po batteries must be either installed by the manufacturer of the COTS flight computer or recommended and supplied by the manufacturer of the COTS flight computer. Li-Ion batteries, on the other hand, may be used as long as they are packaged in metallic, cylindrical casings.

Therefore, we have opted to use cylindrical-cell Li-Ion batteries. 

Due to their chemistry, however, Li-Ion batteries require a battery management system (BMS). This page discusses, at length, the design of our BMS.

## Hardware Search

### Monday, July 8th, 2024
Upon first glance, the TP4057 (first discovered [here](https://electronics.stackexchange.com/questions/592763/tp4056-lithium-ion-charger-module-with-usb-c-pd)) seems to be a popular solution for lithium-ion battery charging. 

The TP4057 device is widely available and very affordable, and it may be purchased [from DigiKey](https://www.digikey.com/en/products/detail/evvo/TP4057/22482076). Its EDA/CAD models are included in the KiCAD default libraries, so a preliminary design may be created more easily.

