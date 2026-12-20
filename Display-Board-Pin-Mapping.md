# Display Board (VG34 and VG35) Pin Mapping

## Both versions of the Display Board (VG34 and VG35),  have the same pin mapping.

### Expansion Port - JST 12 Way 1mm SH

* 1 Ground
* 2 3V3
* 3 5V
* 4 GPIO
* 5 SCL
* 6 SDA
* 7 /PGM
* 8 /RST
* 9 LED 
* 10 USB D-
* 11 USB D+
* 12 Ground

### SPI Expansion Port - JST 6Way 1mm SH

* 1 Ground
* 2 CS_EXT 
* 3 SCLK
* 4 MISO
* 5 MOSI
* 6 3V3

## Mapping examples on other DitroniX Boards

### [ESPKite](https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay) ESP32-C6

* 5V  Taken from USB VBUS as no 5V is used on the board.
* LED (Green) GP8
* GPIO GP2
* CS_EXT GP13

### [ESPKnack](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN) ESP32-C6

* 5V  Taken from 5V SMPS
* LED RGB GP8
* GPIO GP2
* CS_EXT GP13

### [IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor) ESP32-C5

* 5V  Generated from the DC Buck from 3V3
* LED RGB GP27
* GPIO GP14
* CS_EXT GP24



Also see [Discussions](https://github.com/DitroniX/DitroniX/discussions/9)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
