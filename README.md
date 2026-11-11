# CHWYTATRON

Six-degree-of-freedom robotic arm, designed as the manipulator of the [Nomad Mars rover](https://github.com/Radek-Wojcik/nomad-rover), built around custom 100:1 dual cycloidal gearboxes, BLDC motors with absolute encoders and a quick-change tool changer. Work in progress.

![License](https://img.shields.io/badge/license-All%20rights%20reserved-red) ![CAD](https://img.shields.io/badge/CAD-Fusion%20360-informational) ![Python](https://img.shields.io/badge/Python-3-informational)

<img src="docs/assets/arm-overview.jpg" alt="Render of the six-axis CHWYTATRON arm with a lattice forearm and a red gripper" width="800">

## Key features

- **Custom dual cycloidal gearbox, 100:1** — high reduction in a compact joint, with bearings and dedicated lubrication; bearings and dedicated lubrication keep mechanical losses low (efficiency not yet measured).
- **BLDC motors with integrated absolute encoders** — joint position is known at power-up with no homing routine.
- **Tool changer** — grippers, drills or sample-collection tools swap quickly through a plug-and-play interface.
- **Parametric gearbox profile generator** — `tools/cycloidal.py` prints the X and Y equations of a cycloidal disc for given roller count, roller radius, pitch circle radius and eccentricity, ready to paste into Fusion 360 as an equation curve.
- **Lightweight lattice structure** — truss-style links keep the moving mass low.

## Gallery

<table>
<tr>
<td><img src="docs/assets/joints-closeup.jpg" alt="Close-up of the wrist joints, motors and timing pulley" width="400"></td>
<td><img src="docs/assets/gripper.jpg" alt="Screw-driven parallel gripper with rubber-faced jaws" width="400"></td>
</tr>
<tr>
<td colspan="2"><img src="docs/assets/cycloidal-gearbox-section.jpg" alt="Section view of the dual cycloidal gearbox" width="800"></td>
</tr>
</table>

## Gearbox profile generator

```bash
python tools/cycloidal.py -R 30 -Rr 2 -N 11 -E 1  # example values
```

The script prints the `X equation` and `Y equation` in Fusion 360 syntax. The reduction of the stage is `N - 1`. Arguments: `-R` pitch circle radius of the outer rollers, `-Rr` radius of a single roller, `-N` number of rollers, `-E` eccentricity.

## Project structure

```
chwytatron/
├── cad/          # STEP models: full arm (zipped), cycloidal drive (STEP and Fusion archive)
├── tools/        # cycloidal.py
└── docs/assets/  # renders
```

The CAD models (Fusion 360) are in [`cad/`](cad/): the full arm assembly as a zipped STEP file (too large for GitHub unpacked) and the cycloidal drive assembly as STEP and Fusion archive (.f3z).

## My role

Designing and building the arm: kinematics, the cycloidal gearbox, the gripper and the tool changer. Status: under construction; part of the components are already built, the rest is in progress.

## License

Copyright (c) 2026 Radosław Wójcik. All rights reserved. No use, copying, modification or distribution without the author's written permission. See [LICENSE](LICENSE).

## Author

**Radosław Wójcik** — [GitHub](https://github.com/Radek-Wojcik)
