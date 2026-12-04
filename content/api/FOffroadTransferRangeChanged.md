# FOffroadTransferRangeChanged

**Delegate** · UltimateOffroadPhysics  
Header: `Public/OffroadMovementComponent.h`

**Referenced by** [UOffroadMovementComponent](UOffroadMovementComponent.md)

## Callback signature

```cpp
FOffroadTransferRangeChanged(EOffroadTransferRange PreviousRange, EOffroadTransferRange CurrentRange)
```

| Callback parameter | Type | Meaning |
| --- | --- | --- |
| `PreviousRange` | [EOffroadTransferRange](EOffroadTransferRange.md) | Transfer-case range before the shift. |
| `CurrentRange` | [EOffroadTransferRange](EOffroadTransferRange.md) | Transfer-case range after the shift. |
