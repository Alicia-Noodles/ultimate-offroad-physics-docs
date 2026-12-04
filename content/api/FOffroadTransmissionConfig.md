# FOffroadTransmissionConfig

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadVehicleConfig.h`

Defines available gear ratios, final drive and automatic shifting behavior.

**Referenced by** [UOffroadModification](UOffroadModification.md), [UOffroadVehicleConfig](UOffroadVehicleConfig.md)

## Properties

### bAutomatic

Start with automatic gear selection enabled.

**Type** · bool

**Header initializer** · `true`

Transmission · EditAnywhere · BlueprintReadWrite

### ForwardRatios

Reduction ratios in ascending forward gear order.

**Type** · TArray &lt;float&gt;

**Header initializer** · `{3.8f,2.3f,1.5f,1.f,0.8f}`

Transmission · EditAnywhere · BlueprintReadWrite

### ReverseRatios

Reduction ratios available when reversing.

**Type** · TArray &lt;float&gt;

**Header initializer** · `{3.5f}`

Transmission · EditAnywhere · BlueprintReadWrite

### FinalDrive

Final reduction between gearbox output and driven wheels.

**Type** · float

**Header initializer** · `4.1f`

Transmission · EditAnywhere · BlueprintReadWrite

### ShiftUpRPM

Engine speed that triggers an automatic upshift.

**Type** · float

**Header initializer** · `4200`

Transmission · EditAnywhere · BlueprintReadWrite

### ShiftDownRPM

Engine speed that triggers an automatic downshift.

**Type** · float

**Header initializer** · `1600`

Transmission · EditAnywhere · BlueprintReadWrite

### ShiftSeconds

Time in seconds required to complete a shift.

**Type** · float

**Header initializer** · `0.3f`

Transmission · EditAnywhere · BlueprintReadWrite

### Efficiency

Fraction of torque transmitted through the gearbox.

**Type** · float

**Header initializer** · `0.92f`

Transmission · EditAnywhere · BlueprintReadWrite
