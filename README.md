# Industrial IoT Controller
![Industrial IoT Controller PCB](Photos/Industrial_IoT_Controller.png)
An ESP32-based industrial control PCB designed for monitoring field signals and switching external loads. The project includes a KiCad schematic and PCB layout, rendered board images, a 3D model, and fabrication outputs ready for PCB production.
> **Safety notice:** This board is intended for low-voltage control and industrial automation work. Relay, input, and power terminals may be connected to hazardous voltage or current. An appropriately qualified person should verify isolation, wiring, protection, ratings, and grounding before energizing a production installation.
## Project Overview
**Industrial IoT Controller** is an ESP32-WROOM-32E control board with interfaces commonly used in industrial systems:
- ESP32 Wi-Fi and Bluetooth control platform
- Four digital/industrial field inputs
- One 0–10 V analog sensor input
- One 4–20 mA analog sensor input
- 6 × 24 VDC relay opto-isolated outputs, rated up to 10 A
- Isolated RS-485 communication
- USB-C for 5 V power and USB-to-UART access for programming/debugging
- Protected 24 V DC power input
- Dedicated LM2596-based 24 V to 5 V converter
- Status LEDs, reset button, and boot button
The board is supplied as a KiCad 10.0 hardware design. It does not currently contain application firmware or a software setup guide.
## Key Components
| Function | Main component |
|---|---|
| Main controller | ESP32-WROOM-32E, 8 MB |
| USB-to-UART | CP2102N |
| Isolated RS-485 | ADM2587EBRWZ |
| 24 V to 5 V conversion | LM2596S-5 |
| Relay outputs | 6 × JQC-3FF type relays |
| Relay drivers | 6 × BSS138 MOSFETs |
| USB input | USB-C receptacle |
| Board logic supply | 3.3 V from the on-board power circuitry |
## Board Interfaces
### Digital / Field Inputs
The schematic exposes four field inputs labeled **IN1** through **IN4**. Their field-ground connections are identified as `DIN1_FIELD_GND` through `DIN4_FIELD_GND`. The exact accepted voltage range and wiring polarity should be confirmed against the schematic and BOM before field connection.
### Analog Inputs
The board provides one terminal block for a **0–10 V** sensor and one terminal block for a **4–20 mA** sensor. Both should be wired only after confirming the ground arrangement and input protection on the schematic.
### Relay Outputs
There are six relay groups labeled **RLY1** through **RLY6**. The layout uses three-terminal screw blocks for relay connections, and each relay has separate drive control labeled `RLY1_CTRL` through `RLY6_CTRL`.
Relay outputs must be protected with the appropriate load-rated fuse or circuit breaker. Shared relay power, normally open, normally closed, and common terminal arrangements are defined in the schematic and by the relay output blocks.
### RS-485
The RS-485 interface uses the **ADM2587EBRWZ** isolated transceiver with:
- Differential signals `RS485_A` and `RS485_B`
- Direction control `RS485_DIR`
- TX and RX signals
- Isolated ground `RS485_ISO_GND`
- An RS-485 termination jumper labeled `RS485_TERM`
Check the termination resistor setting and bus biasing for the target network topology. Do not enable termination unless it is required for the bus segment.
### Power Input
The board is designed around a **24 V DC** input. The 24 V rail is protected and converted to a 5 V rail with an LM2596 switching regulator. USB-C can provide 5 V to the board through the USB interface.
Before assembly or power-up:
1. Verify input polarity and voltage.
2. Confirm the USB-C and external 5 V/24 V supply arrangements do not conflict.
3. Verify fuse ratings and current requirements.
4. Confirm relay coil and field-supply grounding arrangements.
## Board Specifications
| Parameter | Value |
|---|---|
| PCB format | Two-layer KiCad PCB |
| PCB thickness | 1.6 mm |
| Board size | Approximately 102 × 174 mm |
| Core / dielectric | FR4, 1.51 mm core; 4.5 dielectric constant |
| Copper finish | None specified |
| Main processor | ESP32-WROOM-32E, 8 MB |
| Relay quantity | 6 |
| Digital field inputs | 4 |
| Analog inputs | 0–10 V and 4–20 mA |
| Communication | USB and isolated RS-485 |
| Primary external supply | 24 V DC |
The board dimensions above are derived from the board edge defined in the generated Gerber profile.
## Repository Structure
```text
.
├── Industrial_IoT_Controller.kicad_sch   # KiCad schematic
├── Industrial_IoT_Controller.kicad_pcb   # KiCad PCB layout
├── Industrial_IoT_Controller.kicad_pro   # KiCad project
├── fp-lib-table                          # Footprint library table
├── sym-lib-table                         # Symbol library table
├── Photos/
│   ├── Industrial_IoT_Controller.png     # PCB render
│   └── Industrial_IoT_Controller.gif     # Board animation
├── Fabrication_Files/
│   ├── Gerber/                            # Gerber and drill manufacturing files
│   ├── Drill/                             # Excellon drill files
│   ├── Industrial_IoT_Controller.csv     # BOM export
│   ├── Industrial_IoT_Controller.pdf     # Schematic Diagram
│   ├── Industrial_IoT_Controller.glb     # 3D board model
│   ├── Industrial_IoT_Controller-odb.zip  # ODB++ manufacturing archive
│   └── Gerber.rar                         # Compressed Gerber archive
└── LICENSE
```
## Opening the Hardware Project
1. Install [KiCad 10.0](https://www.kicad.org/) or a compatible KiCad release.
2. Clone this repository.
3. Open `Industrial_IoT_Controller.kicad_pro`.
4. Use the schematic editor for electrical review and the PCB editor for board review.
The design is revision 1. Imported and custom components use library entries stored or referenced through the project library tables.
## Manufacturing
The `Fabrication_Files` directory contains generated Gerber, drill, ODB++, placement, and 3D outputs.
For a normal PCB fabrication package, upload the contents of:
- `Fabrication_Files/Gerber`
- `Fabrication_Files/Drill`
Use `Industrial_IoT_Controller.pdf` for Schematic Diagram inspection and `Industrial_IoT_Controller.csv` for the component placement/BOM export. The CSV and KiCad source remain the authoritative references because rendering and export files may differ after later design revisions.
## Assembly and Validation Checklist
- Inspect solder joints and component orientation before power is applied.
- Verify the ESP32 module, CP2102N, power converter, and RS-485 transceiver placements.
- Confirm relay coil polarity and MOSFET drivers.
- Measure 5 V and 3.3 V rails before connecting sensors or relays.
- Confirm USB-C and 24 V supply arrangements.
- Test digital and analog inputs with a controlled test source.
- Test isolated RS-485 on a low-energy bench bus before field installation.
- Test one relay load at a time and confirm fuse, wiring, and enclosure ratings.
- Verify creepage, clearance, isolation, enclosure, and EMC requirements for the final application.
## License
See [LICENSE](LICENSE) for the repository license.
## Author
Designed and documented by **Hossam Mamdouh**.
