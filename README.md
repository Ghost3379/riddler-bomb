# riddler-bomb (Enigma Cube Prop)

> **DISCLAIMER: THIS IS A MOVIE PROP AND NOT A REAL BOMB.**  
> Built purely as a non-functional theatrical prop for the fan film ***Robin: Origins*** (no pyrotechnics, no energetic materials, no pressurized gas — the CO2 canister is empty and decorative).

---

## Concept

Designed for ***Robin: Origins*** in the direction of the **Arkham City Enigma Cube**: a "bomb that doesn't look like a bomb" and doubles as a physical **riddle box**.

- **Stealth exterior:** Hinged puzzle-box shell (`RB-main-part` + `RB-flip-part` with `"RIDDLE"` top face) and a side-mounted empty Umarex CO2 canister module.
- **On-camera wire cutting:** Female pin header sockets on the PCB hold loose colored wires running to a fake C4 prop block, so Robin can physically cut the wires on camera and fresh wires can be plugged in between takes.
- **Hidden clue:** In-universe, the device secretly emits a bat-frequency signal for the next clue (handled in post-production).

### CAD & Concept Layout

| Main Housing (`RB-main-part v7`) | Hinged Riddle Lid (`RB-flip-part v3`) |
| :---: | :---: |
| ![Main Housing](docs/images/cad-main.jpg) | ![Riddle Flip Lid](docs/images/cad-flip.jpg) |

| Internal Concept (Front) | Cuttable Fake C4 Wires (Top) |
| :---: | :---: |
| ![Concept Front](docs/images/concept-front.jpg) | ![Concept Top](docs/images/concept-top.png) |

---

## Electronics (`Enigma-cube-mainboard`)

Located in [`PCB/Enigma-cube-mainboard/`](PCB/Enigma-cube-mainboard/):

- **MCU:** Adafruit Feather M0 Express (`ATSAMD21G18`, 3.3 V, onboard LiPo charging; oriented for Micro-USB → USB-C adapter access)
- **Display:** Lite-On `LTS-3403LE` 0.8" single-digit red-orange 7-segment display (common cathode, custom project-local KiCad 9 symbol & footprint in `lib/Enigma_Local`)
- **Audio:** Magnetic buzzer stage reused from `NX-ISD v1p4` (`SMD-8503-3627-16Ω`, `ZXMN3B14FTA` N-MOSFET, `1N4148WT` flyback diode, `220 Ω` / `10 kΩ` gate network)
- **Mode Selection:** 4-position DIP switch (`SW_DIP_x04`)
- **Prop Wire Headers:** Two 5-pin female header sockets (`J1`, `J2`) for swappable cuttable wires

### PCB Layout & 3D Render

| Routed PCB (0 DRC Errors) | 3D Render |
| :---: | :---: |
| ![PCB Layout](docs/images/pcb-layout.png) | ![PCB 3D Render](docs/images/pcb-3d.jpg) |

---

## Roadmap

- [x] Mechanical shell & hinge concept (`RB-main-part v7`, `RB-flip-part v3`)
- [x] Custom KiCad 9 symbol & footprint for `LTS-3403LE`
- [x] Port `NX-ISD v1p4` buzzer driver stage + 3D model
- [x] Complete schematic & PCB routing (0 DRC errors / 0 warnings)
- [ ] Add 2 mounting holes + verify Micro-USB → USB-C edge clearance
- [ ] Export Gerbers / BOM and order PCB
- [ ] Write Feather M0 firmware (7-seg countdown/riddle patterns + DIP switch modes + buzzer)
- [ ] Final 3D print, sanding, painting, and assembly
