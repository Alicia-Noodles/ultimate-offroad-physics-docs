# Troubleshooting

| Symptom | First check |
| --- | --- |
| The new project has physics components but no garage or HUD | Open the supplied example project for its Blueprint UI. In a customer project, bind the generated pawn's movement and recovery components. |
| Paint is invisible in the editor | Select the converted terrain, choose a viewport overlay and check its opacity. The paint channel and displayed overlay are separate controls. |
| Paint changed but the road has no ruts yet | Save and build the edited tiles. Drive loaded wheels over the strip in Play and inspect physical sinkage. |
| A trailer looks close but won't attach | Read the pickup guide. Check socket gap, height, angle, compatible hitch type and whether the trailer is already occupied. |
| The wrong end of the cable moves | Select the truck-side origin before attaching. F12 chooses the external target; Shift+J changes installed winches. |
| River looks correct but the truck sees dry ground | Check the assigned Water Body, provider footprint or Follow River Channel setting and restart Play after changing the spline. |
| A garage change is rejected | Stop in neutral, release throttle, disconnect recovery equipment and read the returned validation error. |
| A tree never appears in the picker | Check the loaded cell, foliage rule, size/spacing limits, collision warnings and cable range. |
