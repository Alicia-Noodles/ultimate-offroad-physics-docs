# Recover a truck from a chosen shackle

1. Park within cable reach of a rated anchor or another vehicle. While detached, press **[** or **D-pad left** to cycle the current winch's vehicle-side attachment. The Trail4 and Heavy6 include left and right front shackles.
2. Press **F12**. Check the displayed origin, then pick the external endpoint from the markers. Alternatively, use **U** to cycle candidates and **J** to connect.
3. Hold **I** to reel in or **O** to pay out. Watch the cable as tension builds. For an angled pull, try the other shackle on a second attempt and compare how the truck turns.
4. Press **J** to detach before changing the source. **Shift+J** switches between installed winches. A truck can keep a trailer hitched while winching to a separate anchor.

## Add another point in Blueprint

Add an **Offroad Recovery Anchor Component** at the hardware socket or as a child of its bumper. Add `WinchSource` under **Component Tags**, enable **Allow Winch**, and set a display name, rated tension and approach angle. Disable rigid towing for a cable-only shackle. Start Play and cycle to the new point. The host validates the component and the target before it applies cable force.
