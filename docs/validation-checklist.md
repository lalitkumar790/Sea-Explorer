# Engineering validation checklist

The current FreeCAD assembly is a concept-level layout. The CAD file explicitly flags several areas that require further work. This checklist separates what is represented from what must be verified.

| Area | Represented in CAD | Required before fabrication or operation |
|---|---|---|
| Frame | Rails, cross-members, posts, equipment supports and guards | Material selection, load cases, joint details, fastener sizing, FEA and proof testing |
| Pressure enclosure | Body, end caps, O-ring feature and penetrator placeholders | Pressure-vessel calculations, wall thickness review, seal specification, penetrator qualification and hydrostatic testing |
| Buoyancy and trim | Three buoyancy modules, ballast components, CG/CB markers and analysis groups | Verified masses and displaced volumes, reserve-buoyancy calculation, trim study and controlled water testing |
| Hydrodynamics | Vehicle packaging and propulsion placeholders | CFD and/or empirical testing, drag estimates, stability in motion and tether-load assessment |
| Mobility | Four wheel assemblies | Motor/gearbox selection, torque and speed calculations, bearing and shaft checks, traction assessment |
| Thrusters | Four thruster placeholders and mounts | Thrust requirements, motor/ESC selection, thermal checks, mount strength and control-allocation validation |
| Manipulator | Five-joint concept, links and gripper | Kinematic model, workspace, torque/payload analysis, joint limits, sealing and contact-load validation |
| Sensors and cameras | Component placeholders and mounting features | Field of view, calibration, sensor selection, connector and environmental qualification |
| Electrical and tether | Battery, enclosure interfaces, penetrators and tether routing features | Power budget, isolation, fuse protection, connector ratings, strain relief and ingress-protection tests |
| Drawings and manufacture | 3D layout only | Fully dimensioned drawings, GD&T, tolerances, BOM, manufacturing processes and assembly instructions |

## Explicit non-claims

- No claim of completed finite-element analysis.
- No claim of a completed hydrostatic pressure test or waterproofing test.
- No claim of measured buoyancy, stability or hydrodynamic performance.
- No claim of validated actuator sizing, payload or manipulator performance.
- No claim that the current CAD file is manufacturing-ready.
