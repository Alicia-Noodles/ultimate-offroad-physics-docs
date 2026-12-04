# Build a river that pushes vehicles

The showcase's **Main river** and **Timber creek** use Epic Water Body actors. Enabling **Ultimate Offroad Physics** also enables Epic Water and includes the adapter component.

1. Place a **Water Body River** along the crossing. Shape the bed and approaches so a truck can reach the water. Set the river spline's elevation, depth, width and velocity.
2. Add an **Offroad Epic Water Provider** to the river, assign the Water Body and enable **Follow River Channel**.
3. Start Play. Open **Live Physics Diagnostics → Water**. Drive from the dry bank into the current and check wheel immersion, vertical buoyancy and downstream drag. Repeat with a utility trailer.
4. Change the spline velocity and restart Play to sample the edited channel. The rendered banks and the sampled sections can differ at tight bends; check both sides of the bank with telemetry.

On the default-map SwitchbackReach river check, peak pickup buoyancy was **10.29 kN** and downstream drag was **25.22 kN**. The utility trailer measured **15.90 kN** and **0.64 kN** respectively. These are observations from that crossing, not tuning targets.
