# Design overview

## Concept

Sea Explorer is a conceptual underwater robotic vehicle assembly intended to explore how a chassis, buoyancy, ballast, pressure enclosure, power system, propulsion, manipulation and sensing hardware can be packaged as one system.

The native FreeCAD file contains 195 document objects: 86 boxes, 45 cylinders, 16 Part features, 41 document groups, three axis lines, two spherical markers, one plane and one spreadsheet object.

## Architecture

### Primary frame
The frame uses left/right longitudinal rails, front/rear members, upper cross-members and vertical posts. Dedicated supports are represented for electronics, battery, arm and thruster/sensor mounts. Protective guard elements are also included around selected areas.

**Design intent:** keep a recognisable structural backbone and provide explicit mounting zones for the vehicle's major modules.

### Buoyancy and ballast
The model contains left, right and rear buoyancy modules with bracket features, as well as a ballast tray, walls and six ballast-block placeholders.

**Design intent:** make buoyancy distribution and ballast placement visible during packaging. Actual reserve buoyancy and trim are not validated by the presence of these CAD components alone.

### Pressure-housing concept and power
The electronics enclosure is represented by a cylindrical body, front/rear caps, an O-ring feature, electrical tray and penetrator placeholders. A separate battery pack, tray, retainer and service-access envelope are included.

**Design intent:** separate the protected electronics volume from the battery packaging and expose interfaces that need detailed sealing and serviceability design.

### Mobility and propulsion
Four wheel assemblies are represented with body, tread, shaft, bearing, motor-mount and guard features. Four thruster placeholders are included: two horizontal and two vertical, with corresponding mounting features.

**Design intent:** provide a starting point for discussing locomotion layout and mounting interfaces. The file does not establish motor curves, thrust capability, drivetrain performance or control allocation.

### Manipulator
The arm concept includes five joint placeholders, three links, buoyancy pods on selected links, a gripper base/palm, two fingers, tips and a tool interface.

**Design intent:** consider the manipulator as an integrated subsystem and make its mounting and packaging relationship with the vehicle visible. Kinematic range, payload, torque and contact loads still need analysis.

### Perception, instrumentation and tether
The model includes three camera placeholders, two lights and brackets, depth/IMU/temperature/conductivity/leak sensor placeholders, a sonar plate, and tether entry/strain-relief/guide/service-loop/penetration features.

**Design intent:** reserve physical locations and routing considerations for perception, instrumentation, illumination and tether interface.

## CAD organisation

The main SEA_EXPLORER group references 15 top-level groups (G00 through G14). Additional analysis-oriented groups organise mass properties, CG, CB, buoyancy, arm configurations, stability configurations, assumptions and limitations. The model also contains named CG and CB markers and five named arm configurations: stowed, forward, left, right and down.

## Design approach

The principal design choices visible in the model are modular grouping, reference axes and mounting references, left/right paired features, service-access placeholders, and early consideration of mass/buoyancy distribution. These choices help structure design iteration, but do not replace detailed drawings, tolerance analysis, simulation or physical validation.
