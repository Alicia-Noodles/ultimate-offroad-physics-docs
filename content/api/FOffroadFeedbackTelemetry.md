# FOffroadFeedbackTelemetry

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadVehicleFeedbackComponent.h`

Readings from the local audio and effects presentation system.

**Referenced by** [UOffroadVehicleFeedbackComponent](UOffroadVehicleFeedbackComponent.md)

## Properties

### SmoothedRpm

Filtered engine speed used to drive audio pitch and blending.

**Type** · float

**Header initializer** · `0`

Feedback · BlueprintReadOnly

### EngineLoad

Normalized engine load used by vehicle feedback.

**Type** · float

**Header initializer** · `0`

Feedback · BlueprintReadOnly

### WheelSlip

Current tire slip input used for surface effects.

**Type** · float

**Header initializer** · `0`

Feedback · BlueprintReadOnly

### WinchLoad

Current cable load input used by winch feedback.

**Type** · float

**Header initializer** · `0`

Feedback · BlueprintReadOnly

### CameraOffsetCm

Current camera displacement from vehicle feedback in centimetres.

**Type** · float

**Header initializer** · `0`

Feedback · BlueprintReadOnly

### ActiveVoices

Number of audio voices currently active.

**Type** · int32

**Header initializer** · `0`

Feedback · BlueprintReadOnly

### ActiveParticleSources

Number of active particle effect sources.

**Type** · int32

**Header initializer** · `0`

Feedback · BlueprintReadOnly

### EventsPlayed

Driving feedback events played by this component.

**Type** · int32

**Header initializer** · `0`

Feedback · BlueprintReadOnly
