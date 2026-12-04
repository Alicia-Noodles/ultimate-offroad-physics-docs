# FOffroadConverterPoint

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadPowertrain.h`

Sample on the torque converter characteristic curve.

**Referenced by** [FOffroadPowertrainConfig](FOffroadPowertrainConfig.md)

## Properties

### SpeedRatio

Turbine speed divided by pump speed at this curve point.

**Type** · float

**Header initializer** · `0`

Converter · EditAnywhere · BlueprintReadWrite

### PumpLoad

Relative pump torque absorbed at this speed ratio.

**Type** · float

**Header initializer** · `1`

Converter · EditAnywhere · BlueprintReadWrite

### TorqueMultiplier

Ratio of turbine output torque to pump input torque at this point.

**Type** · float

**Header initializer** · `2`

Converter · EditAnywhere · BlueprintReadWrite
