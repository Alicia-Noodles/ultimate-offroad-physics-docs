# Plugin API reference

Browse the types declared by Ultimate Offroad Physics and its integrated Epic Water adapter. Each entry lists its module and header. Property descriptions come from the plugin declarations. A header initializer is the starting value in C++; constructors, Data Assets and Blueprint overrides can supply a different value in game.

## Common entry points

- [Vehicle movement, controls and telemetry](UOffroadMovementComponent.md)
- [Vehicle physics configuration](UOffroadVehicleConfig.md)
- [Winch attachments and cable control](UOffroadWinchComponent.md)
- [Hitch alignment and pickup](UOffroadHitchComponent.md)

## OffroadEnvironmentEditor

### Classes

- [UKiteConceptCommandlet](UKiteConceptCommandlet.md)
- [USwitchbackReachCommandlet](USwitchbackReachCommandlet.md)

## OffroadWildernessArt

### Classes

- [UOffroadLookCommandlet](UOffroadLookCommandlet.md)

## UltimateOffroadPhysics

### Classes

- [AOffroadAuthoredTerrain](AOffroadAuthoredTerrain.md)
- [AOffroadAuthoredVehicle](AOffroadAuthoredVehicle.md)
- [AOffroadConceptGameMode](AOffroadConceptGameMode.md)
- [AOffroadConceptTour](AOffroadConceptTour.md)
- [AOffroadDeformableRegion](AOffroadDeformableRegion.md)
- [AOffroadLandscapeGround](AOffroadLandscapeGround.md)
- [AOffroadRecoveryAnchorActor](AOffroadRecoveryAnchorActor.md)
- [AOffroadRecoveryStation](AOffroadRecoveryStation.md)
- [AOffroadTerrainFoundation](AOffroadTerrainFoundation.md)
- [AOffroadTrailerBase](AOffroadTrailerBase.md)
- [AOffroadWaterSplineProvider](AOffroadWaterSplineProvider.md)
- [AOffroadWaterTestDirector](AOffroadWaterTestDirector.md)
- [AOffroadWaterVolume](AOffroadWaterVolume.md)
- [UOffroadCargoComponent](UOffroadCargoComponent.md)
- [UOffroadChassisGroundComponent](UOffroadChassisGroundComponent.md)
- [UOffroadCustomizationComponent](UOffroadCustomizationComponent.md)
- [UOffroadFeedbackProfile](UOffroadFeedbackProfile.md)
- [UOffroadFoliageAnchor](UOffroadFoliageAnchor.md)
- [UOffroadGroundCoverSettings](UOffroadGroundCoverSettings.md)
- [UOffroadGroundCoverSubsystem](UOffroadGroundCoverSubsystem.md)
- [UOffroadHitchComponent](UOffroadHitchComponent.md)
- [UOffroadHitchConfig](UOffroadHitchConfig.md)
- [UOffroadLandscapeGroundData](UOffroadLandscapeGroundData.md)
- [UOffroadLoadoutSave](UOffroadLoadoutSave.md)
- [UOffroadModification](UOffroadModification.md)
- [UOffroadMovementComponent](UOffroadMovementComponent.md)
- [UOffroadRecoveryAnchorComponent](UOffroadRecoveryAnchorComponent.md)
- [UOffroadRecoverySubsystem](UOffroadRecoverySubsystem.md)
- [UOffroadRecoveryTelemetryComponent](UOffroadRecoveryTelemetryComponent.md)
- [UOffroadSoilProfile](UOffroadSoilProfile.md)
- [UOffroadSteeringProfile](UOffroadSteeringProfile.md)
- [UOffroadSurfaceLibrary](UOffroadSurfaceLibrary.md)
- [UOffroadSurfaceProfile](UOffroadSurfaceProfile.md)
- [UOffroadTelemetryComponent](UOffroadTelemetryComponent.md)
- [UOffroadTerrainAsset](UOffroadTerrainAsset.md)
- [UOffroadTerrainNetworkComponent](UOffroadTerrainNetworkComponent.md)
- [UOffroadTerrainSubsystem](UOffroadTerrainSubsystem.md)
- [UOffroadTireProfile](UOffroadTireProfile.md)
- [UOffroadTrailerConfiguration](UOffroadTrailerConfiguration.md)
- [UOffroadTrailerCouplerComponent](UOffroadTrailerCouplerComponent.md)
- [UOffroadTrailerWheelSimulationComponent](UOffroadTrailerWheelSimulationComponent.md)
- [UOffroadVehicleConfig](UOffroadVehicleConfig.md)
- [UOffroadVehicleDefinition](UOffroadVehicleDefinition.md)
- [UOffroadVehicleFeedbackComponent](UOffroadVehicleFeedbackComponent.md)
- [UOffroadWaterProfile](UOffroadWaterProfile.md)
- [UOffroadWaterSubsystem](UOffroadWaterSubsystem.md)
- [UOffroadWheelVisualComponent](UOffroadWheelVisualComponent.md)
- [UOffroadWinchComponent](UOffroadWinchComponent.md)
- [UOffroadWinchConfig](UOffroadWinchConfig.md)

### Structs

- [FOffroadAxleConfig](FOffroadAxleConfig.md)
- [FOffroadAxleSuspension](FOffroadAxleSuspension.md)
- [FOffroadBakedGroundRegion](FOffroadBakedGroundRegion.md)
- [FOffroadCameraFeedbackSettings](FOffroadCameraFeedbackSettings.md)
- [FOffroadCargoItem](FOffroadCargoItem.md)
- [FOffroadConverterPoint](FOffroadConverterPoint.md)
- [FOffroadCoverRule](FOffroadCoverRule.md)
- [FOffroadDriverCalibration](FOffroadDriverCalibration.md)
- [FOffroadDrivetrainConfig](FOffroadDrivetrainConfig.md)
- [FOffroadEngineConfig](FOffroadEngineConfig.md)
- [FOffroadEngineSoundBand](FOffroadEngineSoundBand.md)
- [FOffroadFeedbackTelemetry](FOffroadFeedbackTelemetry.md)
- [FOffroadGroundHeightDetail](FOffroadGroundHeightDetail.md)
- [FOffroadGroundLayer](FOffroadGroundLayer.md)
- [FOffroadGroundPaint](FOffroadGroundPaint.md)
- [FOffroadHitchParameters](FOffroadHitchParameters.md)
- [FOffroadInstalledPart](FOffroadInstalledPart.md)
- [FOffroadLoadout](FOffroadLoadout.md)
- [FOffroadNamedLoadout](FOffroadNamedLoadout.md)
- [FOffroadPowertrainConfig](FOffroadPowertrainConfig.md)
- [FOffroadPowertrainTelemetry](FOffroadPowertrainTelemetry.md)
- [FOffroadReplicatedCable](FOffroadReplicatedCable.md)
- [FOffroadReplicatedTrailerSetup](FOffroadReplicatedTrailerSetup.md)
- [FOffroadSoilPaintSample](FOffroadSoilPaintSample.md)
- [FOffroadSoilParameters](FOffroadSoilParameters.md)
- [FOffroadSoilSurface](FOffroadSoilSurface.md)
- [FOffroadSoilTelemetry](FOffroadSoilTelemetry.md)
- [FOffroadSteeringAxle](FOffroadSteeringAxle.md)
- [FOffroadSteeringSettings](FOffroadSteeringSettings.md)
- [FOffroadSteeringTelemetry](FOffroadSteeringTelemetry.md)
- [FOffroadSurfaceBinding](FOffroadSurfaceBinding.md)
- [FOffroadSurfaceFeedback](FOffroadSurfaceFeedback.md)
- [FOffroadSurfaceParameters](FOffroadSurfaceParameters.md)
- [FOffroadSuspensionConfig](FOffroadSuspensionConfig.md)
- [FOffroadSuspensionTelemetry](FOffroadSuspensionTelemetry.md)
- [FOffroadTelemetryFrame](FOffroadTelemetryFrame.md)
- [FOffroadTireContact](FOffroadTireContact.md)
- [FOffroadTireParameters](FOffroadTireParameters.md)
- [FOffroadTransmissionConfig](FOffroadTransmissionConfig.md)
- [FOffroadTreadModifier](FOffroadTreadModifier.md)
- [FOffroadUnderbodyPatch](FOffroadUnderbodyPatch.md)
- [FOffroadUnderbodyRegion](FOffroadUnderbodyRegion.md)
- [FOffroadUnderbodyTelemetry](FOffroadUnderbodyTelemetry.md)
- [FOffroadUpgradeSlot](FOffroadUpgradeSlot.md)
- [FOffroadWaterContact](FOffroadWaterContact.md)
- [FOffroadWaterDisplacement](FOffroadWaterDisplacement.md)
- [FOffroadWaterRegion](FOffroadWaterRegion.md)
- [FOffroadWaterTelemetry](FOffroadWaterTelemetry.md)
- [FOffroadWheelConfig](FOffroadWheelConfig.md)
- [FOffroadWheelSteering](FOffroadWheelSteering.md)
- [FOffroadWheelTelemetry](FOffroadWheelTelemetry.md)
- [FOffroadWinchParameters](FOffroadWinchParameters.md)
- [FOffroadWinchTelemetry](FOffroadWinchTelemetry.md)

### Enums

- [EOffroadAnchorKind](EOffroadAnchorKind.md)
- [EOffroadCameraMode](EOffroadCameraMode.md)
- [EOffroadCoupling](EOffroadCoupling.md)
- [EOffroadCoverResponse](EOffroadCoverResponse.md)
- [EOffroadDifferential](EOffroadDifferential.md)
- [EOffroadDriveMode](EOffroadDriveMode.md)
- [EOffroadEngineRunState](EOffroadEngineRunState.md)
- [EOffroadFeedbackEvent](EOffroadFeedbackEvent.md)
- [EOffroadFeedbackQuality](EOffroadFeedbackQuality.md)
- [EOffroadGroundPaintChannel](EOffroadGroundPaintChannel.md)
- [EOffroadPaintedSoil](EOffroadPaintedSoil.md)
- [EOffroadPowertrainMode](EOffroadPowertrainMode.md)
- [EOffroadRecoveryScenario](EOffroadRecoveryScenario.md)
- [EOffroadSoilInteraction](EOffroadSoilInteraction.md)
- [EOffroadSteeringMode](EOffroadSteeringMode.md)
- [EOffroadSurfaceKind](EOffroadSurfaceKind.md)
- [EOffroadSuspensionType](EOffroadSuspensionType.md)
- [EOffroadTireVisualQuality](EOffroadTireVisualQuality.md)
- [EOffroadTransferRange](EOffroadTransferRange.md)
- [EOffroadTread](EOffroadTread.md)
- [EOffroadUnderbodyShape](EOffroadUnderbodyShape.md)
- [EOffroadUpgrade](EOffroadUpgrade.md)

### Delegate signatures

- [FOffroadAxleDifferentialChanged](FOffroadAxleDifferentialChanged.md)
- [FOffroadDriveModeChanged](FOffroadDriveModeChanged.md)
- [FOffroadEngineRunStateChanged](FOffroadEngineRunStateChanged.md)
- [FOffroadGearChanged](FOffroadGearChanged.md)
- [FOffroadRecoveryEvent](FOffroadRecoveryEvent.md)
- [FOffroadTelemetryEvent](FOffroadTelemetryEvent.md)
- [FOffroadTransferRangeChanged](FOffroadTransferRangeChanged.md)
- [FOffroadTransmissionModeChanged](FOffroadTransmissionModeChanged.md)

## UltimateOffroadPhysicsEditor

### Classes

- [AOffroadTerrainAuthoring](AOffroadTerrainAuthoring.md)
- [UOffroadDemoCommandlet](UOffroadDemoCommandlet.md)
- [UOffroadFoliageSettings](UOffroadFoliageSettings.md)
- [UOffroadPartitionTerrainBuilder](UOffroadPartitionTerrainBuilder.md)
- [UOffroadVehicleWizard](UOffroadVehicleWizard.md)
- [UTrail4SetupCommandlet](UTrail4SetupCommandlet.md)

### Structs

- [FOffroadFoliageWinchRule](FOffroadFoliageWinchRule.md)

## UltimateOffroadWaterBridge

### Classes

- [AOffroadEpicWaterProvider](AOffroadEpicWaterProvider.md)
