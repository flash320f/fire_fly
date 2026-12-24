# Firefly

**Firefly** is a compact drone flight controller made by **Saffire**, built around the STM32H743VIT6. It combines one BMI270 IMU, one BMP388 barometer, four motor headers, and four servo headers in a 4-layer, 1.6 mm PCB.

## 3D CAD

[Download the STEP model](purple-pill(backup).step)

![3D-front](image-2.png)
![3D-back](image-3.png)

## Schematic

[Open the KiCad schematic](purple-pill(backup).kicad_sch)

![Schematic](image.png)

## PCB

[Open the KiCad PCB](purple-pill(backup).kicad_pcb)

![PCB-front](image-1.png)
![PCB-back](image-4.png)

## Bill of Materials

| Part | Specification |
|---|---|
| STM32H743VIT6 | ARM Cortex-M7, 480 MHz, 2 MB Flash |
| BMI270 | 6-axis IMU |
| BMP388 | Barometric pressure sensor |
| AP63205WU | 5 V, 2 A buck converter |
| AP7361C-FGE-7 | Adjustable LDO regulator |
| 4.7 uH Inductor | 4.6 A, 4 x 4 mm |
| USB-C Receptacle | USB 2.0, 16-pin |
| MicroSD Connector | Push-pull, microSD |

[View the complete BOM](BOM.csv)
