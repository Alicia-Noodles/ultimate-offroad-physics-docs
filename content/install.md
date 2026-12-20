# Install the plugin

Install for **Unreal Engine 5.8.2 on Windows x64**. In Fab, install the plugin to that engine version. For a manually supplied archive, place the `UltimateOffroadPhysics` folder under your project's `Plugins` directory. In **Edit → Plugins**, enable **Ultimate Off-Road Physics**, then restart Unreal.

The plugin declares Chaos Vehicles, Enhanced Input, Common UI, MetaSounds, Niagara, Procedural Mesh Component, Water and Water Advanced. These dependencies are included with Unreal Engine.

Enable **Show Plugin Content** in the Content Browser and open **Ultimate Off-Road Physics Content → Maps → SwitchbackReach**. The map supplies the showcase Game Mode, both trucks, trailers, garage and HUD.

## Host project settings

Run **Tools → Ultimate Off-Road Tools → Showcase Setup** for automatic configuration. Select DX12 / SM6, Native Landscape deformation, and Unreal Shallow Water waves when integrating those features into other projects. Restart after applying. See [the complete setup](index.md#configure-the-project-in-unreal-editor).

| Setting | Value |
| --- | --- |
| Engine → Input → Default Player Input Class | EnhancedPlayerInput |
| Engine → Input → Default Input Component Class | EnhancedInputComponent |
| Engine → General Settings → Game Viewport Client Class | CommonGameViewportClient for the showcase UI |
| Engine → Physics → Substepping | Enabled in the showcase host, with a max substep of 0.008333333 seconds and up to 8 substeps |

## Package and customize

Add `/UltimateOffroadPhysics/Maps/SwitchbackReach` to the maps to cook. Set it as the Game Default Map if you want it to open at startup. To use the [listen-host launcher](examples/coop.md), select **OffroadGameInstance** under **Maps & Modes → Game Instance Class**. Use your packaged project's executable for the launch arguments.

Edit **Input → IMC_OffroadDriving** to change the shared gameplay mappings. To create a truck variant, make a child of **Blueprints → BP_OffroadVehicle** and assign its vehicle definition, mesh, wheel and recovery components. The [vehicle authoring example](authoring/vehicle.md) covers creating a truck from your own mesh.
