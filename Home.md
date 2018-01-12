# KAD EDC-I interface reader wiki!
This wiki started jan 2018, but the first arduino shield acquired in  
## Hardware:
* Arduino board, UNO & MEGA, not decided which yet.
* J1708 via MAX485 RS485 transceiver (5V).
* NMEA2k via Seeedstudio CAN-BUS SHIELD v2.0.

## The ICD: Interface Control Document
The Volvo Penta EDC-I has a 2 pin diagnostic port on the KAD 44/300 engines. A proprietary type of SAE J1708, not the common J1587 application layer. Hopefully RPM, fuel flow, boost pressure, temperature and oil pressure will be available for a listener. Engine hours and Fault codes probably by response (send and receive). 
Communication output as N2k.

## Arduino library's
