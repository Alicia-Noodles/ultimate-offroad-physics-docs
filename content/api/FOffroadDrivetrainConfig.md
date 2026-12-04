# FOffroadDrivetrainConfig

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadVehicleConfig.h`

Configures how the driveline distributes engine output across axles.

**Referenced by** [UOffroadModification](UOffroadModification.md), [UOffroadVehicleConfig](UOffroadVehicleConfig.md)

## Properties

### DefaultMode

Drive mode selected when the drivetrain initializes.

**Type** · [EOffroadDriveMode](EOffroadDriveMode.md)

**Header initializer** · `EOffroadDriveMode::AllWheelDrive`

Drivetrain · EditAnywhere · BlueprintReadWrite

### HighRatio

Transfer-case reduction in high range.

**Type** · float

**Header initializer** · `1`

Drivetrain · EditAnywhere · BlueprintReadWrite

### LowRatio

Transfer-case reduction in low range.

**Type** · float

**Header initializer** · `2.7f`

Drivetrain · EditAnywhere · BlueprintReadWrite

### bLockCenterInFourWD

Engage centre locking when four-wheel drive is selected.

**Type** · bool

**Header initializer** · `true`

Drivetrain · EditAnywhere · BlueprintReadWrite

### AllowedModeMask

Set of selectable drive modes for this vehicle.

**Type** · int32

**Header initializer** · `7`

Drivetrain · EditAnywhere · BlueprintReadWrite

ClampMin `1` · ClampMax `7`

### DifferentialEngagementSpeedCmps

Maximum vehicle speed for differential engagement in centimetres per second.

**Type** · float

**Header initializer** · `100.f`

Drivetrain · EditAnywhere · BlueprintReadWrite
