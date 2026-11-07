# Rust API Reference

Generated from the checked API definitions. The links open the exact Rust declarations.

Build local Rustdoc with `cargo doc --manifest-path rust/Cargo.toml --no-deps --open`.

See [[First Steps]], [[Typed Operations]] and [[C ABI Add-ins]] for compiled examples.

## types

| Type or trait | Source |
| --- | --- |
| `ASideFaceStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L24) |
| `Accuracy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L49) |
| `ActionID` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L64) |
| `ActionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L86) |
| `AddInKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L104) |
| `AddInLoadBehavior` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L132) |
| `AlignmentType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L166) |
| `AngleConstraintSolutionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L202) |
| `AnisotropicElastic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L222) |
| `AssemblyConstraintType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L338) |
| `AssemblyJointOriginDefinitionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L358) |
| `AssemblyJointOriginMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L376) |
| `AssemblyJointType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L394) |
| `AssetSource` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L423) |
| `AttachmentKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L445) |
| `BOMStructure` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L27) |
| `BOMViewKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L50) |
| `BSplineCurve2dDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L55) |
| `BSplineCurveDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L80) |
| `BSplineSurfaceDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L105) |
| `BackFaceCullingEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L155) |
| `BackgroundTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L179) |
| `BaseViewOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L213) |
| `BendPartType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L246) |
| `BendTransition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L266) |
| `BooleanType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L299) |
| `BorderLabelMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L321) |
| `Box` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L338) |
| `Box2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L348) |
| `BreakOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L373) |
| `BrepBodyDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L380) |
| `BrepCurveDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L9) |
| `BrepDefinitionIssue` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L70) |
| `BrepEdgeDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L80) |
| `BrepEdgeUseDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L98) |
| `BrepFaceDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L113) |
| `BrepLoopDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L140) |
| `BrepLumpDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L148) |
| `BrepShellDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L166) |
| `BrepSurfaceDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L174) |
| `BrepVertexDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L235) |
| `BrepWireDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L254) |
| `ButtonStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L279) |
| `CachedGraphicsStatusEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L309) |
| `ChamferConcaveStrategy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L351) |
| `ChamferType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L378) |
| `ClientGraphicsTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L22) |
| `Color` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L30) |
| `Color3` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L50) |
| `ColorBindingEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L87) |
| `ColorSourceTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L105) |
| `ConstraintInferenceKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L149) |
| `ConstraintInferencePriority` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L167) |
| `ConstraintStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L199) |
| `Containment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L238) |
| `ControlKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L276) |
| `CoordinateSystemType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L313) |
| `CornerReliefPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L344) |
| `CornerReliefShape` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L362) |
| `CornerSeamDefinitionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L385) |
| `CornerSeamType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L418) |
| `CropBreakMarkLineType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L442) |
| `Curve2dType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L22) |
| `CurveGeometryForm` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L45) |
| `CurveType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L63) |
| `CustomPropertyPrecision` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L87) |
| `CustomPropertyType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L108) |
| `DSDOFImposedMotionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L137) |
| `DSJointType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L170) |
| `DXFVersion` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L195) |
| `DeriveStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L231) |
| `Dimension3DConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L324) |
| `DimensionConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L341) |
| `DimensionDisplayType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L371) |
| `DimensionTolerance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L383) |
| `DimensionToleranceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L430) |
| `DimensionUnit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L448) |
| `DirectEditOperationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L22) |
| `DisplayModeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L64) |
| `DisplayModeSourceTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L82) |
| `DisplayQualityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L100) |
| `DisplaySeparateColorsTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L118) |
| `DisplayTransformBehaviorEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L136) |
| `DockingState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L164) |
| `DocumentInterestRecord` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L183) |
| `DocumentInterestType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L228) |
| `DocumentSubTypeID` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L249) |
| `DocumentType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L267) |
| `DraftingStandard` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L296) |
| `DrawingAnnotationKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L314) |
| `DrawingCurveKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L334) |
| `DrawingDimensionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L352) |
| `DrawingEdgeType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L372) |
| `DrawingSketchEntityKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L402) |
| `DrawingViewAlignment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L420) |
| `DrawingViewStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L458) |
| `DrawingViewType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L22) |
| `DriveVariable` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L46) |
| `EdgeCollectionKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L76) |
| `Electrical` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L83) |
| `Environment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L140) |
| `ExchangeFormat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L172) |
| `FeatureApproximationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L197) |
| `FileLocationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L218) |
| `FilletConcaveStrategy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L251) |
| `FilletCornerType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L278) |
| `FilletCrossSection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L295) |
| `FilletType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L322) |
| `FlatPatternEdgeType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L358) |
| `FlatPatternFaceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L376) |
| `Geometric3DConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L141) |
| `GeometricCharacteristic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L159) |
| `GeometricConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L176) |
| `GeometricEdgeRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L181) |
| `GeometryMoveableStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L214) |
| `GraphicsColorBinding` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L237) |
| `GraphicsLane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L269) |
| `GraphicsLineType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L307) |
| `GraphicsNormalBinding` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L327) |
| `GraphicsPointStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L365) |
| `GraphicsPrimitiveKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L385) |
| `GraphicsSelectabilityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L403) |
| `GraphicsVisibilityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L438) |
| `GridCell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L9) |
| `GridTrack` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L39) |
| `GridTrackKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L91) |
| `GroundShadowEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L124) |
| `HatchPattern` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L153) |
| `HeadsUpDisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L158) |
| `HealthStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L212) |
| `HelicalShapeDefinitionKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L244) |
| `HelixEndKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L266) |
| `HoleNoteQuantity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L317) |
| `InspectionDimension` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L398) |
| `InspectionShape` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L431) |
| `IsotropyClass` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L21) |
| `KeyChord` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L63) |
| `LightDefinitionTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L123) |
| `LightTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L153) |
| `LightingStyleTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L171) |
| `LineDefinitionSpaceEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L196) |
| `LoftAreaStop` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L237) |
| `LoftCondition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L267) |
| `LoftType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L305) |
| `LoftedFlangeOutputType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L332) |
| `Magnetic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L340) |
| `MagneticClass` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L405) |
| `MassPropertiesAccuracy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L423) |
| `MateConstraintSolutionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L450) |
| `MaterialRemoval` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L22) |
| `Matrix` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L79) |
| `Matrix2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L90) |
| `MeasureType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L63) |
| `Mechanical` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L68) |
| `MeshResolution` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L117) |
| `MessageSeverity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L135) |
| `MiniToolbarControlKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L172) |
| `ModelDiameterFromThread` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L212) |
| `ModelValueType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L243) |
| `MoveOperationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L270) |
| `NewFileMetadata` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L296) |
| `NormalBindingEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L394) |
| `ObjectKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L418) |
| `ObjectRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L438) |
| `OccurrenceDOFState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L461) |
| `OccurrencePatternSuppression` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L22) |
| `OffsetCornerClosureType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L40) |
| `OpenPBRBase` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L53) |
| `OpenPBRCoat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L83) |
| `OpenPBREmission` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L127) |
| `OpenPBRFuzz` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L143) |
| `OpenPBRGeometry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L166) |
| `OpenPBRSpecular` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L210) |
| `OpenPBRSubsurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L247) |
| `OpenPBRThinFilm` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L280) |
| `OpenPBRTransmission` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L307) |
| `OrbitTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L367) |
| `OrientedBox` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L384) |
| `OverConstrainedDimensionBehavior` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L431) |
| `PanelControlKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L22) |
| `ParamAnomaly` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L64) |
| `ParameterDisplayFormat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L108) |
| `ParameterGroupKey` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L125) |
| `ParameterKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L143) |
| `PatternBoundaryInclusion` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L201) |
| `PatternComputeType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L219) |
| `PatternOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L237) |
| `PatternPositioningMethod` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L255) |
| `PatternSpacingType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L273) |
| `PhysicalProperties` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L299) |
| `Point` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L34) |
| `Point2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L35) |
| `PointCloudDisplayMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L357) |
| `PointInferenceKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L384) |
| `PointRenderStyleEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_012.rs#L415) |
| `ProjectCurveToSurfaceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_013.rs#L90) |
| `ProjectionDirection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_013.rs#L124) |
| `ProjectionTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_013.rs#L142) |
| `PromptRestriction` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_013.rs#L165) |
| `PunchRepresentationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_013.rs#L195) |
| `RayTracingQualityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_013.rs#L239) |
| `ReferenceStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_013.rs#L268) |
| `ReliefShape` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_013.rs#L296) |
| `RepresentationKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_013.rs#L329) |
| `Rgba` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_013.rs#L363) |
| `RibbonKey` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_013.rs#L405) |
| `RipType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_013.rs#L426) |
| `ScreenQuadrant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_014.rs#L22) |
| `SectionPlane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_014.rs#L40) |
| `SectionViewType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_014.rs#L69) |
| `ShadowDirectionEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_014.rs#L108) |
| `SheetOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_014.rs#L131) |
| `SheetSize` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_014.rs#L151) |
| `ShrinkwrapEnvelopeStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_014.rs#L191) |
| `ShrinkwrapRemoveStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_014.rs#L209) |
| `Sketch3DEntityKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_014.rs#L270) |
| `SketchEntityFormat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_014.rs#L337) |
| `SketchEntityKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_014.rs#L379) |
| `SketchFormatModes` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_014.rs#L422) |
| `SketchLineType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_015.rs#L36) |
| `SketchPatternKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_015.rs#L56) |
| `SketchPointInferenceKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_015.rs#L77) |
| `SketchSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_015.rs#L85) |
| `SketchTextStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_015.rs#L164) |
| `SolutionNature` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_015.rs#L241) |
| `SplineFitMethod` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_015.rs#L283) |
| `SplitType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_015.rs#L309) |
| `StartupActionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_015.rs#L335) |
| `StyleLocationEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_015.rs#L373) |
| `SurfaceContinuity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_015.rs#L399) |
| `SurfaceGeometryForm` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_015.rs#L432) |
| `SurfaceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_015.rs#L453) |
| `SweepDefinitionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_016.rs#L22) |
| `SweepProfileOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_016.rs#L40) |
| `SweepProfileScaling` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_016.rs#L58) |
| `SweepType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_016.rs#L76) |
| `TextHorizontalAlign` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_016.rs#L133) |
| `TextVerticalAlign` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_016.rs#L152) |
| `ThemeKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_016.rs#L175) |
| `ThemeToken` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_016.rs#L195) |
| `Thermal` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_016.rs#L200) |
| `ThumbnailSaveOption` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_016.rs#L272) |
| `TitleBlockLocation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_016.rs#L290) |
| `Tolerance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_016.rs#L414) |
| `ToleranceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L30) |
| `TransactionPoint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L59) |
| `TransparencyTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L97) |
| `TriadMoveType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L120) |
| `TriadSegment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L152) |
| `UnfoldMethodType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L210) |
| `UnitVector` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L64) |
| `UnitVector2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L65) |
| `UnitsType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L240) |
| `ValueType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L290) |
| `Variant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/variant.rs#L22) |
| `Vector` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L36) |
| `Vector2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L37) |
| `ViewJustification` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L319) |
| `ViewLayout` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L337) |
| `ViewOperationTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L355) |
| `ViewOrientationTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L373) |
| `ViewTileTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L393) |
| `ViewTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L411) |
| `WindowState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_017.rs#L437) |
| `WorkAxisKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_018.rs#L21) |
| `WorkPlaneKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_018.rs#L65) |
| `WorkPointKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_018.rs#L130) |

## contract

| Type or trait | Source |
| --- | --- |
| `AddInAutomation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L7) |
| `AddInRegistry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L17) |
| `AngleConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L27) |
| `Appearance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L33) |
| `Arc2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L61) |
| `Arc3d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L69) |
| `AssemblyComponentDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L79) |
| `AssemblyConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L85) |
| `AssemblyConstraints` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L103) |
| `AssemblyConstraintsEnumerator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L114) |
| `AssemblyFeatures` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L125) |
| `AssemblyJoint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L135) |
| `AssemblyJointDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L164) |
| `AssemblyJointProxy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L177) |
| `AssemblyJoints` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L183) |
| `AssemblyJointsEnumerator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L193) |
| `AssemblySymmetryConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L203) |
| `BOM` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L206) |
| `BOMRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L212) |
| `BOMView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L222) |
| `BSplineCurve` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L228) |
| `BSplineCurve2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L233) |
| `BSplineSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L238) |
| `BackgroundDisplaySettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L243) |
| `BatchSave` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L251) |
| `BatchSaveOutcome` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L270) |
| `BodyQueries` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L276) |
| `Circle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L289) |
| `Circle2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L296) |
| `ClientGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L302) |
| `ColorScheme` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L314) |
| `ColorSchemes` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L332) |
| `ColorStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L346) |
| `ColorStyles` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L366) |
| `ComponentGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L374) |
| `ComponentOccurrence` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L384) |
| `ComponentOccurrences` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L400) |
| `Cone` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L406) |
| `ConstraintLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L413) |
| `ContactSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L423) |
| `ContactSets` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L433) |
| `ContactSolver` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L443) |
| `Curve` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L451) |
| `Curve2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L7) |
| `Curve2dEvaluator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L18) |
| `CurveEvaluator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L51) |
| `CurveGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L84) |
| `CustomConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L90) |
| `Cylinder` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L98) |
| `DSDegreesOfFreedom` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L105) |
| `DSJoint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L115) |
| `DSJointDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L129) |
| `DSJoints` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L135) |
| `DerivedAssemblyComponent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L145) |
| `DesignViewRepresentation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L157) |
| `DesignViewRepresentations` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L163) |
| `DetailDrawingView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L175) |
| `DisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L181) |
| `DisplaySettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L209) |
| `Document` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L218) |
| `DocumentDirtyState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L226) |
| `DocumentIdentity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L234) |
| `DocumentInterest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L248) |
| `DocumentInterests` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L262) |
| `DocumentLifecycle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L276) |
| `DrawingBorder` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L289) |
| `DrawingDimension` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L295) |
| `DrawingDimensionStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L313) |
| `DrawingLineStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L329) |
| `DrawingSheet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L337) |
| `DrawingStandardStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L354) |
| `DrawingStylesManager` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L364) |
| `DrawingTextStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L372) |
| `DrawingTitleBlock` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L382) |
| `DrawingView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L390) |
| `DriveSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L412) |
| `EdgeDisplaySettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L428) |
| `EditableModelState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L440) |
| `EllipseFull` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L453) |
| `EllipseFull2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L7) |
| `EllipticalArc` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L15) |
| `EllipticalArc2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L26) |
| `EllipticalCone` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L36) |
| `EllipticalCylinder` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L45) |
| `EndOfFeatures` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L54) |
| `EndOfPart` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L66) |
| `Enumerable` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L78) |
| `FaceShell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L86) |
| `FaceShells` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L102) |
| `File` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L112) |
| `FileAttachment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L134) |
| `FileAttachments` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L154) |
| `FileDescriptor` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L173) |
| `FileReferenceIdentity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L181) |
| `FileReferenceRepair` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L199) |
| `FileReferenceStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L205) |
| `FlushConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L219) |
| `GraphicsColorMapper` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L222) |
| `GraphicsColorSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L230) |
| `GraphicsCoordinateSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L237) |
| `GraphicsDataSets` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L243) |
| `GraphicsImageSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L255) |
| `GraphicsIndexSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L261) |
| `GraphicsNormalSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L267) |
| `GraphicsObjectNode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L274) |
| `GraphicsPrimitive` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L292) |
| `GraphicsTextureCoordinateSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L304) |
| `GroundPlaneSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L310) |
| `GroundShadowSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L330) |
| `HelicalCurveDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L346) |
| `Helix` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L361) |
| `ImageGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L372) |
| `InsertConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L382) |
| `InterferenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L388) |
| `InterferenceResults` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L397) |
| `JointLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L405) |
| `LevelOfDetailRepresentation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L417) |
| `LevelOfDetailRepresentations` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L423) |
| `Light` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L436) |
| `LightingStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L7) |
| `Line` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L33) |
| `Line2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L39) |
| `LineGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L45) |
| `LineSegment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L51) |
| `LineSegment2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L57) |
| `LineStripGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L63) |
| `MateConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L66) |
| `Material` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L72) |
| `MeshTranslator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L98) |
| `ModelState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L108) |
| `ModelStates` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L122) |
| `NameValueMap` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L132) |
| `ObjectCollection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L160) |
| `ObjectCollectionByVariant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L172) |
| `ObjectsEnumerator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L184) |
| `ObjectsEnumeratorByVariant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L194) |
| `OccurrencePattern` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L206) |
| `OccurrencePatternElement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L218) |
| `OccurrencePatterns` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L226) |
| `Parameter` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L237) |
| `Plane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L261) |
| `PointGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L269) |
| `Polyline2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L275) |
| `Polyline3d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L280) |
| `PositionalRepresentation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L285) |
| `PositionalRepresentations` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L291) |
| `Profile` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L303) |
| `Profile3D` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L311) |
| `ReferencedFileDescriptor` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L319) |
| `RegionProperties` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L333) |
| `Representation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L351) |
| `RepresentationsManager` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L363) |
| `RotateRotateConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L395) |
| `RotateTranslateConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L401) |
| `SaveOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L407) |
| `SectionDrawingView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L423) |
| `ShadedDisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L435) |
| `Sketch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L447) |
| `Sketch3D` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L7) |
| `SketchBlock` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L19) |
| `SketchBlockDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L27) |
| `Sphere` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L37) |
| `StyleManager` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L43) |
| `Surface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L55) |
| `SurfaceDifferential` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L73) |
| `SurfaceEvaluator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L95) |
| `SurfaceExtents` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L104) |
| `SurfaceGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L116) |
| `SurfaceIso` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L122) |
| `SurfaceProjection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L134) |
| `SweepGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L142) |
| `TangentConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L148) |
| `TextGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L154) |
| `Theme` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L164) |
| `Torus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L174) |
| `TransientBRep` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L182) |
| `TransientBody` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L245) |
| `TransientCurves2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L257) |
| `TransientCurves3d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L311) |
| `TransientGeometry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L393) |
| `TransientObjects` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L401) |
| `TransientSurfaces` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L7) |
| `TransitionalConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L66) |
| `TranslateTranslateConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L69) |
| `TriangleFanGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L75) |
| `TriangleGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L78) |
| `TriangleStripGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L84) |
| `WindowDisplaySettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L87) |
| `Wire` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L97) |
| `WireframeDisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L106) |
| `Wires` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L116) |

## wire

| Type or trait | Source |
| --- | --- |
| `ActivateDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L9) |
| `ActivateEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L17) |
| `ActivateOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L25) |
| `ActivateViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L33) |
| `ActivateViewTabArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L47) |
| `AddAngleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L55) |
| `AddAngularDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L82) |
| `AddArcLengthDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L120) |
| `AddAssemblyChamferArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L146) |
| `AddAssemblyExtrudeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L160) |
| `AddAssemblyFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L181) |
| `AddAssemblyFilletArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L201) |
| `AddAssemblyHoleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L221) |
| `AddAssemblyMoveFaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L251) |
| `AddAssemblyRevolveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L265) |
| `AddAssemblySweepArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L298) |
| `AddAttachmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L319) |
| `AddAuxiliaryViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L336) |
| `AddBalloonArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L370) |
| `AddBaseViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L410) |
| `AddBendNoteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L9) |
| `AddBreakViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L25) |
| `AddBreakoutViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L72) |
| `AddCenterMarksArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L118) |
| `AddCenterlineArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L126) |
| `AddCenterlinesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L136) |
| `AddChamferNoteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L150) |
| `AddCoGMarkerArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L168) |
| `AddConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L182) |
| `AddConstraintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L224) |
| `AddCustomArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L236) |
| `AddCustomTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L255) |
| `AddDSJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L287) |
| `AddDatumFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L299) |
| `AddDefaultBorderArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L325) |
| `AddDetailViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L353) |
| `AddDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L405) |
| `AddDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L9) |
| `AddDimensionSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L29) |
| `AddDocumentInterestArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L49) |
| `AddDraftViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L59) |
| `AddDrawingNoteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L97) |
| `AddDrawingSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L137) |
| `AddDrawingSketchEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L149) |
| `AddEntityIDResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L172) |
| `AddErrorMessageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L180) |
| `AddFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L194) |
| `AddFeatureControlFrameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L204) |
| `AddFillRegionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L241) |
| `AddFlushArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L261) |
| `AddHatchRegionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L278) |
| `AddHoleNotesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L327) |
| `AddHoleTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L355) |
| `AddInInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L381) |
| `AddInManifest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L439) |
| `AddInRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L9) |
| `AddInsertArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L17) |
| `AddJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L40) |
| `AddLightArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L64) |
| `AddLinearDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L75) |
| `AddMateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L126) |
| `AddOrdinateDimensionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L149) |
| `AddOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L178) |
| `AddPartsListArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L223) |
| `AddPointCloudCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L247) |
| `AddProjectedViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L259) |
| `AddProxyCutFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L289) |
| `AddRadialDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L299) |
| `AddRevisionCloudArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L332) |
| `AddRevisionTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L374) |
| `AddRevisionTagArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L404) |
| `AddRotateRotateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L430) |
| `AddRotateTranslateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L446) |
| `AddSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L9) |
| `AddSectionViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L19) |
| `AddSheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L96) |
| `AddSheetUsingFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L134) |
| `AddSketch3DConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L148) |
| `AddSketch3DConstraintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L171) |
| `AddSketch3DDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L183) |
| `AddSketch3DDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L207) |
| `AddSketch3DEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L227) |
| `AddSketch3DEntityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L416) |
| `AddSketch3DSurfaceCurveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L9) |
| `AddSketch3DSurfaceCurveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L122) |
| `AddSketchBlockArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L134) |
| `AddSketchBlockResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L163) |
| `AddSketchEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L171) |
| `AddSketchEntityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L325) |
| `AddSketchImageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L355) |
| `AddSketchImageResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L388) |
| `AddSketchPatternArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L396) |
| `AddSketchPatternResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L9) |
| `AddSliceViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L17) |
| `AddSurfaceTextureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L69) |
| `AddSymmetryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L105) |
| `AddTangentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L117) |
| `AddTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L133) |
| `AddTransitionalArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L185) |
| `AddTranslateTranslateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L195) |
| `AddViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L211) |
| `AddViewCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L235) |
| `AddVirtualArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L305) |
| `AlignViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L327) |
| `AnalyzeInterferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L349) |
| `AnnotationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L361) |
| `AppearanceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L369) |
| `ApplicationApiVersionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L402) |
| `AppliedConstraintInference` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L414) |
| `AppliedPointInference` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L429) |
| `AssemblyConstraintInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L9) |
| `AssemblyEdgeRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L56) |
| `AssemblyFaceRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L66) |
| `AssemblyFeatureHealth` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L76) |
| `AssemblyFeatureInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L96) |
| `AssemblyFeatureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L140) |
| `AssemblyFeaturesChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L148) |
| `AssemblyFeaturesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L164) |
| `AssemblyHealthResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L179) |
| `AssemblyJointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L204) |
| `AssemblyJointsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L212) |
| `AssemblyOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L220) |
| `AssemblyOptionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L284) |
| `AssetRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L292) |
| `AssignAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L300) |
| `AssignMaterialArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L319) |
| `AttachPointCloudArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L333) |
| `AttachmentInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L350) |
| `AttributeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L391) |
| `AttributeMatch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L409) |
| `AttributeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L419) |
| `AutoDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L429) |
| `BOMExportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L439) |
| `BOMExportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L453) |
| `BOMRowInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L9) |
| `BOMViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L45) |
| `BOMViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L53) |
| `BalloonTipClickedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L63) |
| `BatchPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L74) |
| `BatchSaveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L84) |
| `BatchSaveItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L94) |
| `BatchSaveItemResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L108) |
| `BatchSaveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L130) |
| `BeginMessageSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L140) |
| `BeginMessageSectionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L148) |
| `BeginProgressArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L156) |
| `BeginProgressResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L170) |
| `BendAllowanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L178) |
| `BendAllowanceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L192) |
| `BendInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L210) |
| `BendOrderInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L248) |
| `BendOrderResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L270) |
| `BendsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L278) |
| `BindTransientKeyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L292) |
| `BindTransientKeyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L305) |
| `BindingInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L325) |
| `BodyIndexArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L366) |
| `BodyInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L374) |
| `BodyInfoResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L416) |
| `BodyListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L424) |
| `BodyPhysicalPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L436) |
| `BodyRangeBoxArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L9) |
| `BodyRangeBoxResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L29) |
| `BodyRenameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L77) |
| `BodySetVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L87) |
| `BodyShellsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L97) |
| `BodyTopology` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L109) |
| `BodyWiresResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L121) |
| `BrepBodyRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L133) |
| `BrepBodyStats` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L151) |
| `BrepBooleanArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L175) |
| `BrepCopyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L187) |
| `BrepCreateFromDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L195) |
| `BrepCreateFromDefinitionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L203) |
| `BrepDeleteFacesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L223) |
| `BrepHandleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L239) |
| `BrepHandleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L247) |
| `BrepIdenticalBodiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L257) |
| `BrepIdenticalBodiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L286) |
| `BrepImprintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L298) |
| `BrepImprintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L315) |
| `BrepListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L349) |
| `BrepOffsetFacesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L361) |
| `BrepRuledSurfaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L390) |
| `BrepSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L400) |
| `BrepSilhouetteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L420) |
| `BrepTransformArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L443) |
| `BrepWireRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L457) |
| `BrepWiresResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L9) |
| `BrowserMenuItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L23) |
| `BrowserNodeEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L39) |
| `BrowserNodeSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L61) |
| `BrowserPaneSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L103) |
| `CalculateFacetsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L119) |
| `CalculateStrokesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L140) |
| `CallAddInAutomationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L154) |
| `CallAddInAutomationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L169) |
| `CameraChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L180) |
| `CameraView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L190) |
| `CaptureNamedViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L215) |
| `CaptureRepArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L229) |
| `CaptureViewportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L237) |
| `CaptureViewportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L249) |
| `CaptureWindowArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L261) |
| `CaptureWindowResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L273) |
| `CenterMarksResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L285) |
| `CenterlineInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L293) |
| `CenterlinesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L305) |
| `CircularPatternFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L313) |
| `ClickViewportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L356) |
| `ClickViewportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L409) |
| `ClientApplicationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L429) |
| `ClientGraphicsInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L439) |
| `ClientOperationEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L9) |
| `CloseAllDocumentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L24) |
| `CloseDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L32) |
| `CloseDocumentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L42) |
| `CloseTaskPanelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L50) |
| `CloseViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L58) |
| `CloseViewTabArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L72) |
| `CloseWebDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L86) |
| `ColorMapperInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L94) |
| `ColorMappersResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L104) |
| `ColorSchemeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L112) |
| `ColorSchemesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L154) |
| `ColorStyleView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L162) |
| `ColorStylesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L192) |
| `CommandInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L200) |
| `CommandLineResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L280) |
| `CommandStartedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L306) |
| `CompatibleUnitsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L317) |
| `Constraint3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L325) |
| `ConstraintEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L341) |
| `ConstraintGeomRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L363) |
| `ConstraintInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L373) |
| `ConstraintLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L399) |
| `ConstraintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L444) |
| `ConstraintStatusResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L452) |
| `ConstraintsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L9) |
| `ContactMemberArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L17) |
| `ContactSetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L27) |
| `ContactSetRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L43) |
| `ContactSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L51) |
| `ContactSetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L59) |
| `ContactSolverEnableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L67) |
| `ContactSolverInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L75) |
| `ContactSolverResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L89) |
| `ContextMenuItemSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L97) |
| `ConvertUnitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L107) |
| `ConvertUnitsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L123) |
| `ConvexityEdgesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L135) |
| `ConvexityEdgesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L145) |
| `CopyComponentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L157) |
| `CopySketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L165) |
| `CopySketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L188) |
| `CreaseFreeformEdgesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L198) |
| `CreateAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L214) |
| `CreateBlockDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L224) |
| `CreateCommandArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L244) |
| `CreateContactSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L334) |
| `CreateDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L342) |
| `CreateHighlightSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L358) |
| `CreateModelStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L368) |
| `CreatePatternArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L394) |
| `CreatePatternResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L9) |
| `CreatePrimitiveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L19) |
| `CreateSketch3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L104) |
| `CreateSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L116) |
| `CreateSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L124) |
| `CreateSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L148) |
| `CreateWorkAxisArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L158) |
| `CreateWorkAxisResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L193) |
| `CreateWorkPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L214) |
| `CreateWorkPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L290) |
| `CreateWorkPointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L304) |
| `CreateWorkPointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L347) |
| `CustomPropertyFormatInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L368) |
| `DSDOFInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L405) |
| `DSJointInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L425) |
| `DSJointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L446) |
| `DSJointsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L454) |
| `DatabaseUnitsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L9) |
| `DefineSheetFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L23) |
| `DeleteAnnotationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L87) |
| `DeleteAssemblyConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L95) |
| `DeleteAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L103) |
| `DeleteAttributeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L125) |
| `DeleteBlockDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L133) |
| `DeleteBrowserPaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L141) |
| `DeleteCenterlineArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L149) |
| `DeleteClientGraphicsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L157) |
| `DeleteConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L165) |
| `DeleteDSJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L178) |
| `DeleteDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L186) |
| `DeleteDockableWindowArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L194) |
| `DeleteFeatureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L202) |
| `DeleteJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L212) |
| `DeleteOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L219) |
| `DeletePatternArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L227) |
| `DeletePatternResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L235) |
| `DeletePointCloudCropResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L243) |
| `DeletePointCloudResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L253) |
| `DeleteSketch3DConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L263) |
| `DeleteSketchDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L276) |
| `DeleteSketchDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L289) |
| `DeleteViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L297) |
| `DeleteWorkFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L305) |
| `DeleteWorkFeatureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L319) |
| `DeriveBreakLinkArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L327) |
| `DeriveCreateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L335) |
| `DeriveStatusArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L343) |
| `DeriveStatusResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L351) |
| `DerivedParameterReference` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L378) |
| `DerivedParameterTableAddArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L396) |
| `DerivedParameterTableDeleteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L413) |
| `DerivedParameterTableInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L9) |
| `DerivedParameterTableSetLinkedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L61) |
| `DeselectArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L75) |
| `DesignViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L83) |
| `DesignViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L115) |
| `DesignViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L126) |
| `Dimension3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L137) |
| `DimensionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L159) |
| `DimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L203) |
| `DimensionSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L211) |
| `DimensionStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L219) |
| `DisplayHelpArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L253) |
| `DisplayModeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L271) |
| `DisplayModeOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L283) |
| `DisplayModeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L342) |
| `DisplayOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L352) |
| `DisplaySettingsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L397) |
| `DockableWindowChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L9) |
| `DockableWindowSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L22) |
| `DocumentFileReferenceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L46) |
| `DocumentInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L76) |
| `DocumentSubTypeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L101) |
| `DocumentUnitsInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L117) |
| `DragContext` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L155) |
| `DrawingAnnotationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L185) |
| `DrawingCurveSegment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L226) |
| `DrawingDimensionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L278) |
| `DrawingSketchInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L369) |
| `DrawingSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L381) |
| `DrawingViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L9) |
| `DriveDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L168) |
| `DriveFrame` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L219) |
| `DriveJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L239) |
| `DrivePlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L249) |
| `DriveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L259) |
| `DriveSettingsDTO` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L279) |
| `DriveSketch3DDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L328) |
| `DrivingParametersResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L359) |
| `DuplicateAssetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L367) |
| `EdgesOfTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L377) |
| `EdgesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L389) |
| `EditAssemblyFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L397) |
| `EditCommittedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L407) |
| `EditFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L425) |
| `EditHelixArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L9) |
| `EditSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L74) |
| `EditSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L84) |
| `EditTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L94) |
| `EndMessageSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L146) |
| `EndOfFeaturesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L154) |
| `EndOfPartResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L164) |
| `EndProgressArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L174) |
| `EnumerateEntities3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L182) |
| `EnumerateEntitiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L190) |
| `EnumeratorPage` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L198) |
| `EnvironmentChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L216) |
| `EnvironmentInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L227) |
| `EnvironmentPresetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L239) |
| `EnvironmentPresetListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L249) |
| `EnvironmentView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L257) |
| `ExecuteCommandArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L413) |
| `ExportDXFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L421) |
| `ExportDXFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L435) |
| `ExportDrawingDXFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L443) |
| `ExportDrawingDXFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L457) |
| `ExportRequest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L9) |
| `ExportResponse` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L25) |
| `ExpressionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L42) |
| `ExpressionListInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L50) |
| `ExpressionValidResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L74) |
| `ExpressionWithTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L88) |
| `FaceEvaluateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L106) |
| `FaceEvaluateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L125) |
| `FaceFacetsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L172) |
| `FaceShellInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L188) |
| `FacesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L232) |
| `FacetSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L240) |
| `FacetTolerancesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L283) |
| `FeatureDetail` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L296) |
| `FeatureDetailResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L318) |
| `FeatureError` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L326) |
| `FeatureHealth` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L344) |
| `FeatureInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L360) |
| `FeatureKindInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L380) |
| `FeatureLifecycleEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L398) |
| `FeatureRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L423) |
| `FeatureRepick` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L431) |
| `FeatureScalar` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L9) |
| `FeatureSlot` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L37) |
| `FileDialogChosenEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L57) |
| `FileDialogHookPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L80) |
| `FileDirtyEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L118) |
| `FileInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L134) |
| `FileMetadataEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L181) |
| `FileReferenceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L191) |
| `FileResolutionEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L263) |
| `FindByAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L283) |
| `FindByAttributeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L297) |
| `FindUsingRayArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L305) |
| `FindUsingRayResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L339) |
| `FitPointCloudPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L351) |
| `FitPointCloudPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L359) |
| `FlatBendLineInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L371) |
| `FlatEdgeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L387) |
| `FlatFaceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L406) |
| `FlatPatternInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L420) |
| `FlatPatternOrientationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L9) |
| `FlatPatternSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L64) |
| `FlatPunchInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L72) |
| `FlipWorkPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L116) |
| `FlipWorkPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L124) |
| `FontFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L132) |
| `GeneralOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L156) |
| `GetAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L167) |
| `GetCameraArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L185) |
| `GetDisplaySettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L198) |
| `GetFileArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L210) |
| `GetMarkingMenuArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L221) |
| `GetOptionGroupArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L229) |
| `GetPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L237) |
| `GetSketchSettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L249) |
| `GetStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L257) |
| `GetTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L265) |
| `GraphicsColorMapper` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L275) |
| `GraphicsNode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L293) |
| `GraphicsPrimitive` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L9) |
| `GroundOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L209) |
| `GroundPlaneView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L219) |
| `HasDocumentInterestArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L263) |
| `HasDocumentInterestResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L273) |
| `HeadsUpDisplayOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L281) |
| `HelixDefinitionView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L314) |
| `HelixEndCondition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L376) |
| `HelixShapeRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L400) |
| `HelpPathResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L431) |
| `HighlightSetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L445) |
| `HighlightSetItemsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L457) |
| `HighlightSetRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L9) |
| `ImportDWGArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L17) |
| `ImportDWGResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L31) |
| `ImportDXFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L47) |
| `ImportDXFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L61) |
| `ImportPDFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L77) |
| `ImportPDFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L91) |
| `ImportRequest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L107) |
| `ImportResponse` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L123) |
| `ImportStyleLibraryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L139) |
| `IncludeSketch2DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L147) |
| `IncludeSketch3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L162) |
| `IncludeSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L172) |
| `InferenceOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L186) |
| `InteractionState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L208) |
| `InterferenceResultInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L233) |
| `InterferenceResultsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L251) |
| `IsPointInsideArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L266) |
| `IsPointInsideResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L294) |
| `JointEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L302) |
| `JointInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L320) |
| `JointLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L9) |
| `KeyedObjectRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L67) |
| `KeyedObjectRefList` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L75) |
| `KeymapExport` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L80) |
| `LODInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L98) |
| `LODResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L112) |
| `LODsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L123) |
| `LanguageInfoResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L134) |
| `LayoutResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L142) |
| `LightInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L156) |
| `LightListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L203) |
| `LightingStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L211) |
| `LightingStyleListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L221) |
| `LightingStyleView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L229) |
| `LineStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L286) |
| `ListAddInsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L300) |
| `ListAppearancesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L308) |
| `ListAttachmentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L316) |
| `ListAttachmentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L324) |
| `ListAttributeSetsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L332) |
| `ListAttributeSetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L340) |
| `ListAttributesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L348) |
| `ListAttributesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L374) |
| `ListBindingsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L382) |
| `ListBlockDefinitionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L390) |
| `ListBlockInstancesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L398) |
| `ListBrowserPanesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L406) |
| `ListClientApplicationsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L414) |
| `ListClientGraphicsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L422) |
| `ListCommandsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L430) |
| `ListConstraints3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L438) |
| `ListConstraintsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L446) |
| `ListDerivedParameterTablesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L454) |
| `ListDimensions3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L9) |
| `ListDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L17) |
| `ListDisplayModesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L25) |
| `ListDockableWindowsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L33) |
| `ListDocumentFileReferencesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L41) |
| `ListDocumentFileReferencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L49) |
| `ListDocumentInterestsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L57) |
| `ListDocumentInterestsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L65) |
| `ListDocumentSubTypesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L73) |
| `ListDocumentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L81) |
| `ListDrawingAnnotationsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L89) |
| `ListDrawingDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L97) |
| `ListDrawingSketchesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L105) |
| `ListDrawingViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L113) |
| `ListEnvironmentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L121) |
| `ListErrorsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L132) |
| `ListFeatureKindsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L150) |
| `ListFileReferencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L158) |
| `ListFontsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L166) |
| `ListHighlightSetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L174) |
| `ListMaterialsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L182) |
| `ListMiniToolbarsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L190) |
| `ListOptionGroupsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L198) |
| `ListParameterGroupsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L206) |
| `ListParametersResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L218) |
| `ListPaths3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L226) |
| `ListPointCloudCropsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L234) |
| `ListPointCloudCropsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L242) |
| `ListPointCloudsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L250) |
| `ListProfiles3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L258) |
| `ListProfilesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L266) |
| `ListPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L274) |
| `ListPropertiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L282) |
| `ListRetrievableDimensionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L290) |
| `ListRibbonResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L298) |
| `ListSheetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L312) |
| `ListSketches3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L326) |
| `ListSketchesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L334) |
| `ListStandardsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L342) |
| `ListThemesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L352) |
| `ListViewFramesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L360) |
| `ListViewTabsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L368) |
| `ListViewsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L376) |
| `ListViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L389) |
| `ListWebViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L401) |
| `ListWorkAxesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L409) |
| `ListWorkAxesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L427) |
| `ListWorkPlanesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L435) |
| `ListWorkPlanesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L453) |
| `ListWorkPointsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L9) |
| `ListWorkPointsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L27) |
| `ListWorkSurfacesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L35) |
| `LoadEnvironmentImageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L43) |
| `LocateUsingPointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L51) |
| `LocateUsingPointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L79) |
| `LocatedEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L89) |
| `LogRecord` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L119) |
| `LogsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L175) |
| `LogsTailArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L191) |
| `ManipulatorDragEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L215) |
| `ManipulatorHandleSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L234) |
| `MapEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L251) |
| `MapEntityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L265) |
| `MarkingMenuItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L285) |
| `MarkingMenuView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L295) |
| `MassPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L315) |
| `MassPropertiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L336) |
| `MaterialInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L9) |
| `MeasureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L51) |
| `MeasureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L79) |
| `MeshColorsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L95) |
| `MessageEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L105) |
| `MessageSectionView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L119) |
| `MiniToolbarChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L51) |
| `MiniToolbarCommittedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L89) |
| `MiniToolbarControlSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L102) |
| `MiniToolbarSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L173) |
| `MinimumDistanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L239) |
| `MinimumDistanceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L260) |
| `MirrorComponentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L272) |
| `MirrorFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L292) |
| `MirrorIntoPartArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L316) |
| `ModelChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L336) |
| `ModelHealthArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L356) |
| `ModelHealthResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L361) |
| `ModelStateInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L377) |
| `ModelStateNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L418) |
| `ModelStateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L432) |
| `ModelStatesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L440) |
| `ModelTreeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_030.rs#L448) |
| `MoveFreeformVerticesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L9) |
| `MoveSketchDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L25) |
| `NameValueEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L44) |
| `NameValueMap` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L52) |
| `NamedViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L57) |
| `NamedViewRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L67) |
| `NamedViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L81) |
| `NearestPointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L89) |
| `NearestPointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L99) |
| `NewOccurrencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L115) |
| `NormalDebugResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L123) |
| `OKResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L131) |
| `ObjectRefList` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L137) |
| `ObjectRenamedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L142) |
| `ObjectVisibilityView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L169) |
| `OccurrenceDOFInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L183) |
| `OccurrenceEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L223) |
| `OccurrenceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L259) |
| `OccurrenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L357) |
| `OccurrencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L365) |
| `OffsetPlanarWireArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L373) |
| `OffsetPlanarWireResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L411) |
| `OffsetSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_031.rs#L425) |
| `OffsetSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_032.rs#L9) |
| `OpenDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_032.rs#L25) |
| `OptionGroupView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_032.rs#L54) |
| `OrientationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_032.rs#L92) |
| `OrientationsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_032.rs#L100) |
| `PanelControlSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_032.rs#L111) |
| `PanelReferenceRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_032.rs#L258) |
| `PanelReferencesChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_032.rs#L272) |
| `PanelValueChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_032.rs#L293) |
| `ParameterChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_032.rs#L308) |
| `ParameterConvertArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_032.rs#L321) |
| `ParameterDetail` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_032.rs#L331) |
| `ParameterExportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_032.rs#L437) |
| `ParameterExpressionListArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L9) |
| `ParameterGroupAddArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L35) |
| `ParameterGroupDeleteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L58) |
| `ParameterGroupDisplayNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L75) |
| `ParameterGroupInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L88) |
| `ParameterGroupMemberArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L113) |
| `ParameterImportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L126) |
| `ParameterImportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L134) |
| `ParameterInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L144) |
| `ParameterNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L164) |
| `ParameterNamesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L172) |
| `ParameterRenameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L184) |
| `ParameterSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L194) |
| `ParameterSettingsInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L216) |
| `ParameterSettingsUpdateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L267) |
| `ParameterSweepArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L321) |
| `ParameterSweepResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L332) |
| `ParameterToleranceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L340) |
| `ParameterUpdateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L374) |
| `PartOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L436) |
| `Path3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_033.rs#L447) |
| `PatternElementInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L9) |
| `PatternInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L24) |
| `PatternListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L40) |
| `PlaceByDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L48) |
| `PlaceByDefinitionBatchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L60) |
| `PlaceByDefinitionBatchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L70) |
| `PlaceOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L78) |
| `PlateInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L90) |
| `PlatesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L116) |
| `PointCloudCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L124) |
| `PointCloudCropInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L134) |
| `PointCloudInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L150) |
| `PointCloudNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L192) |
| `PointCloudSpaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L200) |
| `PointCloudSpaceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L210) |
| `PositionalInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L220) |
| `PositionalResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L234) |
| `PositionalsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L245) |
| `PressKeyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L256) |
| `PressKeyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L282) |
| `ProblemEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L290) |
| `Profile3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L307) |
| `ProfileInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L329) |
| `ProgressCancelledEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L347) |
| `ProjectCutEdgesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L358) |
| `ProjectGeometryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L366) |
| `ProjectGeometryResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L382) |
| `ProjectSilhouetteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L392) |
| `PromptAnsweredEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L414) |
| `PropertyChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_034.rs#L433) |
| `PropertyInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L9) |
| `PropertyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L27) |
| `PunchesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L35) |
| `RectangularPatternFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L43) |
| `RedefineWorkPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L92) |
| `RedefineWorkPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L134) |
| `ReferenceKeysResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L142) |
| `RegionPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L150) |
| `RegionPropertiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L169) |
| `RegisterBalloonTipArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L219) |
| `RegisterClientApplicationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L237) |
| `RegisterClientApplicationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L245) |
| `RegisterColorMapperArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L253) |
| `RegisterDocumentSubTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L263) |
| `RegisterEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L279) |
| `RegisterHelpContextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L289) |
| `RemoveAttachmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L299) |
| `RemoveDocumentInterestArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L309) |
| `RemoveManipulatorsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L321) |
| `RemoveMiniToolbarArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L329) |
| `RemoveOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L337) |
| `RemoveSheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L345) |
| `RemoveViewCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L353) |
| `RenameFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L361) |
| `RenameViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L371) |
| `RenameWorkSurfaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L387) |
| `ReorderFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L397) |
| `RepRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L407) |
| `ReplaceFileReferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L415) |
| `ReplaceOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L433) |
| `RepositionPatternElementArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L443) |
| `RepresentationEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_035.rs#L455) |
| `RepresentationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L9) |
| `RequiresUpdateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L27) |
| `ResetBindingArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L38) |
| `ResolveSketchReferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L46) |
| `ResolveSketchReferenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L57) |
| `ResolveThreadArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L79) |
| `RetrievableDimensionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L111) |
| `RetrievableDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L137) |
| `RetrieveDimensionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L145) |
| `RetrievedDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L166) |
| `RevisionTableRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L174) |
| `RibbonControlInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L194) |
| `RibbonItemInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L248) |
| `RibbonPanelInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L266) |
| `RibbonSelectorInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L286) |
| `RibbonTabInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L299) |
| `RotateViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L313) |
| `SaveCopyAsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L327) |
| `SaveDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L346) |
| `SaveDocumentAsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L354) |
| `SaveDocumentResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L367) |
| `SaveOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L378) |
| `ScalarEdit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L396) |
| `ScriptRunArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L406) |
| `ScriptRunResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_036.rs#L420) |
| `ScrollViewportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L9) |
| `ScrollViewportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L61) |
| `SearchCommandsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L69) |
| `SearchCommandsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L77) |
| `SelectArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L85) |
| `SelectionChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L99) |
| `SelectionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L110) |
| `SetActiveSheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L122) |
| `SetAddInLoadBehaviorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L130) |
| `SetAliasArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L143) |
| `SetAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L153) |
| `SetAssemblyFeaturesSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L169) |
| `SetAssemblyOptionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L179) |
| `SetAssemblyParticipantPathsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L187) |
| `SetAssemblyParticipantsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L197) |
| `SetAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L210) |
| `SetBOMStructureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L230) |
| `SetBOMStructureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L240) |
| `SetBendOrderArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L250) |
| `SetBrowserPaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L258) |
| `SetCameraArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L266) |
| `SetChordArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L298) |
| `SetClientGraphicsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L308) |
| `SetClientGraphicsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L330) |
| `SetClientGraphicsVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L345) |
| `SetColorSchemeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L355) |
| `SetCommandStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L363) |
| `SetConstraintLimitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L385) |
| `SetContextMenuArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L395) |
| `SetDimensionInspectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L407) |
| `SetDimensionTextStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L417) |
| `SetDimensionToleranceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_037.rs#L455) |
| `SetDisplayModeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L9) |
| `SetDisplaySettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L17) |
| `SetDockableWindowArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L31) |
| `SetDockableWindowReferencesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L39) |
| `SetDockableWindowValueArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L51) |
| `SetDockableWindowVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L63) |
| `SetDocumentUnitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L73) |
| `SetEndOfFeaturesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L121) |
| `SetEndOfPartArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L129) |
| `SetEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L137) |
| `SetFeatureSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L159) |
| `SetFlexibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L169) |
| `SetFlexibleChildArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L181) |
| `SetFlexibleOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L193) |
| `SetFreeformLevelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L203) |
| `SetHighlightSetColorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L213) |
| `SetImposedMotionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L223) |
| `SetJointFlipArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L245) |
| `SetJointLimitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L255) |
| `SetJointOriginArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L265) |
| `SetJointStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L295) |
| `SetLayoutArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L336) |
| `SetLightArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L350) |
| `SetLightingStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L360) |
| `SetManipulatorsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L368) |
| `SetMarkingMenuArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L384) |
| `SetMeshColorsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L392) |
| `SetMiniToolbarArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L406) |
| `SetModelReferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L414) |
| `SetModelReferenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L425) |
| `SetNodeSelectableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L436) |
| `SetNodeTransformArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_038.rs#L448) |
| `SetNodeVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L9) |
| `SetNormalDebugArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L21) |
| `SetNoticeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L29) |
| `SetObjectVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L37) |
| `SetOccurrenceStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L45) |
| `SetOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L90) |
| `SetPatternElementSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L110) |
| `SetPatternSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L122) |
| `SetPointCloudCropActiveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L132) |
| `SetPointCloudDensityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L144) |
| `SetPointCloudDisplayModeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L157) |
| `SetPointCloudScaleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L167) |
| `SetPointCloudTransformArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L181) |
| `SetPointCloudVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L191) |
| `SetPositionalOverrideArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L201) |
| `SetPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L226) |
| `SetSettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L240) |
| `SetSheetMetalStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L252) |
| `SetSheetRevisionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L351) |
| `SetSketch3DPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L365) |
| `SetSketchCustomLineTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L377) |
| `SetSketchEntityFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L401) |
| `SetSketchPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L411) |
| `SetSketchSettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L423) |
| `SetSplineHandleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_039.rs#L433) |
| `SetStandardArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L9) |
| `SetStatusTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L17) |
| `SetSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L25) |
| `SetTextFontArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L37) |
| `SetTextFontResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L59) |
| `SetTitleBlockArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L69) |
| `SetViewDisplayArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L87) |
| `SetViewLabelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L101) |
| `SetVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L147) |
| `SetVisibleOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L159) |
| `SetWorkFeatureVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L169) |
| `SetWorkSurfaceVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L179) |
| `SettingsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L189) |
| `ShadedDisplayModeOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L197) |
| `ShadowSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L214) |
| `SheetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L247) |
| `SheetMetalStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L309) |
| `SheetMetalStyleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L392) |
| `SheetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L400) |
| `ShowBalloonTipArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L408) |
| `ShowBalloonTipResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L416) |
| `ShowFileDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_040.rs#L424) |
| `ShowPromptArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L9) |
| `ShowPromptResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L33) |
| `ShowTaskPanelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L47) |
| `ShowTriadArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L55) |
| `ShowWebDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L63) |
| `ShrinkwrapCreateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L71) |
| `Sketch3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L111) |
| `Sketch3DEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L119) |
| `Sketch3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L171) |
| `SketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L215) |
| `SketchBlockDefinitionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L223) |
| `SketchBlockInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L240) |
| `SketchCustomLineTypeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L272) |
| `SketchDependent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L299) |
| `SketchDependentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L311) |
| `SketchEditEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L319) |
| `SketchEntityFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L338) |
| `SketchEntityFormatView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L346) |
| `SketchEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L358) |
| `SketchFormatModesView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_041.rs#L414) |
| `SketchInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L9) |
| `SketchOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L75) |
| `SketchOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L107) |
| `SketchRectangleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L138) |
| `SketchRectangleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L150) |
| `SketchReferenceKeyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L160) |
| `SketchSettingsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L171) |
| `SketchTextResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L179) |
| `SlotRepick` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L189) |
| `SnapConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L199) |
| `SolveSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L215) |
| `SolveSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L231) |
| `SplineHandleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L247) |
| `StandardStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L273) |
| `StandardStyleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L288) |
| `StatusTextResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L296) |
| `StringFromValueArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L304) |
| `StringResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L318) |
| `StrokeSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L326) |
| `StyleChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L352) |
| `StyleLibrariesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L362) |
| `StyleLibraryInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L370) |
| `SubmitCommandLineArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L382) |
| `SubstituteComponentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L390) |
| `SuppressOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L404) |
| `TableRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L414) |
| `TaskPanelClosedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L424) |
| `TaskPanelSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_042.rs#L437) |
| `TextStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L9) |
| `ThemeSummary` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L25) |
| `ThemeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L37) |
| `ThreadInfoResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L49) |
| `ThreadTableQueryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L105) |
| `ThreadTableQueryResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L135) |
| `TitleBlockField` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L161) |
| `TitleBlockFieldsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L177) |
| `TitleBlockFieldsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L189) |
| `ToleranceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L202) |
| `TopologyRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L236) |
| `TransactionBeginArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L256) |
| `TransactionEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L268) |
| `TransactionHistory` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L290) |
| `TransactionHistoryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L304) |
| `TransactionHistoryEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L316) |
| `TransactionJumpToArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L330) |
| `Transform3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L344) |
| `Transform3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L383) |
| `TransformOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L397) |
| `TransformSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L407) |
| `TransformSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_043.rs#L445) |
| `TreeNode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L9) |
| `TriadDragEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L31) |
| `TriadSegmentEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L50) |
| `TriadSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L63) |
| `UndoState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L103) |
| `UnfoldResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L125) |
| `UnitStringArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L133) |
| `UnitsTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L141) |
| `UnitsTypeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L149) |
| `UnregisterClientApplicationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L157) |
| `UpdateAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L165) |
| `UpdateDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L196) |
| `UpdateDocumentResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L208) |
| `UpdateInteractionGraphicsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L225) |
| `UpdateMiniToolbarArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L235) |
| `UpdateProgressArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L245) |
| `UpdateProgressResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L261) |
| `ValidateBodyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L275) |
| `ValidateBodyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L289) |
| `ValueResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L303) |
| `ViewCurvesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L315) |
| `ViewCurvesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L323) |
| `ViewFrameInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L331) |
| `ViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L357) |
| `ViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L375) |
| `ViewTabInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L383) |
| `WebDialogChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L401) |
| `WebDialogSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L414) |
| `WireInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_044.rs#L440) |
| `WirePolyline` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_045.rs#L9) |
| `WireframeDisplayModeOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_045.rs#L27) |
| `WorkAxisInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_045.rs#L45) |
| `WorkPlaneInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_045.rs#L94) |
| `WorkPlaneRefSlot` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_045.rs#L181) |
| `WorkPlaneScalar` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_045.rs#L193) |
| `WorkPointInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_045.rs#L215) |
| `WorkSurfaceDetailResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_045.rs#L260) |
| `WorkSurfaceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_045.rs#L268) |
| `WorkSurfaceRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_045.rs#L294) |

## featureargs

| Type or trait | Source |
| --- | --- |
| `Arg` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L7) |
| `BendOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L14) |
| `BendPart` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L60) |
| `Boss` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L109) |
| `BoundaryPatch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L126) |
| `BridgeSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L169) |
| `Chamfer` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L192) |
| `Coil` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L266) |
| `Combine` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L359) |
| `CoreCavity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L390) |
| `CornerRoundEdgeSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L416) |
| `DatumLabel` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L426) |
| `DeleteFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L436) |
| `DirectEdit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L9) |
| `Draft` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L82) |
| `Emboss` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L123) |
| `Extend` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L182) |
| `Extrude` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L229) |
| `FaceOffset` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L317) |
| `FacePair` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L342) |
| `FairSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L352) |
| `FillSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L382) |
| `Fillet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L9) |
| `FilletEdgeSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L89) |
| `FilletRadiusPoint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L121) |
| `FitSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L135) |
| `FlangeEdgeSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L166) |
| `FlangeWidthExtent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L180) |
| `FreeformBox` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L210) |
| `FreeformPlane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L245) |
| `FreeformQuadBall` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L274) |
| `FullRoundFillet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L297) |
| `GeomEdgeSel` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L314) |
| `GeomFaceSel` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L332) |
| `Grill` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L350) |
| `Hole` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L9) |
| `HoleClearance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L229) |
| `Hull` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L252) |
| `Lip` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L410) |
| `Loft` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L9) |
| `LoftAreaStop` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L70) |
| `LoftEnd` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L88) |
| `LoftRail` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L119) |
| `LoftSection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L139) |
| `Mesh` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L167) |
| `MidSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L182) |
| `Mirror` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L217) |
| `ModelTolerance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L268) |
| `MoveBody` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L283) |
| `MoveBodyOp` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L309) |
| `MoveFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L361) |
| `NetworkSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L401) |
| `PatternBoundary` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L424) |
| `PatternCircular` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_005.rs#L9) |
| `PatternPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_005.rs#L66) |
| `PatternRectangular` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_005.rs#L109) |
| `PatternSketchDriven` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_005.rs#L178) |
| `ReplaceFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_005.rs#L200) |
| `Rest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_005.rs#L225) |
| `Revolve` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_005.rs#L257) |
| `Rib` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_005.rs#L353) |
| `RuleFillet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_005.rs#L420) |
| `RuledSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_006.rs#L9) |
| `Sculpt` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_006.rs#L54) |
| `SculptSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_006.rs#L89) |
| `SheetMetalBend` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_006.rs#L103) |
| `SheetMetalContourFlange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_006.rs#L136) |
| `SheetMetalContourRoll` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_006.rs#L181) |
| `SheetMetalCorner` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_006.rs#L207) |
| `SheetMetalCornerSeam` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_006.rs#L261) |
| `SheetMetalCosmeticBend` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_006.rs#L312) |
| `SheetMetalCut` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_006.rs#L339) |
| `SheetMetalFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_006.rs#L375) |
| `SheetMetalFlange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_007.rs#L9) |
| `SheetMetalFold` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_007.rs#L98) |
| `SheetMetalHem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_007.rs#L137) |
| `SheetMetalLip` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_007.rs#L190) |
| `SheetMetalLoftedFlange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_007.rs#L229) |
| `SheetMetalPunch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_007.rs#L274) |
| `SheetMetalRefold` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_007.rs#L325) |
| `SheetMetalRip` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_007.rs#L335) |
| `SheetMetalUnfold` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_007.rs#L398) |
| `Shell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_007.rs#L408) |
| `ShellFaceThickness` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_007.rs#L448) |
| `Simplify` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_008.rs#L9) |
| `SnapFit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_008.rs#L32) |
| `Split` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_008.rs#L53) |
| `SplitSolid` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_008.rs#L66) |
| `Stitch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_008.rs#L121) |
| `SurfaceOffset` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_008.rs#L144) |
| `Sweep` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_008.rs#L157) |
| `SweepTwistStation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_008.rs#L263) |
| `Thicken` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_008.rs#L277) |
| `Thread` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_008.rs#L332) |
| `ToleranceFrame` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_008.rs#L392) |
| `Trim` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_008.rs#L409) |
| `Unwrap` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_009.rs#L9) |

## Client methods

Rust methods take a reference to the canonical request DTO. Methods without a request body take no argument.

| Group | Rust method | Wire constant |
| --- | --- | --- |
| `AddIns` | `activate` | `METHOD_ADD_INS_ACTIVATE` |
| `AddIns` | `call_automation` | `METHOD_ADD_INS_CALL_AUTOMATION` |
| `AddIns` | `deactivate` | `METHOD_ADD_INS_DEACTIVATE` |
| `AddIns` | `get` | `METHOD_ADD_INS_GET` |
| `AddIns` | `list` | `METHOD_ADD_INS_LIST` |
| `AddIns` | `set_load_behavior` | `METHOD_ADD_INS_SET_LOAD_BEHAVIOR` |
| `Analysis` | `mass_properties` | `METHOD_ANALYSIS_MASS_PROPERTIES` |
| `Analysis` | `measure` | `METHOD_ANALYSIS_MEASURE` |
| `Analysis` | `model_health` | `METHOD_ANALYSIS_MODEL_HEALTH` |
| `Appearances` | `assign` | `METHOD_MODEL_ASSIGN_APPEARANCE` |
| `Appearances` | `create` | `METHOD_APPEARANCES_CREATE` |
| `Appearances` | `get` | `METHOD_APPEARANCES_GET` |
| `Appearances` | `list` | `METHOD_APPEARANCES_LIST` |
| `Appearances` | `update` | `METHOD_APPEARANCES_UPDATE` |
| `Application` | `api_version` | `METHOD_APPLICATION_API_VERSION` |
| `Application` | `hud_options` | `METHOD_APPLICATION_GET_HUD_OPTIONS` |
| `Application` | `set_hud_options` | `METHOD_APPLICATION_SET_HUD_OPTIONS` |
| `Assembly` | `add_virtual` | `METHOD_ASSEMBLY_ADD_VIRTUAL` |
| `Assembly` | `bom_export` | `METHOD_ASSEMBLY_BOM_EXPORT` |
| `Assembly` | `bom_view` | `METHOD_ASSEMBLY_BOM_VIEW` |
| `AssemblyConstraints` | `add_angle` | `METHOD_ASSEMBLY_CONSTRAINTS_ADD_ANGLE` |
| `AssemblyConstraints` | `add_custom` | `METHOD_ASSEMBLY_CONSTRAINTS_ADD_CUSTOM` |
| `AssemblyConstraints` | `add_flush` | `METHOD_ASSEMBLY_CONSTRAINTS_ADD_FLUSH` |
| `AssemblyConstraints` | `add_insert` | `METHOD_ASSEMBLY_CONSTRAINTS_ADD_INSERT` |
| `AssemblyConstraints` | `add_mate` | `METHOD_ASSEMBLY_CONSTRAINTS_ADD_MATE` |
| `AssemblyConstraints` | `add_rotate_rotate` | `METHOD_ASSEMBLY_CONSTRAINTS_ADD_ROTATE_ROTATE` |
| `AssemblyConstraints` | `add_rotate_translate` | `METHOD_ASSEMBLY_CONSTRAINTS_ADD_ROTATE_TRANSLATE` |
| `AssemblyConstraints` | `add_symmetry` | `METHOD_ASSEMBLY_CONSTRAINTS_ADD_SYMMETRY` |
| `AssemblyConstraints` | `add_tangent` | `METHOD_ASSEMBLY_CONSTRAINTS_ADD_TANGENT` |
| `AssemblyConstraints` | `add_transitional` | `METHOD_ASSEMBLY_CONSTRAINTS_ADD_TRANSITIONAL` |
| `AssemblyConstraints` | `add_translate_translate` | `METHOD_ASSEMBLY_CONSTRAINTS_ADD_TRANSLATE_TRANSLATE` |
| `AssemblyConstraints` | `delete` | `METHOD_ASSEMBLY_CONSTRAINTS_DELETE` |
| `AssemblyConstraints` | `health` | `METHOD_ASSEMBLY_CONSTRAINTS_HEALTH` |
| `AssemblyConstraints` | `list` | `METHOD_ASSEMBLY_CONSTRAINTS_LIST` |
| `AssemblyConstraints` | `set_limits` | `METHOD_ASSEMBLY_CONSTRAINTS_SET_LIMITS` |
| `AssemblyConstraints` | `snap` | `METHOD_ASSEMBLY_CONSTRAINTS_SNAP` |
| `AssemblyConstraints` | `solve` | `METHOD_ASSEMBLY_CONSTRAINTS_SOLVE` |
| `Assembly` | `copy` | `METHOD_ASSEMBLY_COPY` |
| `Assembly` | `derive_break_link` | `METHOD_ASSEMBLY_DERIVE_BREAK_LINK` |
| `Assembly` | `derive_create` | `METHOD_ASSEMBLY_DERIVE_CREATE` |
| `Assembly` | `derive_status` | `METHOD_ASSEMBLY_DERIVE_STATUS` |
| `Assembly` | `derive_update` | `METHOD_ASSEMBLY_DERIVE_UPDATE` |
| `AssemblyDrive` | `preview` | `METHOD_ASSEMBLY_DRIVE_PREVIEW` |
| `AssemblyFeatures` | `add` | `METHOD_ASSEMBLY_FEATURES_ADD` |
| `AssemblyFeatures` | `add_chamfer` | `METHOD_ASSEMBLY_FEATURES_ADD_CHAMFER` |
| `AssemblyFeatures` | `add_extrude` | `METHOD_ASSEMBLY_FEATURES_ADD_EXTRUDE` |
| `AssemblyFeatures` | `add_fillet` | `METHOD_ASSEMBLY_FEATURES_ADD_FILLET` |
| `AssemblyFeatures` | `add_hole` | `METHOD_ASSEMBLY_FEATURES_ADD_HOLE` |
| `AssemblyFeatures` | `add_move_face` | `METHOD_ASSEMBLY_FEATURES_ADD_MOVE_FACE` |
| `AssemblyFeatures` | `add_proxy_cut` | `METHOD_ASSEMBLY_FEATURES_ADD_PROXY_CUT` |
| `AssemblyFeatures` | `add_revolve` | `METHOD_ASSEMBLY_FEATURES_ADD_REVOLVE` |
| `AssemblyFeatures` | `add_sweep` | `METHOD_ASSEMBLY_FEATURES_ADD_SWEEP` |
| `AssemblyFeatures` | `edit` | `METHOD_ASSEMBLY_FEATURES_EDIT` |
| `AssemblyFeatures` | `get_end_of_features` | `METHOD_ASSEMBLY_GET_END_OF_FEATURES` |
| `AssemblyFeatures` | `list` | `METHOD_ASSEMBLY_FEATURES_LIST` |
| `AssemblyFeatures` | `set_end_of_features` | `METHOD_ASSEMBLY_SET_END_OF_FEATURES` |
| `AssemblyFeatures` | `set_participant_paths` | `METHOD_ASSEMBLY_FEATURES_SET_PARTICIPANT_PATHS` |
| `AssemblyFeatures` | `set_participants` | `METHOD_ASSEMBLY_FEATURES_SET_PARTICIPANTS` |
| `AssemblyFeatures` | `set_suppressed` | `METHOD_ASSEMBLY_FEATURES_SET_SUPPRESSED` |
| `Assembly` | `ground` | `METHOD_ASSEMBLY_GROUND` |
| `AssemblyJoints` | `add_ball` | `METHOD_ASSEMBLY_JOINTS_ADD_BALL` |
| `AssemblyJoints` | `add_cylindrical` | `METHOD_ASSEMBLY_JOINTS_ADD_CYLINDRICAL` |
| `AssemblyJoints` | `add_planar` | `METHOD_ASSEMBLY_JOINTS_ADD_PLANAR` |
| `AssemblyJoints` | `add_rigid` | `METHOD_ASSEMBLY_JOINTS_ADD_RIGID` |
| `AssemblyJoints` | `add_rotational` | `METHOD_ASSEMBLY_JOINTS_ADD_ROTATIONAL` |
| `AssemblyJoints` | `add_slider` | `METHOD_ASSEMBLY_JOINTS_ADD_SLIDER` |
| `AssemblyJoints` | `delete` | `METHOD_ASSEMBLY_JOINTS_DELETE` |
| `AssemblyJoints` | `list` | `METHOD_ASSEMBLY_JOINTS_LIST` |
| `AssemblyJoints` | `set_flip` | `METHOD_ASSEMBLY_JOINTS_SET_FLIP` |
| `AssemblyJoints` | `set_limits` | `METHOD_ASSEMBLY_JOINTS_SET_LIMITS` |
| `AssemblyJoints` | `set_origin` | `METHOD_ASSEMBLY_JOINTS_SET_ORIGIN` |
| `AssemblyJoints` | `set_state` | `METHOD_ASSEMBLY_JOINTS_SET_STATE` |
| `Assembly` | `mirror` | `METHOD_ASSEMBLY_MIRROR` |
| `Assembly` | `mirror_into_part` | `METHOD_ASSEMBLY_MIRROR_INTO_PART` |
| `Assembly` | `occurrences` | `METHOD_ASSEMBLY_OCCURRENCES` |
| `Assembly` | `options` | `METHOD_ASSEMBLY_OPTIONS_GET` |
| `Assembly` | `pattern_create` | `METHOD_ASSEMBLY_PATTERN_CREATE` |
| `Assembly` | `pattern_delete` | `METHOD_ASSEMBLY_PATTERN_DELETE` |
| `Assembly` | `pattern_element_reposition` | `METHOD_ASSEMBLY_PATTERN_ELEMENT_REPOSITION` |
| `Assembly` | `pattern_element_set_suppressed` | `METHOD_ASSEMBLY_PATTERN_ELEMENT_SUPPRESS` |
| `Assembly` | `pattern_list` | `METHOD_ASSEMBLY_PATTERN_LIST` |
| `Assembly` | `pattern_set_suppressed` | `METHOD_ASSEMBLY_PATTERN_SET_SUPPRESSED` |
| `Assembly` | `place` | `METHOD_ASSEMBLY_PLACE` |
| `Assembly` | `place_by_definition` | `METHOD_ASSEMBLY_PLACE_BY_DEFINITION` |
| `Assembly` | `place_by_definition_batch` | `METHOD_ASSEMBLY_PLACE_BY_DEFINITION_BATCH` |
| `Assembly` | `remove` | `METHOD_ASSEMBLY_REMOVE` |
| `Assembly` | `replace` | `METHOD_ASSEMBLY_REPLACE` |
| `Assembly` | `set_bom_structure` | `METHOD_ASSEMBLY_SET_BOM_STRUCTURE` |
| `Assembly` | `set_flexible` | `METHOD_ASSEMBLY_SET_FLEXIBLE` |
| `Assembly` | `set_flexible_child` | `METHOD_ASSEMBLY_SET_FLEXIBLE_CHILD` |
| `Assembly` | `set_occurrence_state` | `METHOD_ASSEMBLY_SET_OCCURRENCE_STATE` |
| `Assembly` | `set_options` | `METHOD_ASSEMBLY_OPTIONS_SET` |
| `Assembly` | `set_visible` | `METHOD_ASSEMBLY_SET_VISIBLE` |
| `Assembly` | `shrinkwrap_create` | `METHOD_ASSEMBLY_SHRINKWRAP_CREATE` |
| `Assembly` | `substitute` | `METHOD_ASSEMBLY_SUBSTITUTE` |
| `Assembly` | `suppress` | `METHOD_ASSEMBLY_SUPPRESS` |
| `Assembly` | `transform` | `METHOD_ASSEMBLY_TRANSFORM` |
| `Attributes` | `delete_on` | `METHOD_ATTRIBUTES_DELETE` |
| `Attributes` | `find` | `METHOD_ATTRIBUTES_FIND` |
| `Attributes` | `get_on` | `METHOD_ATTRIBUTES_GET` |
| `Attributes` | `list` | `METHOD_ATTRIBUTES_LIST` |
| `Attributes` | `list_all` | `METHOD_ATTRIBUTES_LIST` |
| `Attributes` | `list_on` | `METHOD_ATTRIBUTES_LIST` |
| `Attributes` | `list_sets` | `METHOD_ATTRIBUTES_LIST_SETS` |
| `Attributes` | `set_on` | `METHOD_ATTRIBUTES_SET` |
| `Body` | `bind_transient_key` | `METHOD_BODY_BIND_TRANSIENT_KEY` |
| `Body` | `calculate_facets` | `METHOD_BODY_CALCULATE_FACETS` |
| `Body` | `calculate_strokes` | `METHOD_BODY_CALCULATE_STROKES` |
| `Body` | `convexity_edges` | `METHOD_BODY_CONVEXITY_EDGES` |
| `Body` | `delete` | `METHOD_BODY_DELETE` |
| `Body` | `existing_facets` | `METHOD_BODY_EXISTING_FACETS` |
| `Body` | `existing_strokes` | `METHOD_BODY_EXISTING_STROKES` |
| `Body` | `face_calculate_facets` | `METHOD_FACE_CALCULATE_FACETS` |
| `Body` | `face_calculate_strokes` | `METHOD_FACE_CALCULATE_STROKES` |
| `Body` | `face_evaluate` | `METHOD_BODY_FACE_EVALUATE` |
| `Body` | `facet_tolerances` | `METHOD_BODY_FACET_TOLERANCES` |
| `Body` | `find_using_ray` | `METHOD_BODY_FIND_USING_RAY` |
| `Body` | `is_point_inside` | `METHOD_BODY_IS_POINT_INSIDE` |
| `Body` | `list` | `METHOD_BODY_LIST` |
| `Body` | `locate_using_point` | `METHOD_BODY_LOCATE_USING_POINT` |
| `Body` | `minimum_distance` | `METHOD_BODY_MINIMUM_DISTANCE` |
| `Body` | `offset_planar_wire` | `METHOD_WIRE_OFFSET_PLANAR` |
| `Body` | `physical_properties` | `METHOD_BODY_PHYSICAL_PROPS` |
| `Body` | `range_box` | `METHOD_BODY_RANGE_BOX` |
| `Body` | `rename` | `METHOD_BODY_RENAME` |
| `Body` | `set_visible` | `METHOD_BODY_SET_VISIBLE` |
| `Body` | `shells` | `METHOD_BODY_SHELLS` |
| `Body` | `stroke_tolerances` | `METHOD_BODY_STROKE_TOLERANCES` |
| `Body` | `validate` | `METHOD_BODY_VALIDATE` |
| `Body` | `wires` | `METHOD_BODY_WIRES` |
| `Browser` | `delete_pane` | `METHOD_BROWSER_DELETE_PANE` |
| `Browser` | `list_panes` | `METHOD_BROWSER_LIST_PANES` |
| `Browser` | `set_pane` | `METHOD_BROWSER_SET_PANE` |
| `ClientApplications` | `list` | `METHOD_CLIENT_APPS_LIST` |
| `ClientApplications` | `register` | `METHOD_CLIENT_APPS_REGISTER` |
| `ClientApplications` | `unregister` | `METHOD_CLIENT_APPS_UNREGISTER` |
| `Client` | `export_dxf` | `METHOD_EXPORT_DXF` |
| `Client` | `import_dwg` | `METHOD_IMPORT_DWG` |
| `Client` | `import_dxf` | `METHOD_IMPORT_DXF` |
| `Client` | `import_pdf` | `METHOD_IMPORT_PDF` |
| `ColorSchemes` | `active` | `METHOD_COLOR_SCHEMES_GET_ACTIVE` |
| `ColorSchemes` | `list` | `METHOD_COLOR_SCHEMES_LIST` |
| `ColorSchemes` | `set_active` | `METHOD_COLOR_SCHEMES_SET_ACTIVE` |
| `Commands` | `create` | `METHOD_COMMANDS_CREATE` |
| `Commands` | `execute` | `METHOD_COMMANDS_EXECUTE` |
| `Commands` | `list` | `METHOD_COMMANDS_LIST` |
| `Commands` | `set_state` | `METHOD_COMMANDS_SET_STATE` |
| `Commands` | `submit_line` | `METHOD_COMMAND_LINE_SUBMIT` |
| `Constrain` | `add` | `METHOD_SKETCH_ADD_CONSTRAINT` |
| `Constrain` | `add_with` | `METHOD_SKETCH_ADD_CONSTRAINT` |
| `Constrain` | `delete` | `METHOD_SKETCH_DELETE_CONSTRAINT` |
| `ContactSets` | `add_member` | `METHOD_CONTACT_SETS_ADD_MEMBER` |
| `ContactSets` | `create` | `METHOD_CONTACT_SETS_CREATE` |
| `ContactSets` | `delete` | `METHOD_CONTACT_SETS_DELETE` |
| `ContactSets` | `list` | `METHOD_CONTACT_SETS_LIST` |
| `ContactSets` | `remove_member` | `METHOD_CONTACT_SETS_REMOVE_MEMBER` |
| `ContactSolver` | `set_enabled` | `METHOD_CONTACT_SOLVER_SET_ENABLED` |
| `ContactSolver` | `status` | `METHOD_CONTACT_SOLVER_STATUS` |
| `DSJoints` | `add` | `METHOD_DS_JOINTS_ADD` |
| `DSJoints` | `delete` | `METHOD_DS_JOINTS_DELETE` |
| `DSJoints` | `list` | `METHOD_DS_JOINTS_LIST` |
| `DSJoints` | `set_imposed_motion` | `METHOD_DS_JOINTS_SET_IMPOSED_MOTION` |
| `DesignReps` | `activate` | `METHOD_DESIGN_REPS_ACTIVATE` |
| `DesignReps` | `add_section` | `METHOD_DESIGN_REPS_ADD_SECTION` |
| `DesignReps` | `capture` | `METHOD_DESIGN_REPS_CAPTURE` |
| `DesignReps` | `delete` | `METHOD_DESIGN_REPS_DELETE` |
| `DesignReps` | `list` | `METHOD_DESIGN_REPS_LIST` |
| `DesignReps` | `set_appearance` | `METHOD_DESIGN_REPS_SET_APPEARANCE` |
| `DesignReps` | `set_visibility` | `METHOD_DESIGN_REPS_SET_VISIBILITY` |
| `Diagnostics` | `tail` | `METHOD_LOGS_TAIL` |
| `Dialogs` | `close_web_dialog` | `METHOD_DIALOGS_CLOSE_WEB_DIALOG` |
| `Dialogs` | `list_web_views` | `METHOD_DIALOGS_LIST_WEB_VIEWS` |
| `Dialogs` | `show_file_dialog` | `METHOD_DIALOGS_SHOW_FILE_DIALOG` |
| `Dialogs` | `show_web_dialog` | `METHOD_DIALOGS_SHOW_WEB_DIALOG` |
| `Dimension` | `add` | `METHOD_SKETCH_ADD_DIMENSION` |
| `Dimension` | `add_with` | `METHOD_SKETCH_ADD_DIMENSION` |
| `Dimension` | `delete` | `METHOD_SKETCH_DELETE_DIMENSION` |
| `Dimension` | `move_` | `METHOD_SKETCH_MOVE_DIMENSION` |
| `Dimension` | `edit` | `METHOD_SKETCH_DRIVE_DIMENSION` |
| `Display` | `options` | `METHOD_DISPLAY_GET_OPTIONS` |
| `Display` | `set_options` | `METHOD_DISPLAY_SET_OPTIONS` |
| `Display` | `set_settings` | `METHOD_DOCUMENT_SET_DISPLAY_SETTINGS` |
| `Display` | `settings` | `METHOD_DOCUMENT_GET_DISPLAY_SETTINGS` |
| `DockableWindows` | `delete` | `METHOD_DOCKABLE_WINDOWS_DELETE` |
| `DockableWindows` | `list` | `METHOD_DOCKABLE_WINDOWS_LIST` |
| `DockableWindows` | `set` | `METHOD_DOCKABLE_WINDOWS_SET` |
| `DockableWindows` | `set_references` | `METHOD_DOCKABLE_WINDOWS_SET_REFERENCES` |
| `DockableWindows` | `set_value` | `METHOD_DOCKABLE_WINDOWS_SET_VALUE` |
| `DockableWindows` | `set_visible` | `METHOD_DOCKABLE_WINDOWS_SET_VISIBLE` |
| `Documents` | `activate` | `METHOD_DOCUMENTS_ACTIVATE` |
| `Documents` | `add_attachment` | `METHOD_DOCUMENTS_ADD_ATTACHMENT` |
| `Documents` | `add_interest` | `METHOD_DOCUMENTS_ADD_INTEREST` |
| `Documents` | `attachments` | `METHOD_DOCUMENTS_LIST_ATTACHMENTS` |
| `Documents` | `batch_save` | `METHOD_DOCUMENTS_BATCH_SAVE` |
| `Documents` | `close` | `METHOD_DOCUMENTS_CLOSE` |
| `Documents` | `close_all` | `METHOD_DOCUMENTS_CLOSE_ALL` |
| `Documents` | `create` | `METHOD_DOCUMENTS_CREATE` |
| `Documents` | `export` | `METHOD_DOCUMENTS_EXPORT` |
| `Documents` | `file_references` | `METHOD_DOCUMENTS_LIST_FILE_REFERENCES` |
| `Documents` | `get_end_of_part` | `METHOD_DOCUMENT_GET_END_OF_PART` |
| `Documents` | `get_property` | `METHOD_DOCUMENTS_GET_PROPERTY` |
| `Documents` | `get_sketch_settings` | `METHOD_DOCUMENT_GET_SKETCH_SETTINGS` |
| `Documents` | `get_units` | `METHOD_DOCUMENTS_GET_UNITS` |
| `Documents` | `has_interest` | `METHOD_DOCUMENTS_HAS_INTEREST` |
| `Documents` | `import` | `METHOD_DOCUMENTS_IMPORT` |
| `Documents` | `interests` | `METHOD_DOCUMENTS_LIST_INTERESTS` |
| `Documents` | `list` | `METHOD_DOCUMENTS_LIST` |
| `Documents` | `list_properties` | `METHOD_DOCUMENTS_LIST_PROPERTIES` |
| `Documents` | `open` | `METHOD_DOCUMENTS_OPEN` |
| `Documents` | `rebuild` | `METHOD_DOCUMENTS_REBUILD` |
| `Documents` | `register_sub_type` | `METHOD_DOCUMENTS_REGISTER_SUB_TYPE` |
| `Documents` | `remove_attachment` | `METHOD_DOCUMENTS_REMOVE_ATTACHMENT` |
| `Documents` | `remove_interest` | `METHOD_DOCUMENTS_REMOVE_INTEREST` |
| `Documents` | `requires_update` | `METHOD_DOCUMENTS_REQUIRES_UPDATE` |
| `Documents` | `save` | `METHOD_DOCUMENTS_SAVE` |
| `Documents` | `save_as` | `METHOD_DOCUMENTS_SAVE_AS` |
| `Documents` | `save_copy_as` | `METHOD_DOCUMENTS_SAVE_COPY_AS` |
| `Documents` | `set_end_of_part` | `METHOD_DOCUMENT_SET_END_OF_PART` |
| `Documents` | `set_property` | `METHOD_DOCUMENTS_SET_PROPERTY` |
| `Documents` | `set_sketch_settings` | `METHOD_DOCUMENT_SET_SKETCH_SETTINGS` |
| `Documents` | `set_units` | `METHOD_DOCUMENTS_SET_UNITS` |
| `Documents` | `sub_types` | `METHOD_DOCUMENTS_LIST_SUB_TYPES` |
| `Documents` | `update` | `METHOD_DOCUMENTS_UPDATE` |
| `Drawing` | `add_default_border` | `METHOD_DRAWING_ADD_DEFAULT_BORDER` |
| `Drawing` | `add_sheet` | `METHOD_DRAWING_ADD_SHEET` |
| `Drawing` | `add_sheet_using_format` | `METHOD_DRAWING_ADD_SHEET_USING_FORMAT` |
| `DrawingAnnotations` | `add_balloon` | `METHOD_DRAWING_ANNOTATIONS_ADD_BALLOON` |
| `DrawingAnnotations` | `add_bend_note` | `METHOD_DRAWING_ANNOTATIONS_ADD_BEND_NOTE` |
| `DrawingAnnotations` | `add_center_marks` | `METHOD_DRAWING_ANNOTATIONS_ADD_CENTER_MARKS` |
| `DrawingAnnotations` | `add_centerlines` | `METHOD_DRAWING_ANNOTATIONS_ADD_CENTERLINES` |
| `DrawingAnnotations` | `add_chamfer_note` | `METHOD_DRAWING_ANNOTATIONS_ADD_CHAMFER_NOTE` |
| `DrawingAnnotations` | `add_co_g_marker` | `METHOD_DRAWING_ANNOTATIONS_ADD_CO_G` |
| `DrawingAnnotations` | `add_custom_table` | `METHOD_DRAWING_ANNOTATIONS_ADD_CUSTOM_TABLE` |
| `DrawingAnnotations` | `add_datum_feature` | `METHOD_DRAWING_ANNOTATIONS_ADD_DATUM` |
| `DrawingAnnotations` | `add_feature_control_frame` | `METHOD_DRAWING_ANNOTATIONS_ADD_FCF` |
| `DrawingAnnotations` | `add_hole_notes` | `METHOD_DRAWING_ANNOTATIONS_ADD_HOLE_NOTES` |
| `DrawingAnnotations` | `add_hole_table` | `METHOD_DRAWING_ANNOTATIONS_ADD_HOLE_TABLE` |
| `DrawingAnnotations` | `add_note` | `METHOD_DRAWING_ANNOTATIONS_ADD_NOTE` |
| `DrawingAnnotations` | `add_parts_list` | `METHOD_DRAWING_ANNOTATIONS_ADD_PARTS_LIST` |
| `DrawingAnnotations` | `add_revision_cloud` | `METHOD_DRAWING_ANNOTATIONS_ADD_REVISION_CLOUD` |
| `DrawingAnnotations` | `add_revision_table` | `METHOD_DRAWING_ANNOTATIONS_ADD_REV_TABLE` |
| `DrawingAnnotations` | `add_revision_tag` | `METHOD_DRAWING_ANNOTATIONS_ADD_REV_TAG` |
| `DrawingAnnotations` | `add_surface_texture` | `METHOD_DRAWING_ANNOTATIONS_ADD_SURFACE_TEXT` |
| `DrawingAnnotations` | `delete` | `METHOD_DRAWING_ANNOTATIONS_DELETE` |
| `DrawingAnnotations` | `list` | `METHOD_DRAWING_ANNOTATIONS_LIST` |
| `Drawing` | `define_sheet_format` | `METHOD_DRAWING_DEFINE_SHEET_FORMAT` |
| `DrawingDimensions` | `add_angular` | `METHOD_DRAWING_DIMENSIONS_ADD_ANGULAR` |
| `DrawingDimensions` | `add_arc_length` | `METHOD_DRAWING_DIMENSIONS_ADD_ARC_LENGTH` |
| `DrawingDimensions` | `add_baseline` | `METHOD_DRAWING_DIMENSIONS_ADD_BASELINE` |
| `DrawingDimensions` | `add_chain` | `METHOD_DRAWING_DIMENSIONS_ADD_CHAIN` |
| `DrawingDimensions` | `add_linear` | `METHOD_DRAWING_DIMENSIONS_ADD_LINEAR` |
| `DrawingDimensions` | `add_ordinate` | `METHOD_DRAWING_DIMENSIONS_ADD_ORDINATE` |
| `DrawingDimensions` | `add_radial` | `METHOD_DRAWING_DIMENSIONS_ADD_RADIAL` |
| `DrawingDimensions` | `delete` | `METHOD_DRAWING_DIMENSIONS_DELETE` |
| `DrawingDimensions` | `list` | `METHOD_DRAWING_DIMENSIONS_LIST` |
| `DrawingDimensions` | `list_retrievable` | `METHOD_DRAWING_DIMENSIONS_LIST_RETRIEVABLE` |
| `DrawingDimensions` | `retrieve` | `METHOD_DRAWING_DIMENSIONS_RETRIEVE` |
| `DrawingDimensions` | `set_inspection` | `METHOD_DRAWING_DIMENSIONS_SET_INSPECTION` |
| `DrawingDimensions` | `set_text_style` | `METHOD_DRAWING_DIMENSIONS_SET_TEXT_STYLE` |
| `DrawingDimensions` | `set_tolerance` | `METHOD_DRAWING_DIMENSIONS_SET_TOLERANCE` |
| `Drawing` | `export_dxf` | `METHOD_DRAWING_EXPORT_DXF` |
| `Drawing` | `list_sheets` | `METHOD_DRAWING_LIST_SHEETS` |
| `Drawing` | `remove_sheet` | `METHOD_DRAWING_REMOVE_SHEET` |
| `Drawing` | `set_active_sheet` | `METHOD_DRAWING_SET_ACTIVE_SHEET` |
| `Drawing` | `set_model_reference` | `METHOD_DRAWING_SET_MODEL_REFERENCE` |
| `Drawing` | `set_sheet_revision` | `METHOD_DRAWING_SET_SHEET_REVISION` |
| `Drawing` | `set_title_block` | `METHOD_DRAWING_SET_TITLE_BLOCK` |
| `DrawingSketches` | `add` | `METHOD_DRAWING_SKETCHES_ADD` |
| `DrawingSketches` | `add_entity` | `METHOD_DRAWING_SKETCHES_ADD_ENTITY` |
| `DrawingSketches` | `add_hatch_region` | `METHOD_DRAWING_SKETCHES_ADD_HATCH` |
| `DrawingSketches` | `list` | `METHOD_DRAWING_SKETCHES_LIST` |
| `DrawingStyles` | `get_active_style` | `METHOD_DRAWING_STYLES_GET_ACTIVE_STYLE` |
| `DrawingStyles` | `list_standards` | `METHOD_DRAWING_STYLES_LIST_STANDARDS` |
| `DrawingStyles` | `set_standard` | `METHOD_DRAWING_STYLES_SET_STANDARD` |
| `Drawing` | `title_block_fields` | `METHOD_DRAWING_TITLE_BLOCK_FIELDS` |
| `DrawingViews` | `add_auxiliary` | `METHOD_DRAWING_VIEWS_ADD_AUXILIARY` |
| `DrawingViews` | `add_base` | `METHOD_DRAWING_VIEWS_ADD_BASE` |
| `DrawingViews` | `add_break` | `METHOD_DRAWING_VIEWS_ADD_BREAK` |
| `DrawingViews` | `add_breakout` | `METHOD_DRAWING_VIEWS_ADD_BREAKOUT` |
| `DrawingViews` | `add_crop` | `METHOD_DRAWING_VIEWS_ADD_CROP` |
| `DrawingViews` | `add_detail` | `METHOD_DRAWING_VIEWS_ADD_DETAIL` |
| `DrawingViews` | `add_draft` | `METHOD_DRAWING_VIEWS_ADD_DRAFT` |
| `DrawingViews` | `add_projected` | `METHOD_DRAWING_VIEWS_ADD_PROJECTED` |
| `DrawingViews` | `add_section` | `METHOD_DRAWING_VIEWS_ADD_SECTION` |
| `DrawingViews` | `add_slice` | `METHOD_DRAWING_VIEWS_ADD_SLICE` |
| `DrawingViews` | `align` | `METHOD_DRAWING_VIEWS_ALIGN` |
| `DrawingViews` | `curves` | `METHOD_DRAWING_VIEWS_CURVES` |
| `DrawingViews` | `delete` | `METHOD_DRAWING_VIEWS_DELETE` |
| `DrawingViews` | `list` | `METHOD_DRAWING_VIEWS_LIST` |
| `DrawingViews` | `remove_crop` | `METHOD_DRAWING_VIEWS_REMOVE_CROP` |
| `DrawingViews` | `rotate` | `METHOD_DRAWING_VIEWS_ROTATE` |
| `DrawingViews` | `set_display` | `METHOD_DRAWING_VIEWS_SET_DISPLAY` |
| `DrawingViews` | `set_label` | `METHOD_DRAWING_VIEWS_SET_LABEL` |
| `Environment` | `get` | `METHOD_ENVIRONMENT_GET` |
| `Environment` | `list_presets` | `METHOD_ENVIRONMENT_LIST_PRESETS` |
| `Environment` | `load_image` | `METHOD_ENVIRONMENT_LOAD_IMAGE` |
| `Environment` | `set` | `METHOD_ENVIRONMENT_SET` |
| `Features` | `add` | `METHOD_FEATURES_ADD` |
| `Features` | `delete` | `METHOD_FEATURES_DELETE` |
| `Features` | `edit` | `METHOD_FEATURES_EDIT` |
| `Features` | `get` | `METHOD_FEATURES_GET` |
| `Features` | `list` | `METHOD_FEATURES_LIST` |
| `Features` | `rename` | `METHOD_FEATURES_RENAME` |
| `Features` | `reorder` | `METHOD_FEATURES_REORDER` |
| `Features` | `set_suppressed` | `METHOD_FEATURES_SET_SUPPRESSED` |
| `Files` | `get` | `METHOD_FILES_GET` |
| `Files` | `references` | `METHOD_FILES_LIST_REFERENCES` |
| `Files` | `replace_reference` | `METHOD_FILES_REPLACE_REFERENCE` |
| `FlatPattern` | `activate_orientation` | `METHOD_FLAT_PATTERN_ACTIVATE_ORIENTATION` |
| `FlatPattern` | `add_centerline` | `METHOD_FLAT_PATTERN_ADD_CENTERLINE` |
| `FlatPattern` | `add_orientation` | `METHOD_FLAT_PATTERN_ADD_ORIENTATION` |
| `FlatPattern` | `delete_centerline` | `METHOD_FLAT_PATTERN_DELETE_CENTERLINE` |
| `FlatPattern` | `delete_orientation` | `METHOD_FLAT_PATTERN_DELETE_ORIENTATION` |
| `FlatPattern` | `edges_of_type` | `METHOD_FLAT_PATTERN_EDGES_OF_TYPE` |
| `FlatPattern` | `faces` | `METHOD_FLAT_PATTERN_FACES` |
| `FlatPattern` | `get_settings` | `METHOD_FLAT_PATTERN_GET_SETTINGS` |
| `FlatPattern` | `list_bend_order` | `METHOD_FLAT_PATTERN_LIST_BEND_ORDER` |
| `FlatPattern` | `list_centerlines` | `METHOD_FLAT_PATTERN_LIST_CENTERLINES` |
| `FlatPattern` | `list_orientations` | `METHOD_FLAT_PATTERN_LIST_ORIENTATIONS` |
| `FlatPattern` | `list_plates` | `METHOD_FLAT_PATTERN_LIST_PLATES` |
| `FlatPattern` | `list_punches` | `METHOD_FLAT_PATTERN_LIST_PUNCHES` |
| `FlatPattern` | `map_entity` | `METHOD_FLAT_PATTERN_MAP_ENTITY` |
| `FlatPattern` | `set_bend_order` | `METHOD_FLAT_PATTERN_SET_BEND_ORDER` |
| `FlatPattern` | `set_settings` | `METHOD_FLAT_PATTERN_SET_SETTINGS` |
| `Fonts` | `list` | `METHOD_FONTS_LIST` |
| `Freeform` | `crease_edges` | `METHOD_FREEFORM_CREASE_EDGES` |
| `Freeform` | `move_vertices` | `METHOD_FREEFORM_MOVE_VERTICES` |
| `Freeform` | `set_level` | `METHOD_FREEFORM_SET_LEVEL` |
| `Graphics` | `color_mappers` | `METHOD_CLIENT_GRAPHICS_LIST_MAPPERS` |
| `Graphics` | `delete` | `METHOD_CLIENT_GRAPHICS_DELETE` |
| `Graphics` | `list` | `METHOD_CLIENT_GRAPHICS_LIST` |
| `Graphics` | `register_color_mapper` | `METHOD_CLIENT_GRAPHICS_REGISTER_MAPPER` |
| `Graphics` | `set` | `METHOD_CLIENT_GRAPHICS_SET` |
| `Graphics` | `set_node_selectable` | `METHOD_GRAPHICS_NODE_SET_SELECTABLE` |
| `Graphics` | `set_node_transform` | `METHOD_GRAPHICS_NODE_SET_TRANSFORM` |
| `Graphics` | `set_node_visible` | `METHOD_GRAPHICS_NODE_SET_VISIBLE` |
| `Graphics` | `set_visible` | `METHOD_CLIENT_GRAPHICS_SET_VISIBLE` |
| `Help` | `display` | `METHOD_HELP_DISPLAY` |
| `Help` | `language_info` | `METHOD_LANGUAGE_INFO` |
| `Help` | `path` | `METHOD_HELP_PATH` |
| `Help` | `register_context` | `METHOD_HELP_REGISTER_CONTEXT` |
| `InteractionGraphics` | `clear` | `METHOD_INTERACTION_GRAPHICS_CLEAR` |
| `InteractionGraphics` | `update` | `METHOD_INTERACTION_GRAPHICS_UPDATE` |
| `Interaction` | `set_notice` | `METHOD_INTERACTION_SET_NOTICE` |
| `Interaction` | `state` | `METHOD_INTERACTION_STATE` |
| `Interference` | `analyze` | `METHOD_INTERFERENCE_ANALYZE` |
| `Keymap` | `export` | `METHOD_KEYMAP_EXPORT` |
| `Keymap` | `import` | `METHOD_KEYMAP_IMPORT` |
| `Keymap` | `list` | `METHOD_KEYMAP_LIST` |
| `Keymap` | `reset` | `METHOD_KEYMAP_RESET` |
| `Keymap` | `reset_all` | `METHOD_KEYMAP_RESET_ALL` |
| `Keymap` | `set_alias` | `METHOD_KEYMAP_SET_ALIAS` |
| `Keymap` | `set_chord` | `METHOD_KEYMAP_SET_CHORD` |
| `LODReps` | `activate` | `METHOD_LOD_REPS_ACTIVATE` |
| `LODReps` | `capture` | `METHOD_LOD_REPS_CAPTURE` |
| `LODReps` | `delete` | `METHOD_LOD_REPS_DELETE` |
| `LODReps` | `list` | `METHOD_LOD_REPS_LIST` |
| `LODReps` | `set_suppressed` | `METHOD_LOD_REPS_SET_SUPPRESSED` |
| `Lighting` | `add_light` | `METHOD_LIGHTING_ADD_LIGHT` |
| `Lighting` | `lights` | `METHOD_LIGHTING_LIST_LIGHTS` |
| `Lighting` | `list_styles` | `METHOD_LIGHTING_LIST_STYLES` |
| `Lighting` | `set_light` | `METHOD_LIGHTING_SET_LIGHT` |
| `Lighting` | `set_style` | `METHOD_LIGHTING_SET_STYLE` |
| `Lighting` | `style` | `METHOD_LIGHTING_GET_STYLE` |
| `Manipulators` | `remove` | `METHOD_MANIPULATORS_REMOVE` |
| `Manipulators` | `set` | `METHOD_MANIPULATORS_SET` |
| `Materials` | `assign` | `METHOD_MODEL_ASSIGN_MATERIAL` |
| `Materials` | `create` | `METHOD_MATERIALS_CREATE` |
| `Materials` | `get` | `METHOD_MATERIALS_GET` |
| `Materials` | `list` | `METHOD_MATERIALS_LIST` |
| `Materials` | `physical_properties` | `METHOD_MODEL_PHYSICAL_PROPERTIES` |
| `Materials` | `update` | `METHOD_MATERIALS_UPDATE` |
| `Messages` | `add_message` | `METHOD_ERRORS_ADD_MESSAGE` |
| `Messages` | `begin_section` | `METHOD_ERRORS_BEGIN_SECTION` |
| `Messages` | `clear` | `METHOD_ERRORS_CLEAR` |
| `Messages` | `end_section` | `METHOD_ERRORS_END_SECTION` |
| `Messages` | `list` | `METHOD_ERRORS_LIST` |
| `Messages` | `register_balloon_tip` | `METHOD_BALLOON_TIP_REGISTER` |
| `Messages` | `show` | `METHOD_ERRORS_SHOW` |
| `Messages` | `show_balloon_tip` | `METHOD_BALLOON_TIP_SHOW` |
| `Messages` | `show_prompt` | `METHOD_PROMPTS_SHOW` |
| `MiniToolbars` | `list` | `METHOD_MINI_TOOLBAR_LIST` |
| `MiniToolbars` | `remove` | `METHOD_MINI_TOOLBAR_REMOVE` |
| `MiniToolbars` | `set` | `METHOD_MINI_TOOLBAR_SET` |
| `MiniToolbars` | `update` | `METHOD_MINI_TOOLBAR_UPDATE` |
| `Model` | `add_highlight_items` | `METHOD_MODEL_HIGHLIGHT_SET_ADD_ITEMS` |
| `Model` | `clear_selection` | `METHOD_MODEL_CLEAR_SELECTION` |
| `Model` | `create_highlight_set` | `METHOD_MODEL_HIGHLIGHT_SET_CREATE` |
| `Model` | `delete_highlight_set` | `METHOD_MODEL_HIGHLIGHT_SET_DELETE` |
| `Model` | `deselect` | `METHOD_MODEL_DESELECT` |
| `Model` | `highlight_sets` | `METHOD_MODEL_HIGHLIGHT_SET_LIST` |
| `Model` | `reference_keys` | `METHOD_MODEL_REFERENCE_KEYS` |
| `Model` | `select` | `METHOD_MODEL_SELECT` |
| `Model` | `selection` | `METHOD_MODEL_SELECTION` |
| `Model` | `set_highlight_set_color` | `METHOD_MODEL_HIGHLIGHT_SET_SET_COLOR` |
| `ModelStates` | `activate` | `METHOD_MODEL_STATES_ACTIVATE` |
| `ModelStates` | `copy` | `METHOD_MODEL_STATES_COPY` |
| `ModelStates` | `create` | `METHOD_MODEL_STATES_CREATE` |
| `ModelStates` | `delete` | `METHOD_MODEL_STATES_DELETE` |
| `ModelStates` | `list` | `METHOD_MODEL_STATES_LIST` |
| `ModelStates` | `rename` | `METHOD_MODEL_STATES_RENAME` |
| `Model` | `tree` | `METHOD_MODEL_TREE` |
| `Options` | `groups` | `METHOD_OPTIONS_LIST_GROUPS` |
| `Options` | `set_display` | `METHOD_OPTIONS_SET_GROUP` |
| `Options` | `set_general` | `METHOD_OPTIONS_SET_GROUP` |
| `Options` | `set_part` | `METHOD_OPTIONS_SET_GROUP` |
| `Options` | `set_save` | `METHOD_OPTIONS_SET_GROUP` |
| `Options` | `set_sketch` | `METHOD_OPTIONS_SET_GROUP` |
| `Options` | `get_group` | `METHOD_OPTIONS_GET_GROUP` |
| `Parameters` | `add` | `METHOD_PARAMETERS_ADD` |
| `Parameters` | `add_derived_table` | `METHOD_PARAMETERS_DERIVED_TABLES_ADD` |
| `Parameters` | `add_group` | `METHOD_PARAMETERS_GROUPS_ADD` |
| `Parameters` | `add_group_member` | `METHOD_PARAMETERS_GROUPS_ADD_MEMBER` |
| `Parameters` | `convert` | `METHOD_PARAMETERS_CONVERT` |
| `Parameters` | `delete` | `METHOD_PARAMETERS_DELETE` |
| `Parameters` | `delete_derived_table` | `METHOD_PARAMETERS_DERIVED_TABLES_DELETE` |
| `Parameters` | `delete_group` | `METHOD_PARAMETERS_GROUPS_DELETE` |
| `Parameters` | `dependents` | `METHOD_PARAMETERS_DEPENDENTS` |
| `Parameters` | `driven_by` | `METHOD_PARAMETERS_DRIVEN_BY` |
| `Parameters` | `export` | `METHOD_PARAMETERS_EXPORT` |
| `Parameters` | `get` | `METHOD_PARAMETERS_GET` |
| `Parameters` | `get_detail` | `METHOD_PARAMETERS_GET_DETAIL` |
| `Parameters` | `get_settings` | `METHOD_PARAMETERS_GET_SETTINGS` |
| `Parameters` | `import` | `METHOD_PARAMETERS_IMPORT` |
| `Parameters` | `list` | `METHOD_PARAMETERS_LIST` |
| `Parameters` | `list_derived_tables` | `METHOD_PARAMETERS_DERIVED_TABLES_LIST` |
| `Parameters` | `list_groups` | `METHOD_PARAMETERS_GROUPS_LIST` |
| `Parameters` | `remove_group_member` | `METHOD_PARAMETERS_GROUPS_REMOVE_MEMBER` |
| `Parameters` | `rename` | `METHOD_PARAMETERS_RENAME` |
| `Parameters` | `set` | `METHOD_PARAMETERS_SET` |
| `Parameters` | `set_all_model_value_type` | `METHOD_PARAMETERS_SET_ALL_MODEL_VALUE_TYPE` |
| `Parameters` | `set_derived_table_linked` | `METHOD_PARAMETERS_DERIVED_TABLES_SET_LINKED` |
| `Parameters` | `set_expression_list` | `METHOD_PARAMETERS_SET_EXPRESSION_LIST` |
| `Parameters` | `set_group_display_name` | `METHOD_PARAMETERS_GROUPS_SET_DISPLAY_NAME` |
| `Parameters` | `set_settings` | `METHOD_PARAMETERS_SET_SETTINGS` |
| `Parameters` | `set_tolerance` | `METHOD_PARAMETERS_SET_TOLERANCE` |
| `Parameters` | `update` | `METHOD_PARAMETERS_UPDATE` |
| `Pattern` | `circular` | `METHOD_SKETCH_ADD_PATTERN` |
| `Pattern` | `rectangular` | `METHOD_SKETCH_ADD_PATTERN` |
| `PointClouds` | `add_crop` | `METHOD_POINT_CLOUDS_ADD_CROP` |
| `PointClouds` | `attach` | `METHOD_POINT_CLOUDS_ATTACH` |
| `PointClouds` | `delete` | `METHOD_POINT_CLOUDS_DELETE` |
| `PointClouds` | `delete_crop` | `METHOD_POINT_CLOUDS_DELETE_CROP` |
| `PointClouds` | `fit_plane` | `METHOD_POINT_CLOUDS_FIT_PLANE` |
| `PointClouds` | `from_model_space` | `METHOD_POINT_CLOUDS_FROM_MODEL_SPACE` |
| `PointClouds` | `get` | `METHOD_POINT_CLOUDS_GET` |
| `PointClouds` | `list` | `METHOD_POINT_CLOUDS_LIST` |
| `PointClouds` | `list_crops` | `METHOD_POINT_CLOUDS_LIST_CROPS` |
| `PointClouds` | `nearest_point` | `METHOD_POINT_CLOUDS_NEAREST_POINT` |
| `PointClouds` | `set_crop_active` | `METHOD_POINT_CLOUDS_SET_CROP_ACTIVE` |
| `PointClouds` | `set_density` | `METHOD_POINT_CLOUDS_SET_DENSITY` |
| `PointClouds` | `set_display_mode` | `METHOD_POINT_CLOUDS_SET_DISPLAY_MODE` |
| `PointClouds` | `set_scale` | `METHOD_POINT_CLOUDS_SET_SCALE` |
| `PointClouds` | `set_transform` | `METHOD_POINT_CLOUDS_SET_TRANSFORM` |
| `PointClouds` | `set_visible` | `METHOD_POINT_CLOUDS_SET_VISIBLE` |
| `PointClouds` | `to_model_space` | `METHOD_POINT_CLOUDS_TO_MODEL_SPACE` |
| `PositionalReps` | `activate` | `METHOD_POSITIONAL_REPS_ACTIVATE` |
| `PositionalReps` | `capture` | `METHOD_POSITIONAL_REPS_CAPTURE` |
| `PositionalReps` | `delete` | `METHOD_POSITIONAL_REPS_DELETE` |
| `PositionalReps` | `list` | `METHOD_POSITIONAL_REPS_LIST` |
| `PositionalReps` | `set_flexible` | `METHOD_POSITIONAL_REPS_SET_FLEXIBLE` |
| `PositionalReps` | `set_override` | `METHOD_POSITIONAL_REPS_SET_OVERRIDE` |
| `Progress` | `begin` | `METHOD_PROGRESS_BEGIN` |
| `Progress` | `end` | `METHOD_PROGRESS_END` |
| `Progress` | `update` | `METHOD_PROGRESS_UPDATE` |
| `Ribbon` | `environments` | `METHOD_UI_LIST_ENVIRONMENTS` |
| `Ribbon` | `list` | `METHOD_RIBBON_LIST` |
| `Scripts` | `run` | `METHOD_SCRIPT_RUN` |
| `SheetMetal` | `bend_allowance` | `METHOD_SHEET_METAL_BEND_ALLOWANCE` |
| `SheetMetal` | `bends` | `METHOD_SHEET_METAL_BENDS` |
| `SheetMetal` | `get_style` | `METHOD_SHEET_METAL_GET_STYLE` |
| `SheetMetal` | `set_style` | `METHOD_SHEET_METAL_SET_STYLE` |
| `SheetMetal` | `unfold` | `METHOD_SHEET_METAL_UNFOLD` |
| `Sketch3D` | `add_constraint` | `METHOD_SKETCH3_D_ADD_CONSTRAINT` |
| `Sketch3D` | `add_dimension` | `METHOD_SKETCH3_D_ADD_DIMENSION` |
| `Sketch3D` | `add_entity` | `METHOD_SKETCH3_D_ADD_ENTITY` |
| `Sketch3D` | `add_surface_curve` | `METHOD_SKETCH3_D_ADD_SURFACE_CURVE` |
| `Sketch3D` | `constraint_status` | `METHOD_SKETCH3_D_CONSTRAINT_STATUS` |
| `Sketch3D` | `constraints` | `METHOD_SKETCH3_D_CONSTRAINTS` |
| `Sketch3D` | `create` | `METHOD_SKETCH3_D_CREATE` |
| `Sketch3D` | `delete` | `METHOD_SKETCH3_D_DELETE` |
| `Sketch3D` | `delete_constraint` | `METHOD_SKETCH3_D_DELETE_CONSTRAINT` |
| `Sketch3D` | `dimensions` | `METHOD_SKETCH3_D_DIMENSIONS` |
| `Sketch3D` | `drive_dimension` | `METHOD_SKETCH3_D_DRIVE_DIMENSION` |
| `Sketch3D` | `edit` | `METHOD_SKETCH3_D_EDIT` |
| `Sketch3D` | `edit_helix_definition` | `METHOD_SKETCH3_D_EDIT_HELIX` |
| `Sketch3D` | `entities` | `METHOD_SKETCH3_D_ENTITIES` |
| `Sketch3D` | `exit_edit` | `METHOD_SKETCH3_D_EXIT_EDIT` |
| `Sketch3D` | `get` | `METHOD_SKETCH3_D_GET` |
| `Sketch3D` | `include` | `METHOD_SKETCH3_D_INCLUDE` |
| `Sketch3D` | `include_sketch` | `METHOD_SKETCH3_D_INCLUDE_SKETCH` |
| `Sketch3D` | `list` | `METHOD_SKETCH3_D_LIST` |
| `Sketch3D` | `paths` | `METHOD_SKETCH3_D_PATHS` |
| `Sketch3D` | `profiles` | `METHOD_SKETCH3_D_PROFILES` |
| `Sketch3D` | `reference_key` | `METHOD_SKETCH3_D_REFERENCE_KEY` |
| `Sketch3D` | `region_properties` | `METHOD_SKETCH3_D_REGION_PROPERTIES` |
| `Sketch3D` | `set_property` | `METHOD_SKETCH3_D_SET_PROPERTY` |
| `Sketch3D` | `set_spline_handle` | `METHOD_SKETCH3_D_SET_SPLINE_HANDLE` |
| `Sketch3D` | `solve` | `METHOD_SKETCH3_D_SOLVE` |
| `Sketch3D` | `transform` | `METHOD_SKETCH3_D_TRANSFORM` |
| `Sketch` | `add_block_instance` | `METHOD_SKETCH_ADD_BLOCK_INSTANCE` |
| `Sketch` | `add_entity` | `METHOD_SKETCH_ADD_ENTITY` |
| `Sketch` | `add_fill_region` | `METHOD_SKETCH_ADD_FILL_REGION` |
| `Sketch` | `add_image` | `METHOD_SKETCH_ADD_IMAGE` |
| `Sketch` | `add_text` | `METHOD_SKETCH_ADD_TEXT` |
| `Sketch` | `add_text_with` | `METHOD_SKETCH_ADD_TEXT` |
| `Sketch` | `auto_dimension` | `METHOD_SKETCH_AUTO_DIMENSION` |
| `Sketch` | `block_definitions` | `METHOD_SKETCH_BLOCK_DEFINITION_LIST` |
| `Sketch` | `block_instances` | `METHOD_SKETCH_LIST_BLOCK_INSTANCES` |
| `Sketch` | `constraint_status` | `METHOD_SKETCH_CONSTRAINT_STATUS` |
| `Sketch` | `constraints` | `METHOD_SKETCH_CONSTRAINTS` |
| `Sketch` | `copy_to` | `METHOD_SKETCH_COPY_TO` |
| `Sketch` | `create` | `METHOD_SKETCH_CREATE` |
| `Sketch` | `create_block_definition` | `METHOD_SKETCH_BLOCK_DEFINITION_CREATE` |
| `Sketch` | `delete` | `METHOD_SKETCH_DELETE` |
| `Sketch` | `delete_block_definition` | `METHOD_SKETCH_BLOCK_DEFINITION_DELETE` |
| `Sketch` | `dependents` | `METHOD_SKETCH_DEPENDENTS` |
| `Sketch` | `dimensions` | `METHOD_SKETCH_DIMENSIONS` |
| `Sketch` | `edit` | `METHOD_SKETCH_EDIT` |
| `Sketch` | `edit_text` | `METHOD_SKETCH_EDIT_TEXT` |
| `Sketch` | `entities` | `METHOD_SKETCH_ENTITIES` |
| `Sketch` | `entity_format` | `METHOD_SKETCH_GET_ENTITY_FORMAT` |
| `Sketch` | `exit_edit` | `METHOD_SKETCH_EXIT_EDIT` |
| `Sketch` | `format_modes` | `METHOD_SKETCH_GET_FORMAT_MODES` |
| `Sketch` | `get` | `METHOD_SKETCH_GET` |
| `Sketch` | `get_custom_line_type` | `METHOD_SKETCH_GET_CUSTOM_LINE_TYPE` |
| `Sketch` | `get_text` | `METHOD_SKETCH_GET_TEXT` |
| `Sketch` | `inference_options` | `METHOD_SKETCH_GET_INFERENCE_OPTIONS` |
| `Sketch` | `list` | `METHOD_SKETCH_LIST` |
| `Sketch` | `offset` | `METHOD_SKETCH_OFFSET` |
| `Sketch` | `offset_chain` | `METHOD_SKETCH_OFFSET` |
| `Sketch` | `profiles` | `METHOD_SKETCH_PROFILES` |
| `Sketch` | `project` | `METHOD_SKETCH_PROJECT` |
| `Sketch` | `project_cut_edges` | `METHOD_SKETCH_PROJECT_CUT_EDGES` |
| `Sketch` | `project_silhouette` | `METHOD_SKETCH_PROJECT_SILHOUETTE` |
| `Sketch` | `rectangle` | `METHOD_SKETCH_RECTANGLE` |
| `Sketch` | `reference_key` | `METHOD_SKETCH_REFERENCE_KEY` |
| `Sketch` | `region_properties` | `METHOD_SKETCH_REGION_PROPERTIES` |
| `Sketch` | `resolve_reference` | `METHOD_SKETCH_RESOLVE_REFERENCE` |
| `Sketch` | `set_custom_line_type` | `METHOD_SKETCH_SET_CUSTOM_LINE_TYPE` |
| `Sketch` | `set_entity_format` | `METHOD_SKETCH_SET_ENTITY_FORMAT` |
| `Sketch` | `set_format_modes` | `METHOD_SKETCH_SET_FORMAT_MODES` |
| `Sketch` | `set_inference_options` | `METHOD_SKETCH_SET_INFERENCE_OPTIONS` |
| `Sketch` | `set_property` | `METHOD_SKETCH_SET_PROPERTY` |
| `Sketch` | `set_spline_handle` | `METHOD_SKETCH_SET_SPLINE_HANDLE` |
| `Sketch` | `set_text_font` | `METHOD_SKETCH_SET_TEXT_FONT` |
| `Sketch` | `solve` | `METHOD_SKETCH_SOLVE` |
| `Sketch` | `transform` | `METHOD_SKETCH_TRANSFORM` |
| `Status` | `set_text` | `METHOD_STATUS_SET_TEXT` |
| `Status` | `text` | `METHOD_STATUS_GET_TEXT` |
| `Styles` | `delete` | `METHOD_STYLES_DELETE` |
| `Styles` | `get` | `METHOD_STYLES_GET` |
| `Styles` | `import_library` | `METHOD_STYLES_IMPORT_LIBRARY` |
| `Styles` | `libraries` | `METHOD_STYLES_LIST_LIBRARIES` |
| `Styles` | `list` | `METHOD_STYLES_LIST` |
| `Styles` | `set` | `METHOD_STYLES_SET` |
| `TaskPanels` | `close` | `METHOD_TASK_PANEL_CLOSE` |
| `TaskPanels` | `show` | `METHOD_TASK_PANEL_SHOW` |
| `Theme` | `active` | `METHOD_THEME_ACTIVE` |
| `Theme` | `list` | `METHOD_THEME_LIST` |
| `Threads` | `resolve` | `METHOD_THREADS_RESOLVE` |
| `Threads` | `table_query` | `METHOD_THREADS_TABLE_QUERY` |
| `Transactions` | `abort` | `METHOD_TRANSACTION_ABORT` |
| `Transactions` | `begin` | `METHOD_TRANSACTION_BEGIN` |
| `Transactions` | `end` | `METHOD_TRANSACTION_END` |
| `Transactions` | `history` | `METHOD_TRANSACTION_HISTORY` |
| `Transactions` | `jump_to` | `METHOD_TRANSACTION_JUMP_TO` |
| `Transactions` | `redo` | `METHOD_TRANSACTION_REDO` |
| `Transactions` | `state` | `METHOD_TRANSACTION_STATE` |
| `Transactions` | `undo` | `METHOD_TRANSACTION_UNDO` |
| `TransientBRep` | `copy` | `METHOD_BREP_COPY` |
| `TransientBRep` | `create_from_definition` | `METHOD_BREP_CREATE_FROM_DEFINITION` |
| `TransientBRep` | `create_intersection_with_plane` | `METHOD_BREP_SECTION_WITH_PLANE` |
| `TransientBRep` | `create_primitive` | `METHOD_BREP_CREATE_PRIMITIVE` |
| `TransientBRep` | `create_ruled_surface` | `METHOD_BREP_RULED_SURFACE` |
| `TransientBRep` | `create_silhouette_curve` | `METHOD_BREP_SILHOUETTE` |
| `TransientBRep` | `delete` | `METHOD_BREP_DELETE` |
| `TransientBRep` | `delete_faces` | `METHOD_BREP_DELETE_FACES` |
| `TransientBRep` | `describe` | `METHOD_BREP_DESCRIBE` |
| `TransientBRep` | `do_boolean` | `METHOD_BREP_BOOLEAN` |
| `TransientBRep` | `get_identical_bodies` | `METHOD_BREP_IDENTICAL_BODIES` |
| `TransientBRep` | `imprint_bodies` | `METHOD_BREP_IMPRINT` |
| `TransientBRep` | `list` | `METHOD_BREP_LIST` |
| `TransientBRep` | `offset_faces` | `METHOD_BREP_OFFSET_FACES` |
| `TransientBRep` | `transform` | `METHOD_BREP_TRANSFORM` |
| `Triad` | `get` | `METHOD_TRIAD_GET` |
| `Triad` | `hide` | `METHOD_TRIAD_HIDE` |
| `Triad` | `show` | `METHOD_TRIAD_SHOW` |
| `Triad` | `update` | `METHOD_TRIAD_UPDATE` |
| `UI` | `activate_environment` | `METHOD_UI_ACTIVATE_ENVIRONMENT` |
| `UI` | `marking_menu` | `METHOD_UI_GET_MARKING_MENU` |
| `UI` | `object_visibility` | `METHOD_UI_GET_OBJECT_VISIBILITY` |
| `UI` | `register_environment` | `METHOD_UI_REGISTER_ENVIRONMENT` |
| `UI` | `search` | `METHOD_UI_SEARCH` |
| `UI` | `set_context_menu` | `METHOD_UI_SET_CONTEXT_MENU` |
| `UI` | `set_marking_menu` | `METHOD_UI_SET_MARKING_MENU` |
| `UI` | `set_object_visibility` | `METHOD_UI_SET_OBJECT_VISIBILITY` |
| `Units` | `compatible_units` | `METHOD_UNITS_COMPATIBLE_UNITS` |
| `Units` | `convert` | `METHOD_UNITS_CONVERT` |
| `Units` | `get_database_units_from_expression` | `METHOD_UNITS_GET_DATABASE_UNITS_FROM_EXPRESSION` |
| `Units` | `get_driving_parameters` | `METHOD_UNITS_GET_DRIVING_PARAMETERS` |
| `Units` | `get_locale_corrected_expression` | `METHOD_UNITS_GET_LOCALE_CORRECTED_EXPRESSION` |
| `Units` | `get_precise_string_from_value` | `METHOD_UNITS_GET_PRECISE_STRING_FROM_VALUE` |
| `Units` | `get_string_from_type` | `METHOD_UNITS_GET_STRING_FROM_TYPE` |
| `Units` | `get_string_from_value` | `METHOD_UNITS_GET_STRING_FROM_VALUE` |
| `Units` | `get_type_from_string` | `METHOD_UNITS_GET_TYPE_FROM_STRING` |
| `Units` | `get_value_from_expression` | `METHOD_UNITS_GET_VALUE_FROM_EXPRESSION` |
| `Units` | `is_expression_valid` | `METHOD_UNITS_IS_EXPRESSION_VALID` |
| `View` | `camera` | `METHOD_VIEW_GET_CAMERA` |
| `View` | `capture` | `METHOD_VIEWPORT_CAPTURE` |
| `View` | `capture_window` | `METHOD_VIEWPORT_CAPTURE_WINDOW` |
| `View` | `click` | `METHOD_VIEWPORT_CLICK` |
| `View` | `display_mode` | `METHOD_VIEW_GET_DISPLAY_MODE` |
| `View` | `list_display_modes` | `METHOD_VIEW_LIST_DISPLAY_MODES` |
| `View` | `press_key` | `METHOD_VIEWPORT_KEY` |
| `View` | `scroll` | `METHOD_VIEWPORT_SCROLL` |
| `View` | `set_camera` | `METHOD_VIEW_SET_CAMERA` |
| `View` | `set_display_mode` | `METHOD_VIEW_SET_DISPLAY_MODE` |
| `View` | `set_mesh_colors` | `METHOD_VIEWPORT_SET_MESH_COLORS` |
| `View` | `set_normal_debug` | `METHOD_VIEWPORT_SET_NORMAL_DEBUG` |
| `View` | `set_orientation` | `METHOD_VIEW_SET_ORIENTATION` |
| `View` | `set_shadows` | `METHOD_VIEW_SET_SHADOWS` |
| `View` | `shadows` | `METHOD_VIEW_GET_SHADOWS` |
| `Views` | `activate` | `METHOD_VIEWS_ACTIVATE` |
| `Views` | `add` | `METHOD_VIEWS_ADD` |
| `Views` | `capture_named` | `METHOD_VIEWS_CAPTURE_NAMED` |
| `Views` | `close` | `METHOD_VIEWS_CLOSE` |
| `Views` | `delete_named` | `METHOD_VIEWS_DELETE_NAMED` |
| `Views` | `layout` | `METHOD_VIEWS_GET_LAYOUT` |
| `Views` | `list` | `METHOD_VIEWS_LIST` |
| `Views` | `list_named` | `METHOD_VIEWS_LIST_NAMED` |
| `Views` | `rename` | `METHOD_VIEWS_RENAME` |
| `Views` | `restore_named` | `METHOD_VIEWS_RESTORE_NAMED` |
| `Views` | `set_layout` | `METHOD_VIEWS_SET_LAYOUT` |
| `Windows` | `activate_tab` | `METHOD_WINDOWS_ACTIVATE_TAB` |
| `Windows` | `close_tab` | `METHOD_WINDOWS_CLOSE_TAB` |
| `Windows` | `frames` | `METHOD_WINDOWS_LIST_FRAMES` |
| `Windows` | `tabs` | `METHOD_WINDOWS_LIST_TABS` |
| `WorkAxes` | `create` | `METHOD_WORK_AXES_CREATE` |
| `WorkAxes` | `list` | `METHOD_WORK_AXES_LIST` |
| `WorkAxes` | `list_with_options` | `METHOD_WORK_AXES_LIST` |
| `WorkFeatures` | `delete` | `METHOD_WORK_FEATURES_DELETE` |
| `WorkFeatures` | `set_visible` | `METHOD_WORK_FEATURES_SET_VISIBLE` |
| `WorkPlanes` | `create` | `METHOD_WORK_PLANES_CREATE` |
| `WorkPlanes` | `flip_normal` | `METHOD_WORK_PLANES_FLIP_NORMAL` |
| `WorkPlanes` | `list` | `METHOD_WORK_PLANES_LIST` |
| `WorkPlanes` | `list_with_options` | `METHOD_WORK_PLANES_LIST` |
| `WorkPlanes` | `redefine` | `METHOD_WORK_PLANES_REDEFINE` |
| `WorkPoints` | `create` | `METHOD_WORK_POINTS_CREATE` |
| `WorkPoints` | `list` | `METHOD_WORK_POINTS_LIST` |
| `WorkPoints` | `list_with_options` | `METHOD_WORK_POINTS_LIST` |
| `WorkSurfaces` | `get` | `METHOD_WORK_SURFACES_GET` |
| `WorkSurfaces` | `list` | `METHOD_WORK_SURFACES_LIST` |
| `WorkSurfaces` | `rename` | `METHOD_WORK_SURFACES_RENAME` |
| `WorkSurfaces` | `set_visible` | `METHOD_WORK_SURFACES_SET_VISIBLE` |
