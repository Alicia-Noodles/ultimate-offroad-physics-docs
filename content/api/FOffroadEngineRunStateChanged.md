# FOffroadEngineRunStateChanged

**Delegate** · UltimateOffroadPhysics  
Header: `Public/OffroadMovementComponent.h`

**Referenced by** [UOffroadMovementComponent](UOffroadMovementComponent.md)

## Callback signature

```cpp
FOffroadEngineRunStateChanged(EOffroadEngineRunState PreviousState, EOffroadEngineRunState CurrentState)
```

| Callback parameter | Type | Meaning |
| --- | --- | --- |
| `PreviousState` | [EOffroadEngineRunState](EOffroadEngineRunState.md) | Engine run state before the transition. |
| `CurrentState` | [EOffroadEngineRunState](EOffroadEngineRunState.md) | Engine run state after the transition. |
