# FOffroadCameraFeedbackSettings

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadFeedbackProfile.h`

Parameters for translating vehicle movement into camera feedback.

**Referenced by** [UOffroadFeedbackProfile](UOffroadFeedbackProfile.md)

## Properties

### SmoothingSeconds

Time used to smooth camera response in seconds.

**Type** · float

**Header initializer** · `.22f`

Camera · EditAnywhere · BlueprintReadWrite

### MaxOffsetCm

Maximum camera translation due to vehicle motion in centimetres.

**Type** · float

**Header initializer** · `4`

Camera · EditAnywhere · BlueprintReadWrite

### MaxPitchDegrees

Maximum camera pitch response in degrees.

**Type** · float

**Header initializer** · `.85f`

Camera · EditAnywhere · BlueprintReadWrite

### VibrationGain

Multiplier applied to controller vibration.

**Type** · float

**Header initializer** · `.4f`

Camera · EditAnywhere · BlueprintReadWrite
