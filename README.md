# DMT E24 Component System

Stackable, 3D-printable drawer units for storing SMD resistors and capacitors by E24 value. Each row of a 12x3 unit holds half a decade, so two units side by side cover three full decades with one drawer per value.

![Twelve stacked units with 432 labelled drawers, resistors on the left and capacitors on the right](img/DMT-E24-432-Studio.png)

## Units

There are two housings. They have the same outer dimensions and the same stacking features, so they can be mixed in one stack.

<img src="img/App_Cover_DMT-E24-Render-3x4.png" alt="Three stacked units: 12x3 resistors on top, 12x3 capacitors in the middle and a 6-4-2 unit at the bottom" width="480">

### 12x3

36 narrow drawers in three rows of 12. The drawers are sized for strips of cut tape, and each has a recessed label area on the handle.

![12x3 unit with 36 labelled resistor drawers, two of them pulled out](img/DMT-E24-36-Studio.png)

Close-up of two open drawers with cut tape inside:

![Close-up of the 150R and 220R drawers pulled out, filled with strips of cut tape](img/Model_pic_1.png)

### 6-4-2

12 wider drawers for parts that don't fit the narrow ones: six in the top row, four in the middle and two at the bottom.

![6-4-2 unit with three drawer widths, some of them pulled out](img/DMT-E24-642-Studio.png)

## Dimensions

All values are in millimetres, measured from the STEP files.

| Part | Width | Depth | Height | Quantity per unit |
| --- | --- | --- | --- | --- |
| Housing (both types) | 143 | 123 | 66 | 1 |
| 12x3 drawer | 9.9 | 137.4 | 18.35 | 36 |
| 6-4-2 drawer, top row | 21.6 | 137.4 | 18.35 | 6 |
| 6-4-2 drawer, middle row | 33.3 | 137.4 | 18.35 | 4 |
| 6-4-2 drawer, bottom row | 68.4 | 137.4 | 18.35 | 2 |

Drawer depth includes the handle, which sticks out 16 mm in front of the housing.

The housing has two ridges on the bottom that sit in the two slots on top of the unit below. The ridges are 1.2 mm high, so each extra unit adds 64.8 mm to the stack.

![A 12x3 resistor unit stacked on a 12x3 capacitor unit](img/Model_pic_2.png)

## Printing

[Component_Drawer_1U.3mf](bambu/Component_Drawer_1U.3mf) is a Bambu Studio project with the parts for both unit types laid out on five plates:

| Plate | Contents |
| --- | --- |
| 1 | 32 drawers for the 12x3 unit |
| 2 | 12x3 housing |
| 3 | 6-4-2 housing |
| 4 | 6-4-2 drawers: 2 from the top row, all 4 from the middle row and both from the bottom row |
| 5 | The other 4 top row drawers for the 6-4-2 unit |

A full 12x3 unit needs 36 drawers, so print four more after plate 1.

The project is set up for a Bambu Lab X1 Carbon with a 0.4 mm nozzle and a textured PEI plate. It uses the 0.20 mm Standard profile with PLA, 2 walls, 15% grid infill and no supports. The housings print standing on their back, with the drawer openings facing up.

For other printers or slicers, use the single-part 3MF files listed below. They contain only the model, without print settings.

## Stickers

[DMT-E24-V101-Stickers.pdf](sticker/DMT-E24-V101-Stickers.pdf) is an A4 sheet with labels for all 432 drawers of the layout below. Resistor labels have a green stripe and capacitor labels an orange one. The spare drawers get blank labels with the same stripe.

Each label is 7.7 x 7 mm. Print the sheet at 100% scale and check that the line in the top right corner measures 50 mm before cutting. There are no labels for the 6-4-2 drawers.

## The 432-drawer layout

The full assembly is 12 of the 12x3 units, four wide and three high. It measures 572 x 139 x 195.6 mm (width x depth x height) with the drawers closed.

| Section | Units | Drawers | Labelled values | Spare drawers |
| --- | --- | --- | --- | --- |
| Resistors | 6 | 216 | 0R01 to 910K, 1M and 0R | 22 |
| Capacitors | 6 | 216 | 1p to 91u and 100u | 23 |

## Files

Print files:

| File | Contents |
| --- | --- |
| [Component_Drawer_1U.3mf](bambu/Component_Drawer_1U.3mf) | Bambu Studio project with both unit types |
| [Frame_standard.3mf](bambu/32_Drawer/Frame_standard.3mf) | 12x3 housing |
| [Drawer_standard.3mf](bambu/32_Drawer/Drawer_standard.3mf) | 12x3 drawer, print 36 |
| [Frame_6-4-2.3mf](bambu/6-4-2_Drawer/Frame_6-4-2.3mf) | 6-4-2 housing |
| [Drawer_6.3mf](bambu/6-4-2_Drawer/Drawer_6.3mf) | 6-4-2 top row drawer, print 6 |
| [Drawer_4.3mf](bambu/6-4-2_Drawer/Drawer_4.3mf) | 6-4-2 middle row drawer, print 4 |
| [Drawer_2.3mf](bambu/6-4-2_Drawer/Drawer_2.3mf) | 6-4-2 bottom row drawer, print 2 |

Stickers:

| File | Contents |
| --- | --- |
| [DMT-E24-V101-Stickers.pdf](sticker/DMT-E24-V101-Stickers.pdf) | Label sheet for the 12x3 drawers, A4 |

CAD files:

| File | Contents |
| --- | --- |
| [DMT-E24-V101_Unit_Full_32x.step](src/DMT-E24-V101_Unit_Full_32x.step) | One 12x3 unit: housing and 36 drawers |
| [DMT-E24-V101_Unit_Full_6-4-2.step](src/DMT-E24-V101_Unit_Full_6-4-2.step) | One 6-4-2 unit: housing and 12 drawers |
| [DMT-E24-V101_Complete-432.step](src/DMT-E24-V101_Complete-432.step) | The 432-drawer assembly |

The STEP files are assemblies with the housing and drawers as separate bodies, so you can export single parts from any CAD program that reads STEP. They don't include the labels shown in the renders.

## License

Copyright (c) 2027 David Sipos (DvidMakesThings)

All mechanical designs, CAD files, 3D models, renders and
documentation in this repository are licensed under the
Creative Commons Attribution-NonCommercial-ShareAlike
4.0 International License (CC BY-NC-SA 4.0).

Commercial use requires prior written permission.

See [LICENSE](LICENCE.txt) for details.

## Contact

For questions or feedback:
- **Email:** [info@dmt-hw.com](mailto:info@dmt-hw.com)
- **GitHub:** [DvidMakesThings](https://github.com/DvidMakesThings)

## Contributing

Contributions are welcome! As this is an early-stage project, please reach out before 
making substantial changes:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/concept`)
3. Commit your changes (`git commit -m 'Add concept'`)
4. Push to the branch (`git push origin feature/concept`)
5. Open a Pull Request with a detailed description
