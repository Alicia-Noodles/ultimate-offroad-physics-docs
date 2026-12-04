# FOffroadWinchParameters

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadRecoveryConfig.h`

Physical limits and operating characteristics of a winch and its cable.

**Referenced by** [UOffroadWinchComponent](UOffroadWinchComponent.md), [UOffroadWinchConfig](UOffroadWinchConfig.md)

## Properties

### MinLengthM

Shortest cable length the drum can reel to in metres.

**Type** · float

**Header initializer** · `.5f`

Cable · EditAnywhere · BlueprintReadWrite

### MaxLengthM

Maximum deployable cable length in metres.

**Type** · float

**Header initializer** · `35`

Cable · EditAnywhere · BlueprintReadWrite

### DiameterM

Cable diameter used by the winch model in metres.

**Type** · float

**Header initializer** · `.014f`

Cable · EditAnywhere · BlueprintReadWrite

### NominalPullN

Rated pulling force of the winch in newtons.

**Type** · float

**Header initializer** · `35000`

Motor · EditAnywhere · BlueprintReadWrite

### MaxTensionN

Maximum sustainable working tension in newtons.

**Type** · float

**Header initializer** · `50000`

Cable · EditAnywhere · BlueprintReadWrite

### BreakTensionN

Tension that causes the cable to break in newtons.

**Type** · float

**Header initializer** · `65000`

Cable · EditAnywhere · BlueprintReadWrite

### DrumSpeedMps

Cable winding speed at the drum in metres per second.

**Type** · float

**Header initializer** · `.75f`

Motor · EditAnywhere · BlueprintReadWrite

### MotorPowerW

Power available to the winch motor in watts.

**Type** · float

**Header initializer** · `15000`

Motor · EditAnywhere · BlueprintReadWrite

### Efficiency

Fraction of motor power delivered to the cable.

**Type** · float

**Header initializer** · `.8f`

Motor · EditAnywhere · BlueprintReadWrite

### StiffnessNPerM

Elastic cable tension per metre of stretch.

**Type** · float

**Header initializer** · `120000`

Cable · EditAnywhere · BlueprintReadWrite

### DampingNsPerM

Damping force per metre per second of cable extension.

**Type** · float

**Header initializer** · `9000`

Cable · EditAnywhere · BlueprintReadWrite

### IncludedMassKg

Included in configured vehicle/trailer empty mass; not an extra gravity force.

**Type** · float

**Header initializer** · `45`

Mass · EditAnywhere · BlueprintReadWrite

### VisualSagM

Visual sag allowance for slack cable in metres.

**Type** · float

**Header initializer** · `.1f`

Visual · EditAnywhere · BlueprintReadWrite

### VisualSegments

Number of segments used to display the cable.

**Type** · int32

**Header initializer** · `12`

Visual · EditAnywhere · BlueprintReadWrite
