# Generate a vehicle from your mesh

Enable **Ultimate Offroad Physics** in the project and restart Unreal. Start with a skeletal vehicle mesh, named wheel bones and a usable chassis physics asset. The wizard reads the wheels and chassis; it does not build collision hulls or animate an axle rig for you.

1. Open **Ultimate Off-Road Tools → Vehicle Setup Wizard** and choose the mesh. Select **Suggest wheel bones**. Review the groups along local X. Mesh-local +X is forward and +Y is right.
2. Correct each wheel's bone, side, radius and width. Assign steering and driven outputs by axle. For a 6×6, check that the middle axle has its own wheel pair. Configure mass, center of mass, suspension travel and damping.
3. Configure the engine, gear ratios, transfer case and differentials. Run **Validate layout** and inspect the rest positions and sprung loads before generating assets.
4. Choose a destination under `/Game`, click **Generate vehicle**, and **Save All**. Place the generated Blueprint over firm ground and assign player possession for the test.
5. Bind throttle, brake and steering to the movement component or supply the generic pawn's named **Throttle**, **Brake** and **Steer** axis mappings. Check that steering, braking and wheel contacts work before driving into mud.

Keep the truck's skeletal mesh on the pawn's main vehicle mesh. Add recovery anchors and hardware mounts in the vehicle Blueprint. Example-project HUD and garage controls are supplied by its gameplay classes.
