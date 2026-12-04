# Paint a muddy road on an existing Landscape

1. Open your map and load the World Partition cells that cover the road. Select the source **Landscape** in the Outliner. Open **Tools → Ultimate Off-Road Tools → Set Up Selected Landscape**.
2. Choose **Grid Cells per tile** and **Spacing M**. The preview reports tile count, sample count and fitted spacing. Smaller spacing describes finer physical relief and increases the number of samples. Try a short road before converting a large region.
3. Click **Generate Deformable Terrain**. The tool fits the grid to the existing component boundaries. Mesh-compatible materials can be reused; Landscape-specific shading can be baked per proxy. Animated shading and Nanite displacement are outside that bake.
4. Open **Off-Road Soil Paint**. Choose **Paint soil type → Mud**, then drag along a strip wide enough for both axles. Use the **Soil type** overlay to follow the strip over loaded tile boundaries. Switch to **Depth**, **Strength** or **Wetness** to inspect each channel separately. Shift-drag restores the authored value for the selected channel.
5. Save the edited assets and map. **Build dirty tiles** and **Validate terrain and seams** in the terrain workbench. Drive through the strip and compare it with an adjacent firm strip. Painting sets soil properties; wheel loads and slip create the ruts during Play.

To sculpt again, choose **Edit Source Landscape**. After editing, choose **Regenerate Off-Road Terrain from Landscape**. **Show Off-Road Terrain** switches back to the generated preview.
