# SEA EXPLORER
### Modular underwater robotic vehicle — FreeCAD concept assembly

Sea Explorer is a concept-level CAD study of an underwater robotic vehicle (ROV). The FreeCAD model brings its structural, buoyancy, ballast, enclosure, power, mobility, manipulation, sensing and tether subsystems into one organised assembly.

![Sea Explorer subsystem map](assets/sea-explorer-system-map.svg)

> **Design status:** Concept CAD for design exploration and portfolio demonstration. This is not a certified or field-validated underwater vehicle. Pressure integrity, waterproofing, structural strength, hydrodynamics, actuator sizing and operational safety require separate engineering validation and physical testing.

## Project at a glance

| Item | Details |
|---|---|
| CAD platform | FreeCAD |
| Native model | `SEA_EXPLORER.FCStd` (included in the downloadable project package; binary upload to this repository is still pending) |
| FreeCAD document objects | 195 |
| Object mix | 86 boxes, 45 cylinders, 16 features, 41 groups, 3 lines, 2 spheres, 1 plane, 1 spreadsheet |
| Top-level organisation | 15 groups (`G00`–`G14`) |

## Subsystems represented

- **Structure:** longitudinal rails, cross-members, posts, equipment supports and guards.
- **Buoyancy and ballast:** left/right/rear buoyancy modules, brackets, ballast tray and six ballast-block placeholders.
- **Enclosure and power:** cylindrical pressure-housing concept, end caps, O-ring feature, penetrators, electronics tray and battery pack.
- **Mobility and propulsion:** four wheel assemblies and four thruster placeholders (two horizontal, two vertical).
- **Manipulation:** five-joint arm concept, links, buoyancy pods and two-finger gripper.
- **Perception:** three camera placeholders, paired lights, depth/IMU/environmental/leak-sensor placeholders and sonar plate.
- **Tether:** entry, strain relief, guide, service loop and penetration features.

## Design decisions

1. **Modular organisation:** 15 top-level groups separate major areas of the vehicle for inspection and iteration.
2. **Reference geometry:** longitudinal/lateral/vertical axes, wheel-axis references, buoyancy references, housing axis and nominal CG/CB markers support layout reasoning.
3. **Balanced packaging intent:** paired left/right modules and mounts make symmetry and packaging constraints visible.
4. **Serviceability:** battery service-access envelope, enclosure end features, penetrator locations and tether strain relief are represented early.
5. **Integrated manipulation:** the arm and gripper are considered part of the vehicle's overall mechanical package.
6. **Explicit limitations:** the model records the need for FEA, hydrostatic testing, water testing, CFD/experiments and actuator validation.

## Repository contents

- `assets/sea-explorer-system-map.svg` — illustrative subsystem map (not a CAD render).
- `docs/design-overview.md` — subsystem breakdown and design rationale.
- `docs/validation-checklist.md` — engineering validation still required.
- `cad/SEA_EXPLORER.FCStd` — intended location for the native model; upload is pending because the connected GitHub workflow cannot transfer this binary file directly.

## Open the model

Once `cad/SEA_EXPLORER.FCStd` is present in the repository:

1. Install [FreeCAD](https://www.freecad.org/).
2. Download and open the `.FCStd` file.
3. Expand `SEA_EXPLORER` and the `G00`–`G14` groups in the model tree.
4. Inspect the `AN_*`, `SEA_EXPLORER_DESIGN_ASSUMPTIONS` and `ANALYSIS_LIMITATIONS` groups.

## Engineering work still required

The current file is a 3D layout, not a manufacturing release. Before fabrication or operation, the design needs dimensioned drawings and GD&T, a reviewed BOM, pressure-vessel and seal design, structural analysis, verified buoyancy/trim calculations, hydrodynamic assessment, actuator sizing, electrical safety review and physical testing.

See [Design overview](docs/design-overview.md) and [Validation checklist](docs/validation-checklist.md).

## Author

**Lalit Kumar** · M.Tech Automation & Robotics, MANIT Bhopal  
[GitHub](https://github.com/lalitkumar790) · [LinkedIn](https://linkedin.com/in/lalitkumar020)

## Rights

The source CAD document carries an **All rights reserved** notice. This repository does not grant an open-source licence.
