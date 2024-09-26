## Cyber-Physical System Description 
### 1. Sensing 
The valve module uses a pressure sensor to determine altitude and an accelerometer to determine acceleration.
### 2. Computing 
Using the data obtained by the sensors on the valve module board, values of apogee and altitude are computed. Once data is communicated back from the radio module, the data can be processed post-flight analysis and recovery. 
### 3. Actuating
Based on the location of the rocket during its flight, the module triggers compressed air canisters to separate the nose cone from the main frame. 
### 4. Communicating 
The valve module uses UART communication to send data to the radio module and vice-versa for computing. 
### 5. Circuit Description
Will be using the 1/4 Inch NPT 2mm Orifice Nitrous Oxide Solenoid Valve – Continuous Duty – Low Cost, but will not be using it for nitrous oxide release. It is important to note that the valve will be used for compressed air separation and operated on a different voltage level than the rest of the modules. Most of the other modules utilize a 3.3V or 3.7V power source, however, the chosen valve operated on a 20W/12V power level. To supply the necessary voltage to the valve, an additional 12V lithium-ion battery is on the valve board. The additional battery was decided to be used over a buck-boost converter, which would step up the general power (3.3V) to 12V. This was decided because of the high thermal temperatures inside of the rocket in flight. The high temperatures create a ripple voltage effect that causes the system to power cycle.