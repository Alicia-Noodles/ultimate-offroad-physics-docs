# FOffroadDriveModeChanged

**Delegate** · UltimateOffroadPhysics  
Header: `Public/OffroadMovementComponent.h`

**Referenced by** [UOffroadMovementComponent](UOffroadMovementComponent.md)

## Callback signature

```cpp
FOffroadDriveModeChanged(EOffroadDriveMode PreviousMode, EOffroadDriveMode CurrentMode)
```

| Callback parameter | Type | Meaning |
| --- | --- | --- |
| `PreviousMode` | [EOffroadDriveMode](EOffroadDriveMode.md) | Drive mode before the change. |
| `CurrentMode` | [EOffroadDriveMode](EOffroadDriveMode.md) | Newly selected drive mode. |
