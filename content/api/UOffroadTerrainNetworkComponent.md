# UOffroadTerrainNetworkComponent

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadTerrainNetworkComponent.h`

Inherits from · UActorComponent

Attach to the PlayerController. Unreal routes this component only to its owning connection.

Worked example · [Test shared soil in co-op](../examples/coop.md)

## Functions

### GetTerrainPayloadBytes

Reads the terrain stream's payload byte counter.

```cpp
int64 GetTerrainPayloadBytes() const
```

Offroad|Networking · BlueprintPure

### GetMaxAppliedRutMillimetres

Reports the maximum rut depth applied by the terrain stream in millimetres.

```cpp
int32 GetMaxAppliedRutMillimetres() const
```

Offroad|Networking · BlueprintPure

### ClientApplyTerrain

Receives a sequenced terrain revision payload for a region and tile on the client.

```cpp
void ClientApplyTerrain(uint32 Sequence,FName Region,uint32 Fingerprint,uint32 Epoch,bool bEpochOnly,FIntPoint Key, const TArray<uint8>& Bytes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Sequence` | uint32 | Sequence number identifying the terrain network update. |
| `Region` | FName | Identifier of the terrain region being synchronized. |
| `Fingerprint` | uint32 | Region configuration identifier used to check compatibility. |
| `Epoch` | uint32 | Terrain reset generation to which this update belongs. |
| `bEpochOnly` | bool | Whether this message communicates only the reset generation. |
| `Key` | FIntPoint | Coordinates of the terrain tile in its region. |
| `Bytes` | const  TArray &lt;uint8&gt;& | Encoded terrain tile data for this update. |

Client · Reliable

### ServerConfirmTerrain

Acknowledges a streamed terrain update and reports whether the client applied it.

```cpp
void ServerConfirmTerrain(uint32 Sequence,bool bApplied)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Sequence` | uint32 | Sequence number identifying the terrain network update. |
| `bApplied` | bool | Whether the client accepted and applied the terrain update. |

Server · Reliable
