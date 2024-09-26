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
Will be using the 1/4 Inch NPT 2mm Orifice Nitrous Oxide Solenoid Valve – Continuous Duty – Low Cost, but will not be using it for nitrous oxide release.