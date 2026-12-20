# Recover a truck from a chosen shackle

1. Park within cable reach of a rated anchor or another vehicle. While detached, press **F12**, **J**, or click the controller left stick. Select the dot at the shackle you want to pull from.
2. Select a highlighted point on the tree, trailer or other vehicle. The second selection connects the cable.
3. Hold **I** to reel in or **O** to pay out. Watch the cable as tension builds. For an angled pull, try the other shackle on a second attempt and compare how the truck turns.
4. Press **J** to detach before changing the source. Reopen the picker and select the other mount. A truck can keep a trailer hitched while winching to a separate anchor.

## Add another point in Blueprint

Add an **Offroad Recovery Anchor Component** at the hardware socket or as a child of its bumper. Add `WinchSource` under **Component Tags**, enable **Allow Winch**, and set a display name, rated tension and approach angle. Disable rigid towing for a cable-only shackle. Start Play and select the new point on the truck. The host validates the component and the target before it applies cable force.
