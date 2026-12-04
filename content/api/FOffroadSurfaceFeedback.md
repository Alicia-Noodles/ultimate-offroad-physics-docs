# FOffroadSurfaceFeedback

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadFeedbackProfile.h`

Configures presentation effects for tire contact with a surface.

**Referenced by** [UOffroadFeedbackProfile](UOffroadFeedbackProfile.md)

## Properties

### RollingLoop

Loop for tire rolling contact with this surface.

**Type** · TObjectPtr &lt; USoundBase &gt;

Audio · EditAnywhere · BlueprintReadWrite

### SlipLoop

Loop for tire scrubbing and sliding on this surface.

**Type** · TObjectPtr &lt; USoundBase &gt;

Audio · EditAnywhere · BlueprintReadWrite

### Particles

Particle system spawned at the contact patch.

**Type** · TObjectPtr &lt; UNiagaraSystem &gt;

FX · EditAnywhere · BlueprintReadWrite

### ParticleColor

Tint applied to the contact particles.

**Type** · FLinearColor

**Header initializer** · `FLinearColor(.36f,.26f,.16f)`

FX · EditAnywhere · BlueprintReadWrite

### ParticleRateScale

Multiplier on particles emitted at this surface.

**Type** · float

**Header initializer** · `1`

FX · EditAnywhere · BlueprintReadWrite

### bLoose

Treat this surface as loose material for contact feedback.

**Type** · bool

**Header initializer** · `false`

FX · EditAnywhere · BlueprintReadWrite
