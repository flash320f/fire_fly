# Firefly

**Firefly** is a compact drone flight controller made by **Saffire** aka me hehe ^^, built around the STM32H743VIT6. It combines one BMI270 IMU, one BMP388 barometer, four motor headers, and four servo headers in a 4-layer, 1.6 mm PCB.

It is a 50 by 50 mm flight controller board built on STM architecture and design specs. I designed the schematics specifically for RC planes that is why it is big. It has 4 layers with two solid copper layers between top and bottom copper layers.

It is named firefly because fireflies are supercool and rare, did u know fireflies produce almost heatless light, isn't that crazyy! Anyways, below are the files for the project.

## 3D CAD

[Download the STEP model](<3D CAD/firefly.step>)

![Firefly 3D model, front view](Images/image-2.png)
![Firefly 3D model, back view](Images/image-3.png)

## Schematic

[Open the KiCad schematic](<Firefly FC/firefly.kicad_sch>)

![Firefly flight controller schematic](Images/image.png)

## PCB

[Open the KiCad PCB](<Firefly FC/firefly.kicad_pcb>)

![Firefly PCB, front view](Images/image-1.png)
![Firefly PCB, back view](Images/image-4.png)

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

[View the complete BOM](<Gerber (production)/BOM.csv>)
