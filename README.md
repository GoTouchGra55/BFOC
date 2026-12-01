# BFOC

A device that works as the brushless FOC motor driver of a biped robot!

![PCB](Assets/PCB.png)

## Overview

BFOC (Biped Field Oriented Controller) is a 4 layer printed circuit board which is to be used as the motor driver of a major robot project I've been working on.

The board handles the robot's main motor control providing the necessary measurement for its brushless motors.

## Design

### Routes

![Routing](<Assets/Route 1.png>)
![Routing](<Assets/Route 2.png>)

### Schematics

![Schematics](Assets/SCH.png)  
SEE [SCHEMATICS](KiCAD/FOC.pdf)

## Build Instructions

1. Order the PCB using the provided [files](KiCAD/production).
2. Solder all SMD components according to the schematic and PCB layout.
3. Inspect all solder joints and check for shorts.
4. Connect the peripherals according to the schematic.
5. Flash the firmware and verify all interfaces.
6. Test the power rails before connecting the motors.

## BOM

| Category           | Item             |    Quantity | Supplier     | Unit Cost (USD) | Total Cost (USD) | Notes                               |
| ------------------ | ---------------- | ----------: | ------------ | --------------: | ---------------: | ----------------------------------- |
| PCB manufacturing  | JLCPCB order     |           1 | JLCPCB       |         $310.96 |          $310.96 | JLCPCB order subtotal               |
| Passive components | SMD resistors    | 2 | Daraz        |           $17.62 |            $35.24 | Ordered from daraz nepal                         |
| Passive components | SMD capacitors   | 2 | Daraz        |           $16.00 |            $32.00 | Ordered from daraz nepal                          |
| Passive components | Circular magnets |      1 pack | Amazon India |           $6.76 |            $6.76 | Ordered from daraz nepal             |
| **TOTAL**          |                  |             |              |                 |      **$438** |                                     |

### SEE [BOM](BOM.csv)

## IMPORTANT

1. Use a 3-4s LiPo battery if you decide to use this board in your project. Discard the battery if it smells "funny".

2. Check for any damage on the pcb as it can be the reason for a catastrophic failure.

## License

MIT-License - SEE [LICENSE](LICENSE)

## Author

Shaurya Tamang  
Contact: [Email](shauryatamang.dev@gmail.com)
