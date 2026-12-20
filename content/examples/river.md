# Build a river that pushes vehicles

The showcase's **Main river** and **Timber creek** use Epic Water Body actors. Enabling **Ultimate Offroad Physics** also enables Epic Water and includes the adapter component.

1. Place a **Water Body River** along the crossing. Shape the bed and approaches so a truck can reach the water. Set the river spline's elevation, depth, width and velocity.
2. Add an **Offroad Epic Water Provider** to the river, assign the Water Body and enable **Follow River Channel**.
3. Start Play. Open **Live Physics Diagnostics → Water**. Drive from the dry bank into the current and check wheel immersion, vertical buoyancy and downstream drag. Repeat with a utility trailer.
4. Change the spline velocity and restart Play to sample the edited channel. The rendered banks and the sampled sections can differ at tight bends; check both sides of the bank with telemetry.

On the default-map SwitchbackReach river check, peak pickup buoyancy was **10.29 kN** and downstream drag was **25.22 kN**. The utility trailer measured **15.90 kN** and **0.64 kN** respectively. These are observations from that crossing, not tuning targets.

## Wake and foam
Enable the Unreal Shallow Water waves group in Showcase Setup and restart the editor. Enable Vehicle Waves on the provider and tune its impact radius, strength and speed threshold. Assign a Feedback Profile to the vehicle or trailer configuration. Under Water → Water Effects, adjust wake length, width, strength, bow height, spray, foam radius and lifetime. A material instance of M_VehicleWaterWake exposes Foam Coverage, Foam Tint, Foam Shadow Fill and Rolling Crest Height Cm.

Native water impulses currently follow the local player's vehicle and its attached trailer. The wake surface and Niagara effects are visual feedback; the existing water provider supplies the hydrodynamic forces.