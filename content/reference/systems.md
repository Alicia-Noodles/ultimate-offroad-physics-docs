# Physics and feedback reference

| System | Where to author it | What to inspect on a test drive |
| --- | --- | --- |
| Powertrain | Vehicle physics configuration, engine and transmission profiles | RPM, selected gear, wheel torque. Manual clutch and torque converter modes require the advanced tire solver. Legacy assets retain the legacy drive path. |
| Axles and steering | Each axle's wheel list, suspension and steering configuration | Axle load transfer, steering angles and differential state. Test a diagonal obstacle at walking speed. |
| Tires | Tire profile, carcass and inflation settings | Loaded radius, wheel angular speed, longitudinal and lateral slip. Try firm ground before testing weak soil. |
| Soil and underbody | Painted surface and layers, soil depth and strength, underbody contact regions | Wheel sinkage, excavation and chassis grounding. Sustained wheelspin can excavate weak soil at near-zero vehicle speed. |
| Water | Water providers, vehicle buoyancy samples and intake profile | Immersion, buoyancy, downstream drag and intake state. Sample the dry bank as a control. |
| Feedback | Feedback profiles, MetaSound rolling/sliding loops and Niagara effects | Compare unloaded wheels, rolling contact and wheelspin. Shared-material contacts drive grouped voices. |

**When a truck struggles on a grade**, compare gear and wheel speed with chassis speed. High wheel speed with little forward travel points toward traction or digging. Falling engine speed with little wheelspin points toward gearing or available torque. Check trailer brakes and underbody contact before changing the engine curve.
