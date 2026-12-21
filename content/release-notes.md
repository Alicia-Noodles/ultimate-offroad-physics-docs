# Release notes — 0.5.0 (December 21, 2026)

Target: Unreal Engine 5.8, Windows x64. Validated with UE 5.8.2, CL 56702186.

## What's included

- Native Landscape integration with Nanite material displacement and sparse tiled soil heights. The existing Landscape remains the rendering and collision owner. The non-rendering soil controllers supply the deformed contact heights for vehicle wheels and underbody probes.
- Soil type, depth, strength, wetness, rolling tread impressions, displaced soil ridges and sinkage. See NativeLandscapeSetup.md for setup and persistence.
- Water resistance, buoyancy, river currents, wheel spray, bow crests, side wakes and foam. Tune the water feedback profiles and material instances. See WaterInteraction.md.
- Cooperative ownership handoff at persistent disagreement or close vehicle contact, with smoothed owner presentation. Changing vehicle upgrades preserves the pre-change linear and angular velocity.

## Verification scope

The original 18 failed historical regressions each passed a subsequent focused or restored run using the existing tolerances. All 114 registered tests have passed individually across recorded runs. A fresh uninterrupted final full suite remains open. The isolated historical regression maps and content are developer fixtures and are not included in the distribution.

The measured 1080p solo drive and winch route on a Ryzen 9 5900HX / Radeon RX 6800M / 32 GiB system averaged 73.1 FPS (13.689 ms mean, 15.382 ms p95). Separate 30-minute solo and loaded towing yard tests at 720p passed, averaging 54.4 and 58.6 FPS. These are route- and hardware-specific observations.

The rendered impairment fixture at nominal 100 ms RTT with 5% loss and jitter improved active remote owner/host p95 disagreement from 10.35/10.60 m to 13.38/52.45 cm, with one correction authority transition per active remote. A separate headless three-second outage test restored six tiles and 16 mm of rut depth. The rendered two-player loaded recovery retained 1,000 kg cargo and verified cable tension and release on both peers. Four-driver continuous endurance remains unqualified, as does independent-machine performance. Listen-host co-op is the supported architecture. A rated fifth-wheel overload on a steep west-bank staging scenario remains under investigation.

Native World Partition traversal, restore after unload, save/restart and late joining passed on the separate validation fixture. Ordinary rigid bodies contact the original Landscape height. The native setup has positive, world-aligned transform and component size limits. Project setup requires DX12/SM6 and Nanite tessellation. UE 5.8.2 uses the included shader binding workaround.

Use Showcase Setup before opening SwitchbackReach in a new host project. The standalone demo ships with the necessary settings. For usage, see StartHere.txt.
