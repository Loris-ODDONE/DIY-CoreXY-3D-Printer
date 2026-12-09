 <div align="right">
  <a href="README.md">
    <img src="https://img.shields.io/badge/EN-English-C74646?style=for-the-badge" alt="English">
  </a>
  <a href="README_FR.md">
    <img src="https://img.shields.io/badge/FR-Français-2563A6?style=for-the-badge" alt="Français">
  </a>
</div>

# DIY CoreXY 3D Printer

A CoreXY 3D printer that I designed and built myself for high-temperature printing. V1, made from plywood, already prints ABS and PETG. V2, built with aluminum extrusions, is currently in development.

<div align="center">
  <img src="Pictures/20261201_165849.jpg" width="48%" alt="DIY CoreXY 3D Printer – V1">
  <img src="Video/timelapse_eds_PLA_2h11m.gif" width="48%" alt="3D printing timelapse">
</div>

**V1 Key Specifications**

| Heated chamber | Build plate | Printing speed | Max. acceleration | Materials |
| --- | --- | --- | --- | --- |
| **70 °C** | **180 °C** | **200 mm/s** | **12,000 mm/s²** | **ABS, PETG** |

## The Project

I wanted a high-temperature 3D printer that I could design and build myself, while also leaving room for future upgrades. This repository documents each version, including what worked and what didn't. The printer runs Klipper on a Raspberry Pi 4, with a BigTreeTech Octopus mainboard.

## Two Versions

### V1: Plywood

A fully enclosed printer built from 19 mm plywood, featuring a heated chamber and a 750 W, 230 V heated bed. This is the version I currently use for printing.

See the full details: [V1](V1.md)

<p align="center">
  <img src="Pictures/20260808_125403.jpg" width="500">
</p>

### V2: Aluminum Extrusions

An aluminum extrusion frame, with the motors moved outside the heated chamber and cooled by fans, a three-motor Z-axis and an air filtration system. Currently in development.

See the full details: [V2](V2.md)

|  | V1 (current) | V2 (in development) |
| --- | --- | --- |
| Frame | 19 mm plywood | Aluminum extrusions |
| Panels | Plywood | Polycarbonate and ACM |
| CoreXY motors | Inside the chamber | Outside the chamber, in the rear corners |
| Z-axis | 2 lead screws | 3 motors with lead screws |
| Homing and probing | Sensorless homing, inductive probe | Physical endstops, nozzle-contact bed probing |
| Filtration | No | Yes |
| Nozzle changing | No | Multiple nozzles planned |

## Key Technical Features

- **A heated chamber capable of reaching 70 °C, with only the motors inside.** The electronics are kept separate in a cooled compartment.
- **A 750 W, 230 V heated bed controlled by a solid-state relay (SSR).** The Raspberry Pi stays powered on and can remotely switch the entire printer on and off.
- **Input Shaper calibrated using an accelerometer**, to reduce ghosting at high printing speeds.
- **A print progress and failure detection system** that analyzes the printed part to estimate progress and detect failed prints (see below).

<p align="center">
  <img src="Pictures/Img_mainsail.png" width="800">
</p>

## Further Details

- [V1](V1.md): The plywood enclosure — specifications, referenced components and construction history.
- [V2](V2.md): The aluminum extrusion version — the same documentation structure for the version currently in development.

## Related Projects

- **In-line filament drying** (separate GitHub project, proof of concept in progress): Slightly heated air from the hotend heatsink fan is redirected into the filament PTFE tube instead of being exhausted. Moist air is then released through the filter, if one is installed.
- **Print progress and failure detection classifier**: A PyTorch model (transfer learning using MobileNetV3) and a separate YOLO model (AI_Piece_Locator) that detects the printed part and zooms in on it. Training images are organized into individual folders, each containing a `label.json` file specifying its class.
