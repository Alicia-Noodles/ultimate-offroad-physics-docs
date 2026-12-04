# Customize a truck in the garage

In SwitchbackReach, stop, release throttle, shift to neutral and detach active recovery equipment. Press **F6**. Select a compatible part in the truck's slot and apply it. Return to driving, reopen the garage and confirm the selection.

## Example: compare a suspension lift

Make one run over a firm obstacle with the stock suspension. In the garage, fit a compatible suspension upgrade and repeat the run. Compare ride height and underbody clearance. A tire change also affects rolling radius, so keep the same wheels for this comparison.

## Create a part

1. In the **Offroad Vehicle Definition**, create a slot for the mounting position. Select the category and restrict it to a named axle or wheel when appropriate.
2. Add an **Offroad Modification** to the catalog. Set its allowed slot, requirements, conflicts and any mesh or physics settings. A bumper visual can use a tagged mesh component. A functional snorkel needs the fording profile's intake location.
3. In Blueprint, query **Compatible Parts**, call **Install** or **Apply Loadout**, and display the returned error if validation fails. Use **Set Pressure** for inflation changes.
4. Save a named loadout and load it on the same vehicle definition. Loadout saves and terrain-rut saves use separate slots.
