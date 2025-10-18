# Pi Slice Rack

![Pi Slice Rack](img/setup.png)
![Pi Slice Rack](img/fusion-img.png)

## Introduction

The Pi Slice Rack is the densest solution for mounting multiple Raspberry Pi model B boards into the 10" rack format. Designed for scalability, it is ideal for labs, classrooms, and makerspaces.

## Bill of Materials (BOM)

| Item                | Description                        | Quantity |
|---------------------|------------------------------------|----------|
| Aluminium front-plate    | Laser-cut aluminum, 1mm thick      | 1        |
| Aluminium pi-bracket      | Laser-cut aluminum, 1mm         | 0 to 10        |
| Aluminium blank plate    | Laser-cut aluminum, 1mm               | 0 to 10        |
| M3 bolt           | Stainless steel, 5mm length        | 20       |
| M3 standoff             | Stainless steel, 10mm length                    | 20       |
| M3 bolt           | Stainless steel, 8mm length        | 20       |
| Heatset Insert             | Brass, M3x5x4                    | 20       |
| M2.5 bolt           | Stainless steel, 8mm length        | 40       |
| M2.5 nut           | Stainless steel        | 40       |  

Depending on the backbone version you choose. Make sure to get 4 m4 bolts of 10mm length to attach the split sections. make sure to print the backbone and pi standoffs as required by your setup.

## Ordering Metal Parts

To order the aluminium parts.
1. Download the provided DXF files from the `/sheet-metal` directory.
2. Make sure your CNC vendor is set to use aluminium, 1mm thickness.
3. Ensure fold lines are marked as bends, not cuts, in the fabrication instructions.
4. You can choose to hand-bend the parts yourself or have them bent by the service you are ordering from.

## Assembly Instructions
1. Fold the aluminium sheet metal parts as shown in `./img/standoff-img`. If you opt for pre-bent parts, ensure your vendor bends them correctly.
2. Since the Pi standoffs are very low, apply non-conductive tape (such as Kapton tape) to the bottom of each Pi bracket.
3. Attach the 10mm M3 standoffs to each Pi bracket using two 5mm M3 bolts to make each bracket assembly rigid.
4. Mount each Raspberry Pi to its bracket using four M2.5 8mm bolts and four M2.5 nuts.
5. Insert 10 heatset inserts into the backbone, making sure to insert them from the curved side.
6. Attach the Pi brackets to the front plate with two M3 8mm bolts, using the two backbones for support.

![Standoff Assembly](img/standoff-img.jpg)
![Pi Slice Rack](img/empty-img.jpg)

## Credits

All design, documentation, and assembly instructions were created by me. If you have improvements or suggestions, please message me on [GitHub](https://github.com/Coole-Guus).

## License

This project is licensed under the terms described in [LICENSE.md](LICENSE.md).