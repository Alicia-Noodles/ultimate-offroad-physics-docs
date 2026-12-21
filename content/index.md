# Ultimate Off-Road Physics

Drive a Trail4 through a muddy crossing, use a bumper shackle to pull a second truck free, or hitch a loaded semi to the Heavy6. **SwitchbackReach** is the playable showcase included in the plugin for Unreal Engine 5.8.2 on Windows x64.

![Trail4 outside the SwitchbackReach garage with its manual shift gate open](assets/switchback.png)

## Play the showcase

### Configure the project in Unreal Editor

1. Enable **Ultimate Off-Road Physics** in **Edit → Plugins** and restart when prompted.
2. With Play stopped, open **Tools → Ultimate Off-Road Tools → Showcase Setup**. You can also click **Check Showcase Setup** on the Ultimate Off-Road Tools dashboard.
3. In a project dedicated to the showcase, click **Set Up Showcase Automatically**. It configures Enhanced Input, Common UI and Windows input glyphs, physics substepping, SwitchbackReach packaging and startup maps, and the showcase co-op Game Instance. Use **Apply Selected** in an existing game to keep your own startup maps, Game Instance or viewport client. Automatic setup also enables DX12 / SM6, Nanite tessellation and Unreal Shallow Water. These settings can trigger shader compilation.
4. Review the proposed changes, confirm, and restart Unreal Editor. The tool saves copies of the original config files under `Saved/OffroadShowcaseSetup/`. To undo changes, close Unreal Editor and restore the backed-up files to the project's `Config/` folder.
5. Enable **Show Plugin Content** in the Content Browser, open **Ultimate Off-Road Physics Content → Maps → SwitchbackReach**, and press **Play**.

Use these steps when opening the showcase in Unreal Editor. The standalone Windows demo already has its project settings and can be launched directly after extraction.

Start with [your first drive](examples/first-drive.md). Then [pick up a trailer](examples/trailer.md), [choose a winch point](examples/winch.md), or [host a cooperative session](examples/coop.md). The [controls reference](reference/controls.md) covers the shared driving HUD on both trucks.

## Build in your own project

[Generate a truck from your mesh](authoring/vehicle.md), [set up an existing native Landscape and paint a muddy road](examples/landscape.md), and [connect an Epic Water river](examples/river.md). The plugin includes the trucks, showcase map, garage, shared driving HUD, simulation components and editor tools.

## Plugin API reference

[Browse classes, structs, enums and delegates](api/index.md). Look up a setting by its C++ name to find its type, purpose and declared default, or open a component to see its Blueprint functions, parameters and events.

## Release status

[Read the current release notes and measured verification scope](release-notes.md).
