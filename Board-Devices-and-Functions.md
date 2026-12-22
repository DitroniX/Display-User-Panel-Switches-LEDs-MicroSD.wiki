# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/wiki/Board-Devices-and-Functions)

### GR34 user panel

<a href="https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/blob/4e35a130ef570904eeca504889f735d87940e638/Datasheets%20and%20Information/Diagrams/gr34-Board-Devices-and-Interfaces-1.2604.101-r2.pdf?v=e73e7402daf8c058" target="_blank" rel="noopener noreferrer">Printable PDF — GR34 user panel — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/4e35a130ef570904eeca504889f735d87940e638/Datasheets%20and%20Information/Diagrams/gr34-Board-Devices-and-Interfaces-1.2604.101-r2.png?v=eba5efe31efc926e" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/4e35a130ef570904eeca504889f735d87940e638/Datasheets%20and%20Information/Diagrams/gr34-Board-Devices-and-Interfaces-1.2604.101-r2.png?v=eba5efe31efc926e" alt="GR34 user panel board devices and interfaces diagram" /></a>

### GR35 user panel

<a href="https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/blob/4e35a130ef570904eeca504889f735d87940e638/Datasheets%20and%20Information/Diagrams/gr35-Board-Devices-and-Interfaces-1.2604.103-r2.pdf?v=650f1bc9b48676b8" target="_blank" rel="noopener noreferrer">Printable PDF — GR35 user panel — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/4e35a130ef570904eeca504889f735d87940e638/Datasheets%20and%20Information/Diagrams/gr35-Board-Devices-and-Interfaces-1.2604.103-r2.png?v=95d6004577b0a15e" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/4e35a130ef570904eeca504889f735d87940e638/Datasheets%20and%20Information/Diagrams/gr35-Board-Devices-and-Interfaces-1.2604.103-r2.png?v=95d6004577b0a15e" alt="GR35 user panel board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **GR34 and GR35 Display Panels**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest panel sources reviewed: **Display User Panel VG-GR34 1.2604.101 Schematic.pdf** and **Display User Panel VG-GR35 1.2604.103 Schematic.pdf**.

GR34 and GR35 are host-driven panels, not independent MCU boards. An OLED is an external fitted display option, with its own SH1106/SSD1306-compatible driver. The two panel layouts have separate schematic and connector pages.

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| MicroSD socket | Provides removable storage when a card is fitted. | SPI with its own chip-select; host SD/filesystem support |
| Expansion/display interface | Connects an optional OLED or user panel; the host board supplies the application. | I2C, GPIO, and the documented expansion connections; display driver depends on the fitted display |
| User/reset switches | Provide local user inputs or reset/programming controls. | Host GPIO and boot/reset wiring; no standalone microcontroller on the panel |
| WS2811 RGB driver and RGB LED | Provide the panel RGB status indication under host control. | LED data connection from the host; a WS2811-compatible driver |

## Interface and component references

- [Display Board Pin Mapping](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/wiki/Display-Board-Pin-Mapping)
- [Display VG34 Schematic](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/wiki/Display-VG34-Schematic)
- [Display VG35 Schematic](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/wiki/Display-VG35-Schematic)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
