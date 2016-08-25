device | pin | type | Enable
--- | --- | --- | ---
up_pin| P9_23  | Curtain | ✔ 
dn_pin | P9_25 | Curtain | ✔
airCond | P8_7 | HVAC | ✔
Heater | P8_9 | HVAC | ✔
fan | P8_8 | HVAC | ✔
dimmer | P9_14 | Lighting | ✔
doghouse | P9_12 | Lighting | ✔
temperature sensor | P8_11 | Sensor |
motion | P8_28 | Sensor | ✔
WakeUpPin | P9_28 | Bluetooth Beacon | ✔
alarmPin | P8_13 | Bluetooth Beacon | ✔
 LG | P8_19 | TV IR | 
 Samsung | P8_19 | TV IR | 

device | type | subnetID | deviceID | channelNo | enable
--- | --- | --- | --- | --- | --- 
curtainCtrl | CurtainSwitchControl | 01 | 01 | 01 | ✔
dndCtrl | UVSwitchControl | 01 | 65 | 01 | ✔
murCtrl | UVSwitchCodimmerntrol | 01 | 65 | 02 | ✔
laundryCtrl | UVSwitchControl | 01 | 65 | 03 | ✔
dimmerCtrl | SingleSwitchControl | 01 | 01 | 15 | ✔
light1Ctrl | SingleSwitchControl | 01 | 01 | 0E | ✔
light2Ctrl | SingleSwitchControl | 01 | 01 | 0F | ✔
light3Ctrl | SingleSwitchControl | 01 | 01 | 10 | ✔
light4Ctrl | SingleSwitchControl | 01 | 01 | 11 | ✔
hvacCtrl | HVAC | 01 | 66 |   | ✔


device | tty | UART | enable
--- | --- | --- | ---
LG TV | /dev/ttyO1 | UART1 | 
SamSung TV | /dev/ttyO2 | UART2 | 
STB | /dev/ttyO2 | UART2 | ✔
RCU | /dev/ttyO4 | UART4 | ✔

