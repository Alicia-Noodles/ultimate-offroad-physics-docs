# FOffroadWaterEffects

Blueprint-editable controls on the vehicle or trailer feedback Data Asset.

| Property | Description | Default |
| --- | --- | --- |
| MinimumSpeedMps | Minimum water-relative speed for visible wake | 0.15 m/s |
| WakeStrength | Overall crest and wake strength | 1 |
| WakeLengthCm | Wake length at low speed | 480 cm |
| WakeWidthScale | Width relative to hull | 1 |
| BowCrestHeightCm | Bow crest height | 38 cm |
| BowSprayImmersion | Minimum chassis immersion for bow spray | 0.08 |
| SprayStrength | Airborne spray multiplier | 1 |
| TireShedSeconds | Wet tire shedding time after exit | 0.48 s |
| FoamLifetimeSeconds | Lifetime of shed foam patches | 1.65 s |
| FoamIntervalSeconds | Interval between foam patches | 0.16 s |
| FoamRadiusCm | Initial patch radius | 48 cm |
| FoamStrength | Foam density multiplier | 1 |

See [water effects setup](../examples/river.md).
