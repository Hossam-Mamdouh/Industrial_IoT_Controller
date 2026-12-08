# Industrial IoT Controller

An ESP32-based industrial interface PCB for monitoring sensors and controlling industrial loads.

## Preview

<p align="center">
  <img src="Photos/Industrial_IoT_Controller.png" width="49%" alt="Industrial IoT Controller PCB render">
  <img src="Photos/Industrial_IoT_Controller.gif" width="49%" alt="Industrial IoT Controller PCB animation">
</p>

## Features

- ESP32-WROOM-32E module with USB-C connection
- Six relay outputs (K1-K6), with relay driver circuitry and status LEDs
- Four optically isolated digital/industrial inputs (IN1-IN4)
- 0-10 V analog voltage input
- 4-20 mA analog current input
- Isolated RS-485 interface using ADM2587
- 24 VDC power input
- On-board 5 V and 3.3 V regulation
- Screw-terminal connections for industrial field wiring
- BOOT and RST controls
- USB-to-UART interface with CP2102N

## Main Components

| Component | Purpose |
|---|---|
| ESP32-WROOM-32E | Main controller and wireless interface |
| LM2596S-5 | 24 VDC to 5 V switching regulator |
| ADM2587EBRWZ | Isolated RS-485 communication |
| CP2102N | USB-to-UART bridge |
| TLP291 / PC817 | Input isolation |
| JQC-3FF relay types | Six switched output channels |

## Repository Contents

| Path | Description |
|---|---|
| `Industrial_IoT_Controller.kicad_pro` | KiCad project |
| `Industrial_IoT_Controller.kicad_sch` | Schematic |
| `Industrial_IoT_Controller.kicad_pcb` | PCB layout |
| `Fabrication_Files/Gerber/` | Copper, solder mask, silkscreen, paste, and edge-cut Gerber files |
| `Fabrication_Files/Drill/` | Excellon drill and drill-map files |
| `Fabrication_Files/Industrial_IoT_Controller-odb.zip` | ODB++ manufacturing package |
| `Fabrication_Files/Industrial_IoT_Controller.glb` | 3D PCB model |
| `Fabrication_Files/Industrial_IoT_Controller.pdf` | Fabrication or assembly drawing |
| `Fabrication_Files/Industrial_IoT_Controller.csv` | Bill of materials |
| `Fabrication_Files/Industrial_IoT_Controller-all.pos` | Component placement file |
| `Photos/` | PCB previews and animation |

## Opening the Project

1. Install [KiCad](https://www.kicad.org/) 10.
2. Open `Industrial_IoT_Controller.kicad_pro`.
3. Review the schematic and PCB before fabrication.
4. Export manufacturing files if you make design changes.

## PCB Fabrication

The `Fabrication_Files/` directory contains files intended for PCB manufacturing and assembly. Before ordering:

- Verify the board revision and design rules against your manufacturer's capabilities.
- Confirm relay ratings, input isolation requirements, and 24 VDC wiring practices.
- Verify the BOM and component footprints.
- Check connector pin assignments and terminal polarity.
- Apply appropriate creepage, clearance, fusing, surge protection, and enclosure practices for the intended industrial environment.

Use the ODB++ archive or the Gerber and Excellon files according to the fabrication house's preferred format.

## Safety

This board is designed to interface with industrial voltages and loads. Construction and operation should be performed only by a qualified person. Disconnect power before wiring or servicing, and use a properly rated enclosure and protective devices.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

## Author

**Hossam Mamdouh** — Embedded Systems Engineer

- [Portfolio](https://hossam-mamdouh.github.io/)
- [LinkedIn](https://www.linkedin.com/in/hossam-mamdouh/)