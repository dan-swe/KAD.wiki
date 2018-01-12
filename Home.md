# KAD EDC-I interface reader wiki!
This wiki started jan 2018, but the first arduino shields acquired in early 2016 for this purpose.
## Hardware:
* Arduino board, UNO & MEGA, not decided which yet.
* J1708 via MAX485 RS485 transceiver (5V).
* NMEA2k via Seeedstudio CAN-BUS SHIELD v2.0.

## The ICD: Interface Control Document
The Volvo Penta EDC-I has a 2 pin diagnostic port on the KAD 44/300 engines. A proprietary type of SAE J1708, not the common J1587 application layer. Hopefully RPM, fuel flow, boost pressure, temperature and oil pressure will be available for a listener. Engine hours and Fault codes probably by response (send and receive). 

### Input J1708/EDC-I
The goal is to interface both port and starboard engine via diagnostic port on engine.
1. 12 Volt interface (probably)
2. 2 pin connector, typ ???
3. Twisted cable

### Output CAN/NMEA2000
Communication output as N2k to Simrad/Lowrance plotters (any N2k compliant one should work).
1. N2k engine protocol
2. 12 Volt 
3. CAN/NMEA2000 drop cable with connector to be connected via T to bus

## Arduino library's
Need different library's...
### RS485
...
### J1708
...
### EDC-I/J1587
...
### CAN
...
### NMEA 2k
...


