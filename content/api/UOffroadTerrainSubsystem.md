# UOffroadTerrainSubsystem

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadDeformableTerrain.h`

Inherits from · UWorldSubsystem

World service for registering soil regions and resolving vehicle-ground interaction.

## Functions

### BindVehicle

Associates the component with the vehicle movement instance it will configure or observe.

```cpp
void BindVehicle(UOffroadMovementComponent* Movement)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Movement` | [UOffroadMovementComponent](UOffroadMovementComponent.md) * | Vehicle simulation component to bind. |

Offroad|Terrain · BlueprintCallable
