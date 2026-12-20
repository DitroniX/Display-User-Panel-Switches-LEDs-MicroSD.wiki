# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/wiki/Display-VG34-Schematic) provide the component-level wiring.

## GR34 user panel — 1.2604.101

<a href="https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/blob/main/Datasheets%20and%20Information/Diagrams/gr34-Board-Devices-and-Interfaces-1.2604.101-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — GR34 user panel — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/main/Datasheets%20and%20Information/Diagrams/gr34-Board-Devices-and-Interfaces-1.2604.101-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/main/Datasheets%20and%20Information/Diagrams/gr34-Board-Devices-and-Interfaces-1.2604.101-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/main/Datasheets%20and%20Information/Diagrams/gr34-Board-Devices-and-Interfaces-1.2604.101-r2.png" alt="GR34 user panel board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- External host; no fitted MCU on the panel.
- WS2811F drives discrete RGB; microSD uses SPI.
- Host-supplied 3.3 V / 5 V; USB pass-through.

Schematic source: **Display User Panel VG-GR34 1.2604.101.sch**, 1 sheet. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 36 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/main/Datasheets%20and%20Information/Diagrams/gr34-Board-Devices-and-Interfaces-1.2604.101-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/main/Datasheets%20and%20Information/Diagrams/gr34-Board-Devices-and-Interfaces-1.2604.101-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| JP1 | PINHD-1X4 | 1 | Supporting circuitry and interconnect |
| JP2 | PINHD-1X4 | 1 | Supporting circuitry and interconnect |
| S1 | TS-1095E | 1 | Supporting circuitry and interconnect |
| C4 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D4 | LED-Red | 1 | Supporting circuitry and interconnect |
| S2 | TS-1095E | 1 | Supporting circuitry and interconnect |
| C5 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D2 | LED-RGB | 1 | Supporting circuitry and interconnect |
| R9 | 5K1 | 1 | Supporting circuitry and interconnect |
| J2 | JST12P | 1 | Serial interfaces and programming |
| D1 | B5819W | 1 | Supporting circuitry and interconnect |
| J1 | TYPE C | 1 | Serial interfaces and programming |
| R1 | 5K1 | 1 | Supporting circuitry and interconnect |
| R2 | 5K1 | 1 | Supporting circuitry and interconnect |
| U1 | TPD4E1U06DCKR | 1 | Serial interfaces and programming |
| C3 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C1 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C2 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C9 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C10 | 100n 10V | 1 | Supporting circuitry and interconnect |
| S3 | TS-1095E | 1 | Supporting circuitry and interconnect |
| C6 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R6 | 5K1 | 1 | Supporting circuitry and interconnect |
| D3 | LED-Red | 1 | Supporting circuitry and interconnect |
| R8 | 5K1 | 1 | Supporting circuitry and interconnect |
| U2 | WS2811F | 1 | GPIO, analogue, and local control |
| R4 | 5K1 | 1 | GPIO, analogue, and local control |
| R7 | 5K1 | 1 | GPIO, analogue, and local control |
| R10 | 5K1 | 1 | GPIO, analogue, and local control |
| SD1 | MicroSD | 1 | SPI, radio, and storage |
| J3 | JST6P | 1 | SPI, radio, and storage |
| R5 | 5K1 | 1 | Supporting circuitry and interconnect |
| R3 | 5K1 | 1 | Supporting circuitry and interconnect |
| C7 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C8 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C11 | 22u 10V | 1 | Supporting circuitry and interconnect |

</details>

## GR35 user panel — 1.2604.103

<a href="https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/blob/main/Datasheets%20and%20Information/Diagrams/gr35-Board-Devices-and-Interfaces-1.2604.103-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — GR35 user panel — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/main/Datasheets%20and%20Information/Diagrams/gr35-Board-Devices-and-Interfaces-1.2604.103-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/main/Datasheets%20and%20Information/Diagrams/gr35-Board-Devices-and-Interfaces-1.2604.103-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/main/Datasheets%20and%20Information/Diagrams/gr35-Board-Devices-and-Interfaces-1.2604.103-r2.png" alt="GR35 user panel board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- External host; no fitted MCU on the panel.
- WS2811F drives discrete RGB; microSD uses SPI.
- Host-supplied 3.3 V / 5 V; USB pass-through.

Schematic source: **Display User Panel VG-GR35 1.2604.103.sch**, 1 sheet. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 36 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/main/Datasheets%20and%20Information/Diagrams/gr35-Board-Devices-and-Interfaces-1.2604.103-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/main/Datasheets%20and%20Information/Diagrams/gr35-Board-Devices-and-Interfaces-1.2604.103-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| JP1 | PINHD-1X4 | 1 | Supporting circuitry and interconnect |
| JP2 | PINHD-1X4 | 1 | Supporting circuitry and interconnect |
| S1 | TS-1095E | 1 | Supporting circuitry and interconnect |
| C4 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D4 | LED-Red | 1 | Supporting circuitry and interconnect |
| S2 | TS-1095E | 1 | Supporting circuitry and interconnect |
| C5 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D2 | LED-RGB | 1 | Supporting circuitry and interconnect |
| R9 | 5K1 | 1 | Supporting circuitry and interconnect |
| J1 | JST12P | 1 | Serial interfaces and programming |
| D1 | B5819W | 1 | Supporting circuitry and interconnect |
| J2 | TYPE C | 1 | Serial interfaces and programming |
| R1 | 5K1 | 1 | Supporting circuitry and interconnect |
| R2 | 5K1 | 1 | Supporting circuitry and interconnect |
| U1 | TPD4E1U06DCKR | 1 | Serial interfaces and programming |
| C3 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C1 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C2 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C9 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C10 | 100n 10V | 1 | Supporting circuitry and interconnect |
| S3 | TS-1095E | 1 | Supporting circuitry and interconnect |
| C6 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R6 | 5K1 | 1 | Supporting circuitry and interconnect |
| D3 | LED-Red | 1 | Supporting circuitry and interconnect |
| R8 | 5K1 | 1 | Supporting circuitry and interconnect |
| U2 | WS2811F | 1 | GPIO, analogue, and local control |
| R4 | 5K1 | 1 | GPIO, analogue, and local control |
| R7 | 5K1 | 1 | GPIO, analogue, and local control |
| R10 | 5K1 | 1 | GPIO, analogue, and local control |
| SD1 | MicroSD | 1 | SPI, radio, and storage |
| J3 | JST6P | 1 | SPI, radio, and storage |
| R5 | 5K1 | 1 | Supporting circuitry and interconnect |
| R3 | 5K1 | 1 | Supporting circuitry and interconnect |
| C7 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C8 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C11 | 22u 10V | 1 | Supporting circuitry and interconnect |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/wiki/Display-VG34-Schematic)
