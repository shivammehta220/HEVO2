# HEVO2 — Hypercube Evolution Revived

A fully revived Hypercube Evolution build featuring Klipper, linear rails, Eddy Duo, and high-flow extrusion — engineered for large-format prototyping.

![Full printer build](./images/full-build.jpeg)

## Overview

This is my rendition of the Hypercube Evolution platform by scott3d. The platform has been around for quite a while and is fairly inactive now, but this build brings it back to modern standards.

It's not as fast as a Bambu Lab or a Prusa (roughly 15% slower than a P1S), but it has a large build area. With the Hemera extruder, the main goal is printing large mechanical parts. With Klipper, custom macros, and tuning features like pressure advance, it's far more capable than the original design ever was.

## Key Features

- **Linear rail XY motion** — HEVORT conversion with MGN12H rails
- **Klipper firmware** — Flexibility, pressure advance, and a strong feature set
- **Eddy Duo bed sensor** — Painless homing and compatibility with multiple bed types
- **Silicone bed heater** — Faster warmups and more consistent heating
- **Hemera extruder + E3D Volcano nozzles** — Reliable high-flow extrusion
- **Large print volume** — 280 × 285 × 350 mm
- **Dual aux fans** — Steady airflow across the print for better bridging and PLA performance
- **Enclosure** — Enables ABS and ASA printing
- **Home Assistant integration** — Remote monitoring, auto-shutdown, and air filter control

## Motion System

The original HEVO used linear rods. While they work well, they add a lot of moving mass, which limits speed.

This build uses the **HEVORT XY system**, which moves the motors to the rear of the printer and outside the frame. The X linear rail sits on a 2020 aluminum extrusion, making it much stiffer. Moving the motors outside the frame frees up build space and helps stabilize the frame under motion.

The **Z axis** uses the original HEVO design. Klipper's Z tilt adjustment keeps the bed level without needing a more complex kinematic system.

![Motion system — HEVORT XY rails](./images/motion-system.jpeg)

## Toolhead — Hemera

The Hemera (original version, not XS) is heavier than modern alternatives, which limits speed, but it performs very well across many filament types and nozzle configurations.

The original heater core has been replaced with a **CHCB-V KIT ceramic heating core** that accepts E3D Volcano nozzles — much better suited for larger nozzles at higher flow rates.

![Hemera toolhead close-up](./images/toolhead.jpeg)

## Electronics

- **BTT Manta M8P** with a **Raspberry Pi CM4** — plenty of headroom for extra fans, motors, GPIO, CAN, and USB devices
- All electronics are mounted on **DIN rails** — easy to swap and rearrange as the design evolves
- PSU mounted on the bottom; remaining electronics on the rear panel
- Cables managed with reusable zip ties and cable tie mounts

![Electronics on DIN rails](./images/electronics.jpeg)

## Klipper & Home Assistant

Running **Fluidd** as the UI, along with **KlipperScreen**, **KAMP**, **Crowsnest**, and **Eddy**.

The Home Assistant Moonraker integration enables:

- Safe Raspberry Pi shutdown (wait ~30 s, then cut power to the whole printer)
- Automatic power-off one hour after print completion
- Remote print monitoring
- Air filter activation while a print is active

> **Note:** The Klipper and Home Assistant configs in this repo are specific to this build. Don't use them verbatim — make sure everything matches your printer first.

![Fluidd dashboard](./images/klipper-dashboard.jpeg)

![Home Assistant dashboard](./images/HA-dashboard.jpeg)

## Enclosure

A ~$50 tent enclosure. A custom acrylic enclosure with a Voron Clicky Clacky door and Nevermore vent was designed but would have cost $1000+ in parts. The tent is sufficient for printing higher-temperature filaments like ABS and ASA.

![Tent enclosure](./images/enclosure.jpeg)

## Aux Fans

Dual auxiliary fans provide steady airflow across the entire print. Unlike the part cooling fan (which moves with the toolhead and may only cool each area briefly), aux fans deliver consistent cooling especially helpful on large PLA parts.

![Aux fans mounted on the printer](./images/aux-fans.jpeg)

![Sample print — SpaceX helmet in PLA Pro](./images/sample-print.jpeg)

## Parts List


| Component     | Detail                                      |
| ------------- | ------------------------------------------- |
| Controller    | BTT Manta M8P + Raspberry Pi CM4            |
| Extruder      | Hemera with CHCB-V KIT ceramic heating core |
| Bed Probe     | Eddy Duo                                    |
| Linear Rails  | MGN12H                                      |
| Bed Heater    | Silicone heater pad                         |
| Nozzles       | E3D Volcano                                 |
| Printed Parts | ABS filament                                |


## Repository Structure

```
HEVO2/
├── cad/              # CAD source files (Fusion 360, STEP, etc.)
├── stl/              # Printable STL files
├── klipper-config/   # Klipper configuration files
├── home-assistant/   # Home Assistant automations and configs
├── images/           # Build photos and reference images
└── README.md
```

