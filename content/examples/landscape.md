# Native Landscape setup

1. In Tools > Ultimate Off-Road Tools > Showcase Setup, apply DX12 and Shader Model 6 and Native Landscape deformation. This sets Nanite tessellation and the UE 5.8.2 shader binding workaround. Restart the editor.
2. Select the Landscape or one of its streaming proxies. Open Tools > Ultimate Off-Road Tools > Set Up Selected Landscape. The Terrain Setup page also has a native setup button.
3. Choose sparse tile edge size (16 to 64 cells) and spacing (0.05 to 1 metre). Start with 64 and 0.25 m for a small test. Finer grids increase paint memory and texture size quadratically. Setup fits spacing to X and rounds Y coverage up. Use a spacing that divides both component dimensions for exact border alignment.
4. Run setup, wait for shader compilation and Unreal's Nanite build, and Save All including external actors and the generated material assets. Review the result before committing. Setup loads Landscape proxies and soil actors during editing, so large worlds need enough RAM for that operation.
5. Use Off-Road Soil Paint on loaded cells. Paint type, depth, strength and wetness. Save All, then drive with a vehicle bound to the plugin terrain provider. Wheel load produces ruts. Sculpt with Unreal's Landscape tools and rebuild Nanite after geometry changes.

## What gets created

The original material stays untouched. Copies under /Game/Offroad/Landscape retain the original shading graph and local instance chain. OffroadHeight and OffroadMapping feed signed centimetres into Nanite displacement. Subsequent edits to the original parent do not automatically propagate to the copy. Material functions remain shared. Soil paint controls physics. No replacement surface, authored terrain actor, material bake or saved Landscape heights are created.

Each Landscape component has a non-rendering controller in Landscape Soil. It references the native proxy and component and uses the proxy's runtime grid and spatial loading flag. The controller reads collision heights when registered. In play, unloaded regions can restore deformed cells from the session cache. Its 64 MiB retention threshold uses the existing disk spill mechanism. This is separate from persistent saves. Native rigid body collision remains at the original surface. Wheels and underbody probes use soil offsets.

## Saving ruts on a streaming Landscape

Enable **Persist on Streaming** on the Landscape Soil controllers to load saved ruts when their cells register and save changed ruts when the cells unload or the world ends normally. Enable it for each controller whose deformation should persist. The setting defaults off for maps that reset on play. The host owns the files in co-op. Blueprint can also call **Save Deformation** and **Load Deformation** on registered controllers. The session cache keeps its separate role during traversal.

## Limits

Positive, world-aligned transforms only. Component width and length must each be 1 to 500 m with up to 4096 texels per edge and 4096 sparse tiles. Rotated and mirrored Landscapes are rejected. Existing setups are protected against duplicate creation. Adding, deleting, resizing or moving components after setup is not automatically reconciled. Avoid pre-existing parameters named OffroadHeight or OffroadMapping. Verify custom Nanite overrides, holes, special LOD materials and shader permutations separately. SwitchbackReach uses 64 component controllers, 5 cm contact spacing and its custom wet shading. See SwitchbackNativeLandscape.md.


See [Install](../install.md) for the automatic renderer setup.