# Troubleshooting

| Symptom | First check |
| --- | --- |
| The new project has physics components but no garage or HUD | Open SwitchbackReach from plugin content or use the supplied showcase Game Mode and HUD in your own level. Check the CommonGameViewportClient setting. |
| Paint is invisible in the editor | Select the native Landscape soil controller, choose a viewport overlay and check its opacity. The paint channel and displayed overlay are separate controls. |
| Paint changed but the road has no ruts yet | Save the soil paint and verify Nanite tessellation and the displacement material are enabled. Drive loaded wheels over the strip in Play and inspect physical sinkage. |
| A trailer looks close but won't attach | Read the pickup guide. Check socket gap, height, angle, compatible hitch type and whether the trailer is already occupied. |
| The wrong end of the cable moves | Select the truck-side origin before attaching. Open the picker with F12 and choose the truck mount first, then the target. |
| River looks correct but the truck sees dry ground | Check the assigned Water Body, provider footprint or Follow River Channel setting and restart Play after changing the spline. |
| A garage change is rejected | Stop in neutral, release throttle, disconnect recovery equipment and read the returned validation error. |
| A tree never appears in the picker | Check the loaded cell, foliage rule, size/spacing limits, collision warnings and cable range. |
