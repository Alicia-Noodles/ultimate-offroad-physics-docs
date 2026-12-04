# FOffroadAxleDifferentialChanged

**Delegate** · UltimateOffroadPhysics  
Header: `Public/OffroadMovementComponent.h`

**Referenced by** [UOffroadMovementComponent](UOffroadMovementComponent.md)

## Callback signature

```cpp
FOffroadAxleDifferentialChanged(int32 AxleIndex, EOffroadDifferential PreviousType, EOffroadDifferential CurrentType)
```

| Callback parameter | Type | Meaning |
| --- | --- | --- |
| `AxleIndex` | int32 | Zero-based axle position in the configured vehicle layout. |
| `PreviousType` | [EOffroadDifferential](EOffroadDifferential.md) | Differential type previously selected for AxleIndex. |
| `CurrentType` | [EOffroadDifferential](EOffroadDifferential.md) | Differential type now selected for AxleIndex. |
