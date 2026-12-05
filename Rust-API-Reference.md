# Rust API Reference

Generated from the checked API definitions. The links open the exact Rust declarations.

Build local Rustdoc with `cargo doc --manifest-path rust/Cargo.toml --no-deps --open`.

See [[First Steps]], [[Typed Operations]] and [[C ABI Add-ins]] for compiled examples.

## types

| Type or trait | Source |
| --- | --- |
| `ASideFaceStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L10) |
| `Accuracy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L22) |
| `ActionID` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L38) |
| `ActionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L46) |
| `AddInKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L51) |
| `AddInLoadBehavior` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L66) |
| `AddInUITier` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L81) |
| `AlignmentType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L92) |
| `AngleConstraintSolutionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L115) |
| `AnisotropicElastic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L135) |
| `AssemblyConstraintType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L178) |
| `AssemblyJointOriginDefinitionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L185) |
| `AssemblyJointOriginMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L190) |
| `AssemblyJointType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L195) |
| `AssetSource` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L212) |
| `AttachmentKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L221) |
| `BOMStructure` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L252) |
| `BOMViewKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L263) |
| `BSplineCurve2dDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L268) |
| `BSplineCurveDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L281) |
| `BSplineSurfaceDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L294) |
| `BackFaceCullingEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L312) |
| `BackgroundTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L323) |
| `BaseViewOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L344) |
| `BendPartType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L364) |
| `BendTransition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L371) |
| `BooleanType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L391) |
| `BorderLabelMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L400) |
| `Box` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L417) |
| `Box2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L425) |
| `BreakOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L435) |
| `BrepBodyDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L442) |
| `BrepCurveDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L8) |
| `BrepDefinitionIssue` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L28) |
| `BrepEdgeDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L36) |
| `BrepEdgeUseDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L46) |
| `BrepFaceDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L57) |
| `BrepLoopDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L70) |
| `BrepLumpDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L77) |
| `BrepShellDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L85) |
| `BrepSurfaceDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L92) |
| `BrepVertexDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L112) |
| `BrepWireDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L121) |
| `BrowserNodeStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L128) |
| `ButtonStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L158) |
| `CachedGraphicsStatusEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L175) |
| `CalloutSeverity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L184) |
| `Canvas2DKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L209) |
| `ChamferConcaveStrategy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L238) |
| `ChamferType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L252) |
| `ClientGraphicsTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L331) |
| `Color` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L339) |
| `Color3` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L350) |
| `ColorBindingEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L359) |
| `ColorSourceTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L364) |
| `CommandPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L383) |
| `ConstraintInferenceKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L422) |
| `ConstraintInferencePriority` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L427) |
| `ConstraintStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L447) |
| `Containment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L14) |
| `ControlKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L39) |
| `CoordinateSystemType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L63) |
| `CornerReliefPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L81) |
| `CornerReliefShape` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L86) |
| `CornerSeamDefinitionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L96) |
| `CornerSeamType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L116) |
| `CropBreakMarkLineType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L127) |
| `Curve2dType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L146) |
| `CurveGeometryForm` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L156) |
| `CurveType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L161) |
| `CustomPropertyPrecision` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L172) |
| `CustomPropertyType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L180) |
| `DSDOFImposedMotionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L196) |
| `DSJointType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L216) |
| `DXFVersion` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L229) |
| `DeriveStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L252) |
| `Dimension3DConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L333) |
| `DimensionConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L338) |
| `DimensionDisplayType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L355) |
| `DimensionTolerance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L367) |
| `DimensionToleranceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L378) |
| `DimensionUnit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L383) |
| `DirectEditOperationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L394) |
| `DisplayModeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L423) |
| `DisplayModeSourceTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L428) |
| `DisplayQualityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L433) |
| `DisplaySeparateColorsTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L438) |
| `DisplayTransformBehaviorEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L443) |
| `DockMergeMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L8) |
| `DockingState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L33) |
| `DocumentInterestRecord` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L52) |
| `DocumentInterestType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L68) |
| `DocumentSubTypeID` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L77) |
| `DocumentType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L82) |
| `DraftingStandard` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L98) |
| `DrawingAnnotationKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L103) |
| `DrawingCurveKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L110) |
| `DrawingDimensionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L115) |
| `DrawingEdgeType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L122) |
| `DrawingSketchEntityKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L139) |
| `DrawingViewAlignment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L144) |
| `DrawingViewStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L169) |
| `DrawingViewType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L174) |
| `DriveVariable` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L185) |
| `EdgeCollectionKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L202) |
| `Electrical` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L209) |
| `Environment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L243) |
| `ExchangeFormat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L263) |
| `FeatureApproximationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L275) |
| `FileLocationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L283) |
| `FilletConcaveStrategy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L303) |
| `FilletCornerType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L317) |
| `FilletCrossSection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L322) |
| `FilletType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L336) |
| `FlatPatternEdgeType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L359) |
| `FlatPatternFaceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L364) |
| `Geometric3DConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L116) |
| `GeometricCharacteristic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L121) |
| `GeometricConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L126) |
| `GeometricEdgeRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L131) |
| `GeometryMoveableStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L141) |
| `GraphicsColorBinding` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L152) |
| `GraphicsLane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L172) |
| `GraphicsLineType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L198) |
| `GraphicsNormalBinding` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L206) |
| `GraphicsPointStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L232) |
| `GraphicsPrimitiveKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L240) |
| `GraphicsSelectabilityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L245) |
| `GraphicsVisibilityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L267) |
| `GridCell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L272) |
| `GridTrack` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L282) |
| `GridTrackKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L298) |
| `GroundShadowEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L318) |
| `HatchPattern` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L334) |
| `HeadsUpDisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L339) |
| `HealthStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L359) |
| `HelicalShapeDefinitionKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L378) |
| `HelixEndKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L387) |
| `HoleNoteQuantity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L425) |
| `InspectionDimension` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L55) |
| `InspectionShape` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L64) |
| `IsotropyClass` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L98) |
| `KeyChord` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L140) |
| `LegendPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L171) |
| `LightDefinitionTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L182) |
| `LightTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L199) |
| `LightingStyleTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L204) |
| `LineDefinitionSpaceEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L216) |
| `LoftAreaStop` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L257) |
| `LoftCondition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L265) |
| `LoftType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L291) |
| `LoftedFlangeOutputType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L305) |
| `Magnetic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L313) |
| `MagneticClass` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L331) |
| `MassPropertiesAccuracy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L336) |
| `MateConstraintSolutionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L350) |
| `MaterialRemoval` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L367) |
| `Matrix` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L79) |
| `Matrix2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L90) |
| `MeasureType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L395) |
| `Mechanical` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L400) |
| `MeshResolution` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L417) |
| `MessageSeverity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L422) |
| `MiniToolbarControlKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L446) |
| `ModalNavigationKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L26) |
| `ModelDiameterFromThread` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L31) |
| `ModelStatePropertyKey` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L43) |
| `ModelStateTableColumnKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L51) |
| `ModelValueType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L71) |
| `MoveOperationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L86) |
| `NewFileMetadata` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L112) |
| `NormalBindingEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L177) |
| `ObjectKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L189) |
| `ObjectRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L209) |
| `OccurrenceDOFState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L217) |
| `OccurrencePatternSuppression` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L222) |
| `OffsetCornerClosureType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L227) |
| `OpenPBRBase` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L240) |
| `OpenPBRCoat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L254) |
| `OpenPBREmission` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L272) |
| `OpenPBRFuzz` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L282) |
| `OpenPBRGeometry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L294) |
| `OpenPBRSpecular` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L312) |
| `OpenPBRSubsurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L328) |
| `OpenPBRThinFilm` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L344) |
| `OpenPBRTransmission` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L356) |
| `OrbitTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L376) |
| `OrientedBox` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L393) |
| `OverConstrainedDimensionBehavior` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L422) |
| `OverlayColorRole` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L434) |
| `PanelControlKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L23) |
| `ParamAnomaly` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L75) |
| `ParameterDisplayFormat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L85) |
| `ParameterGroupKey` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L90) |
| `ParameterKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L95) |
| `PartAnnotationScale` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L110) |
| `PartAnnotationScaleMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L128) |
| `PartDesignViewCamera` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L133) |
| `PatternBoundaryInclusion` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L176) |
| `PatternComputeType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L181) |
| `PatternOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L186) |
| `PatternPositioningMethod` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L191) |
| `PatternSpacingType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L196) |
| `PhysicalProperties` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L222) |
| `PlotAxisScale` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L252) |
| `PlotSeriesKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L269) |
| `Point` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L34) |
| `Point2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L35) |
| `PointCloudDisplayMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L283) |
| `PointInferenceKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L297) |
| `PointRenderStyleEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L315) |
| `ProjectCurveToSurfaceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L435) |
| `ProjectionDirection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L456) |
| `ProjectionTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L461) |
| `PromptRestriction` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L13) |
| `PunchRepresentationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L30) |
| `RayTracingQualityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L61) |
| `ReferenceStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L77) |
| `ReliefShape` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L92) |
| `RepresentationKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L112) |
| `Rgba` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L146) |
| `RibbonKey` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L156) |
| `RipType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L164) |
| `ScreenQuadrant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L184) |
| `SectionPlane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L202) |
| `SectionViewType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L211) |
| `ShadowDirectionEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L237) |
| `SheetOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L247) |
| `SheetSize` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L254) |
| `ShrinkwrapEnvelopeStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L281) |
| `ShrinkwrapRemoveStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L286) |
| `Sketch3DEntityKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L335) |
| `SketchEntityFormat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L402) |
| `SketchEntityKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L417) |
| `SketchFormatModes` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L8) |
| `SketchInferenceScope` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L63) |
| `SketchInferenceTypes` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L68) |
| `SketchLineType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L94) |
| `SketchMoveDimensionPolicy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L108) |
| `SketchMoveGeometricPolicy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L122) |
| `SketchPatternKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L133) |
| `SketchPointInferenceKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L141) |
| `SketchRelaxTypes` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L178) |
| `SketchSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L186) |
| `SketchTextField` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L217) |
| `SketchTextFieldKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L232) |
| `SketchTextFraction` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L242) |
| `SketchTextLineSpacing` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L250) |
| `SketchTextRun` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L258) |
| `SketchTextStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L275) |
| `SolutionNature` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L310) |
| `SplineFitMethod` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L339) |
| `SplitType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L352) |
| `StartupActionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L365) |
| `StartupSketchPlane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L394) |
| `StyleLocationEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L416) |
| `SurfaceContinuity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L430) |
| `SurfaceGeometryForm` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L450) |
| `SurfaceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L458) |
| `SweepDefinitionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L463) |
| `SweepProfileOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L8) |
| `SweepProfileScaling` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L13) |
| `SweepType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L18) |
| `TextHorizontalAlign` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L63) |
| `TextLineSpacingMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L74) |
| `TextVerticalAlign` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L90) |
| `ThemeKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L101) |
| `ThemeToken` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L109) |
| `Thermal` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L114) |
| `ThumbnailSaveOption` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L158) |
| `TitleBlockLocation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L163) |
| `Tolerance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L287) |
| `ToleranceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L331) |
| `TransactionPoint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L347) |
| `TransparencyTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L372) |
| `TriadMoveType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L382) |
| `TriadSegment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L401) |
| `UnfoldMethodType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L461) |
| `UnitVector` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L64) |
| `UnitVector2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L65) |
| `UnitsType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L18) |
| `ValueType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L55) |
| `Variant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/variant.rs#L22) |
| `Vector` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L36) |
| `Vector2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L37) |
| `ViewJustification` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L71) |
| `ViewLayout` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L76) |
| `ViewOperationTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L81) |
| `ViewOrientationTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L86) |
| `ViewTileTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L93) |
| `ViewTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L98) |
| `WindowStartupPolicy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L111) |
| `WindowState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L126) |
| `WorkAxisKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L154) |
| `WorkPlaneKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L186) |
| `WorkPointKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L239) |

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
| `AssemblyLoading` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L203) |
| `AssemblySymmetryConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L211) |
| `BOM` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L214) |
| `BOMRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L220) |
| `BOMView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L230) |
| `BSplineCurve` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L236) |
| `BSplineCurve2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L241) |
| `BSplineSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L246) |
| `BackgroundDisplaySettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L251) |
| `BatchSave` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L259) |
| `BatchSaveOutcome` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L278) |
| `BodyQueries` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L284) |
| `Circle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L297) |
| `Circle2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L304) |
| `ClientGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L310) |
| `ColorScheme` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L322) |
| `ColorSchemes` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L340) |
| `ColorStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L354) |
| `ColorStyles` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L374) |
| `ComponentGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L382) |
| `ComponentOccurrence` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L392) |
| `ComponentOccurrences` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L408) |
| `Cone` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L414) |
| `ConstraintGlyphVisibility` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L421) |
| `ConstraintLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L429) |
| `ContactSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L439) |
| `ContactSets` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L449) |
| `ContactSolver` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L459) |
| `Curve` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L7) |
| `Curve2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L23) |
| `Curve2dEvaluator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L34) |
| `CurveEvaluator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L67) |
| `CurveGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L100) |
| `CustomConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L106) |
| `Cylinder` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L114) |
| `DSDegreesOfFreedom` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L121) |
| `DSJoint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L131) |
| `DSJointDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L145) |
| `DSJoints` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L151) |
| `DerivedAssemblyComponent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L161) |
| `DesignViewRepresentation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L173) |
| `DesignViewRepresentations` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L179) |
| `DetailDrawingView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L191) |
| `DisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L197) |
| `DisplaySettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L225) |
| `Document` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L234) |
| `DocumentDirtyState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L242) |
| `DocumentIdentity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L250) |
| `DocumentInterest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L264) |
| `DocumentInterests` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L278) |
| `DocumentLifecycle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L292) |
| `DrawingBorder` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L305) |
| `DrawingDimension` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L311) |
| `DrawingDimensionStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L329) |
| `DrawingLineStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L345) |
| `DrawingSheet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L353) |
| `DrawingStandardStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L370) |
| `DrawingStylesManager` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L380) |
| `DrawingTextStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L388) |
| `DrawingTitleBlock` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L398) |
| `DrawingView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L406) |
| `DriveSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L428) |
| `EdgeDisplaySettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L444) |
| `EditableModelState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L7) |
| `EllipseFull` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L20) |
| `EllipseFull2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L29) |
| `EllipticalArc` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L37) |
| `EllipticalArc2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L48) |
| `EllipticalCone` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L58) |
| `EllipticalCylinder` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L67) |
| `EndOfFeatures` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L76) |
| `EndOfPart` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L88) |
| `Enumerable` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L100) |
| `FaceShell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L108) |
| `FaceShells` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L124) |
| `File` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L134) |
| `FileAttachment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L156) |
| `FileAttachments` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L176) |
| `FileDescriptor` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L195) |
| `FileReferenceIdentity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L203) |
| `FileReferenceRepair` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L221) |
| `FileReferenceStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L227) |
| `FlushConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L241) |
| `GraphicsColorMapper` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L244) |
| `GraphicsColorSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L252) |
| `GraphicsCoordinateSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L259) |
| `GraphicsDataSets` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L265) |
| `GraphicsImageSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L277) |
| `GraphicsIndexSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L283) |
| `GraphicsNormalSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L289) |
| `GraphicsObjectNode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L296) |
| `GraphicsPrimitive` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L314) |
| `GraphicsTextureCoordinateSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L326) |
| `GroundPlaneSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L332) |
| `GroundShadowSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L352) |
| `HelicalCurveDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L368) |
| `Helix` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L383) |
| `ImageGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L394) |
| `InsertConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L404) |
| `InterferenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L410) |
| `InterferenceResults` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L419) |
| `JointLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L427) |
| `LevelOfDetailRepresentation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L439) |
| `LevelOfDetailRepresentations` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L445) |
| `Light` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L7) |
| `LightingStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L31) |
| `Line` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L57) |
| `Line2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L63) |
| `LineGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L69) |
| `LineSegment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L75) |
| `LineSegment2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L81) |
| `LineStripGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L87) |
| `MateConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L90) |
| `Material` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L96) |
| `MeshTranslator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L122) |
| `ModelState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L132) |
| `ModelStateTable` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L146) |
| `ModelStates` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L152) |
| `NameValueMap` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L162) |
| `ObjectCollection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L190) |
| `ObjectCollectionByVariant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L202) |
| `ObjectsEnumerator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L214) |
| `ObjectsEnumeratorByVariant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L224) |
| `OccurrencePattern` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L236) |
| `OccurrencePatternElement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L248) |
| `OccurrencePatterns` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L256) |
| `Parameter` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L267) |
| `PartDesignView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L291) |
| `Plane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L305) |
| `PointGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L313) |
| `Polyline2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L319) |
| `Polyline3d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L324) |
| `PositionalRepresentation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L329) |
| `PositionalRepresentations` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L335) |
| `Profile` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L347) |
| `Profile3D` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L355) |
| `ReferencedFileDescriptor` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L363) |
| `RegionProperties` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L377) |
| `Representation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L395) |
| `RepresentationsManager` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L407) |
| `RotateRotateConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L439) |
| `RotateTranslateConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L445) |
| `SaveOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L451) |
| `SectionDrawingView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L7) |
| `ShadedDisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L19) |
| `Sketch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L31) |
| `Sketch3D` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L43) |
| `SketchBlock` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L55) |
| `SketchBlockColor` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L63) |
| `SketchBlockDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L72) |
| `SketchBlockDefinitionColor` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L82) |
| `SketchBlockExploder` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L91) |
| `SketchInferenceScope` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L97) |
| `Sphere` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L105) |
| `StyleManager` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L111) |
| `Surface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L123) |
| `SurfaceDifferential` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L141) |
| `SurfaceEvaluator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L163) |
| `SurfaceExtents` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L172) |
| `SurfaceGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L184) |
| `SurfaceIso` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L190) |
| `SurfaceProjection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L202) |
| `SweepGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L210) |
| `TangentConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L216) |
| `TextGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L222) |
| `Theme` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L232) |
| `Torus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L242) |
| `TransientBRep` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L250) |
| `TransientBody` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L313) |
| `TransientCurves2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L325) |
| `TransientCurves3d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L379) |
| `TransientGeometry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L7) |
| `TransientObjects` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L15) |
| `TransientSurfaces` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L30) |
| `TransitionalConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L89) |
| `TranslateTranslateConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L92) |
| `TriangleFanGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L98) |
| `TriangleGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L101) |
| `TriangleStripGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L107) |
| `WindowDisplaySettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L110) |
| `Wire` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L120) |
| `WireframeDisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L129) |
| `Wires` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L139) |

## wire

| Type or trait | Source |
| --- | --- |
| `ActivateDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L8) |
| `ActivateEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L15) |
| `ActivateOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L22) |
| `ActivateParallelEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L29) |
| `ActivateViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L36) |
| `ActivateViewTabArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L44) |
| `AddAngleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L51) |
| `AddAngularDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L62) |
| `AddArcLengthDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L74) |
| `AddAssemblyChamferArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L84) |
| `AddAssemblyExtrudeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L92) |
| `AddAssemblyFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L102) |
| `AddAssemblyFilletArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L111) |
| `AddAssemblyHoleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L120) |
| `AddAssemblyMoveFaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L130) |
| `AddAssemblyRevolveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L138) |
| `AddAssemblySweepArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L150) |
| `AddAttachmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L160) |
| `AddAuxiliaryViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L170) |
| `AddBalloonArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L181) |
| `AddBaseViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L193) |
| `AddBendNoteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L205) |
| `AddBreakViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L214) |
| `AddBreakoutViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L228) |
| `AddCenterMarksArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L241) |
| `AddCenterlineArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L248) |
| `AddCenterlinesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L256) |
| `AddChamferNoteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L264) |
| `AddCoGMarkerArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L274) |
| `AddConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L282) |
| `AddConstraintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L296) |
| `AddCustomArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L305) |
| `AddCustomTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L315) |
| `AddDSJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L326) |
| `AddDatumFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L335) |
| `AddDefaultBorderArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L345) |
| `AddDetailViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L356) |
| `AddDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L370) |
| `AddDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L390) |
| `AddDimensionSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L401) |
| `AddDocumentInterestArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L410) |
| `AddDraftViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L418) |
| `AddDrawingNoteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L429) |
| `AddDrawingSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L441) |
| `AddDrawingSketchEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L448) |
| `AddEntityIDResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L458) |
| `AddErrorMessageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L8) |
| `AddFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L16) |
| `AddFeatureControlFrameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L24) |
| `AddFillRegionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L36) |
| `AddFlushArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L45) |
| `AddHatchRegionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L54) |
| `AddHoleNotesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L67) |
| `AddHoleTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L79) |
| `AddInInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L89) |
| `AddInManifest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L110) |
| `AddInRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L127) |
| `AddInsertArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L134) |
| `AddJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L144) |
| `AddLightArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L155) |
| `AddLinearDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L162) |
| `AddMateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L176) |
| `AddOrdinateDimensionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L186) |
| `AddOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L199) |
| `AddPartsListArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L212) |
| `AddPointCloudCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L221) |
| `AddProjectedViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L230) |
| `AddProxyCutFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L241) |
| `AddRadialDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L249) |
| `AddRevisionCloudArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L261) |
| `AddRevisionTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L273) |
| `AddRevisionTagArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L283) |
| `AddRotateRotateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L293) |
| `AddRotateTranslateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L302) |
| `AddSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L311) |
| `AddSectionViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L319) |
| `AddSheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L337) |
| `AddSheetUsingFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L348) |
| `AddSketch3DConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L356) |
| `AddSketch3DConstraintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L367) |
| `AddSketch3DDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L376) |
| `AddSketch3DDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L387) |
| `AddSketch3DEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L398) |
| `AddSketch3DEntityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L439) |
| `AddSketch3DSurfaceCurveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L8) |
| `AddSketch3DSurfaceCurveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L34) |
| `AddSketchBlockArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L43) |
| `AddSketchBlockResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L54) |
| `AddSketchEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L61) |
| `AddSketchEntityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L99) |
| `AddSketchImageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L111) |
| `AddSketchImageResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L124) |
| `AddSketchPatternArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L131) |
| `AddSketchPatternResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L149) |
| `AddSliceViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L156) |
| `AddSurfaceTextureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L170) |
| `AddSymmetryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L181) |
| `AddTangentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L190) |
| `AddTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L199) |
| `AddTransitionalArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L222) |
| `AddTranslateTranslateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L230) |
| `AddViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L239) |
| `AddViewCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L248) |
| `AddVirtualArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L265) |
| `AlignViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L275) |
| `AllConstraintGlyphsVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L285) |
| `AnalysisContinuityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L293) |
| `AnalysisContinuityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L304) |
| `AnalyzeInterferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L322) |
| `AnnotationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L329) |
| `AppearanceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L336) |
| `AppendDockableWindowLogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L354) |
| `ApplicationApiVersionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L364) |
| `AppliedConstraintInference` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L373) |
| `AppliedPointInference` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L382) |
| `AssemblyConstraintInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L391) |
| `AssemblyEdgeRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L407) |
| `AssemblyFaceRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L415) |
| `AssemblyFeatureHealth` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L423) |
| `AssemblyFeatureInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L432) |
| `AssemblyFeatureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L448) |
| `AssemblyFeaturesChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L455) |
| `AssemblyFeaturesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L8) |
| `AssemblyHealthResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L17) |
| `AssemblyJointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L29) |
| `AssemblyJointsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L36) |
| `AssemblyOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L43) |
| `AssemblyOptionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L59) |
| `AssetRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L66) |
| `AssignAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L73) |
| `AssignMaterialArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L82) |
| `AttachPointCloudArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L90) |
| `AttachmentInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L98) |
| `AttributeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L112) |
| `AttributeMatch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L122) |
| `AttributeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L130) |
| `AutoDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L138) |
| `BOMExportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L146) |
| `BOMExportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L154) |
| `BOMRowInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L161) |
| `BOMViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L174) |
| `BOMViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L181) |
| `BalloonTipClickedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L189) |
| `BatchPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L198) |
| `BatchSaveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L206) |
| `BatchSaveItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L214) |
| `BatchSaveItemResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L222) |
| `BatchSaveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L233) |
| `BeginMessageSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L241) |
| `BeginMessageSectionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L248) |
| `BeginProgressArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L255) |
| `BeginProgressResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L263) |
| `BendAllowanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L270) |
| `BendAllowanceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L278) |
| `BendInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L286) |
| `BendOrderInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L298) |
| `BendOrderResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L308) |
| `BendsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L315) |
| `BindTransientKeyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L323) |
| `BindTransientKeyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L331) |
| `BindingInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L340) |
| `BodyCollectionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L358) |
| `BodyEdgeEvaluateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L370) |
| `BodyEdgeEvaluateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L381) |
| `BodyEdgeGeometryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L394) |
| `BodyEdgeGeometryResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L404) |
| `BodyFaceGeometryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L414) |
| `BodyFaceGeometryResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L424) |
| `BodyIndexArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L433) |
| `BodyInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L440) |
| `BodyInfoResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L8) |
| `BodyListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L15) |
| `BodyPhysicalPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L22) |
| `BodyRangeBoxArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L31) |
| `BodyRangeBoxResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L41) |
| `BodyRenameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L53) |
| `BodySetVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L61) |
| `BodyShellsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L69) |
| `BodyTopology` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L76) |
| `BodyWiresResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L85) |
| `BreadcrumbItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L92) |
| `BrepBodyRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L100) |
| `BrepBodyStats` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L108) |
| `BrepBooleanArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L121) |
| `BrepCopyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L130) |
| `BrepCreateFromDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L137) |
| `BrepCreateFromDefinitionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L144) |
| `BrepDeleteFacesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L153) |
| `BrepHandleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L162) |
| `BrepHandleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L169) |
| `BrepIdenticalBodiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L177) |
| `BrepIdenticalBodiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L189) |
| `BrepImprintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L196) |
| `BrepImprintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L206) |
| `BrepListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L218) |
| `BrepOffsetFacesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L225) |
| `BrepRuledSurfaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L236) |
| `BrepSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L244) |
| `BrepSilhouetteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L253) |
| `BrepToDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L264) |
| `BrepToDefinitionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L273) |
| `BrepTransformArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L280) |
| `BrepWireRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L288) |
| `BrepWiresResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L296) |
| `BrowserMenuItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L304) |
| `BrowserNodeEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L313) |
| `BrowserNodeSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L326) |
| `BrowserPaneSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L347) |
| `CalculateFacetsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L356) |
| `CalculateStrokesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L366) |
| `CallAddInAutomationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L374) |
| `CallAddInAutomationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L383) |
| `CameraChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L390) |
| `CameraView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L398) |
| `CanvasCalloutHotspot` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L410) |
| `CaptureNamedViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L418) |
| `CapturePartDesignViewCameraArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L426) |
| `CaptureRepArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L434) |
| `CaptureViewportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L441) |
| `CaptureViewportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L448) |
| `CaptureWindowArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L457) |
| `CaptureWindowResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L8) |
| `CenterMarksResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L17) |
| `CenterlineInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L24) |
| `CenterlinesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L33) |
| `CircularPatternFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L40) |
| `ClickViewportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L52) |
| `ClickViewportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L68) |
| `ClientApplicationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L77) |
| `ClientGraphicsInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L85) |
| `ClientOperationEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L96) |
| `CloseAllDocumentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L107) |
| `CloseDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L114) |
| `CloseDocumentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L122) |
| `CloseModalDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L130) |
| `CloseTaskPanelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L137) |
| `CloseViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L144) |
| `CloseViewTabArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L152) |
| `CloseWebDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L160) |
| `CollectionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L167) |
| `CollectionsAssignBodiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L174) |
| `CollectionsCreateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L183) |
| `CollectionsDeleteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L194) |
| `CollectionsDeleteResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L201) |
| `CollectionsListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L209) |
| `CollectionsRenameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L216) |
| `CollectionsSetPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L224) |
| `ColorMapperInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L234) |
| `ColorMappersResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L242) |
| `ColorSchemeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L249) |
| `ColorSchemesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L264) |
| `ColorStyleView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L271) |
| `ColorStylesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L285) |
| `CommandInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L292) |
| `CommandLineResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L318) |
| `CommandStartedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L328) |
| `CommitSketchMoveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L337) |
| `CommitSketchMoveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L346) |
| `CompatibleUnitsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L353) |
| `Constraint3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L360) |
| `ConstraintEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L369) |
| `ConstraintGeomRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L379) |
| `ConstraintGlyphVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L387) |
| `ConstraintGlyphsVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L396) |
| `ConstraintGlyphsVisibilityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L403) |
| `ConstraintInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L412) |
| `ConstraintLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L424) |
| `ConstraintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L436) |
| `ConstraintStatusResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L443) |
| `ConstraintsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L454) |
| `ContactMemberArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L461) |
| `ContactSetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L8) |
| `ContactSetRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L17) |
| `ContactSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L24) |
| `ContactSetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L31) |
| `ContactSolverEnableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L38) |
| `ContactSolverInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L45) |
| `ContactSolverResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L53) |
| `ContextMenuItemSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L60) |
| `ContinuityEntityRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L68) |
| `ContinuitySample` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L80) |
| `ContinuityTolerances` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L93) |
| `ConvertUnitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L102) |
| `ConvertUnitsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L111) |
| `ConvexityEdgesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L118) |
| `ConvexityEdgesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L126) |
| `CopyComponentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L133) |
| `CopyPartDesignViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L140) |
| `CopySketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L148) |
| `CopySketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L158) |
| `CreaseFreeformEdgesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L166) |
| `CreateAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L175) |
| `CreateBlockDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L183) |
| `CreateCommandArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L192) |
| `CreateContactSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L219) |
| `CreateDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L226) |
| `CreateHighlightSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L235) |
| `CreateModelStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L243) |
| `CreatePatternArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L253) |
| `CreatePatternResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L273) |
| `CreatePrimitiveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L281) |
| `CreateSketch3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L299) |
| `CreateSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L306) |
| `CreateSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L313) |
| `CreateSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L322) |
| `CreateWorkAxisArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L330) |
| `CreateWorkAxisResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L342) |
| `CreateWorkPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L354) |
| `CreateWorkPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L374) |
| `CreateWorkPointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L384) |
| `CreateWorkPointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L400) |
| `CustomPropertyFormatInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L418) |
| `DSDOFInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L430) |
| `DSJointInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L439) |
| `DSJointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L451) |
| `DSJointsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L458) |
| `DatabaseUnitsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L8) |
| `DefineSheetFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L16) |
| `DeleteAnnotationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L32) |
| `DeleteAssemblyConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L39) |
| `DeleteAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L46) |
| `DeleteAttributeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L56) |
| `DeleteBlockDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L63) |
| `DeleteBrowserPaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L70) |
| `DeleteCenterlineArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L77) |
| `DeleteClientGraphicsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L84) |
| `DeleteConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L91) |
| `DeleteDSJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L99) |
| `DeleteDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L106) |
| `DeleteDockableWindowArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L113) |
| `DeleteFeatureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L120) |
| `DeleteJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L128) |
| `DeleteOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L134) |
| `DeletePatternArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L141) |
| `DeletePatternResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L148) |
| `DeletePointCloudCropResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L155) |
| `DeletePointCloudResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L163) |
| `DeleteSketch3DConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L171) |
| `DeleteSketchDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L179) |
| `DeleteSketchDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L187) |
| `DeleteViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L194) |
| `DeleteViewportLegendArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L201) |
| `DeleteWorkFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L208) |
| `DeleteWorkFeatureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L216) |
| `DeriveBreakLinkArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L223) |
| `DeriveCreateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L230) |
| `DeriveStatusArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L237) |
| `DeriveStatusResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L244) |
| `DerivedParameterReference` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L255) |
| `DerivedParameterTableAddArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L264) |
| `DerivedParameterTableDeleteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L272) |
| `DerivedParameterTableInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L279) |
| `DerivedParameterTableSetLinkedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L296) |
| `DeselectArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L304) |
| `DesignViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L311) |
| `DesignViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L322) |
| `DesignViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L329) |
| `DeviationMapArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L336) |
| `DeviationMapResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L349) |
| `DeviationSample` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L361) |
| `DiagnosticShadingArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L370) |
| `DiagnosticShadingResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L385) |
| `Dimension3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L393) |
| `DimensionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L405) |
| `DimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L423) |
| `DimensionSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L430) |
| `DimensionStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L437) |
| `DisplayHelpArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L450) |
| `DisplayModeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L458) |
| `DisplayModeOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L8) |
| `DisplayModeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L26) |
| `DisplayOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L34) |
| `DisplaySettingsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L47) |
| `DockPlacementSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L68) |
| `DockableWindowChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L87) |
| `DockableWindowSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L97) |
| `DocumentFileReferenceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L113) |
| `DocumentInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L124) |
| `DocumentSubTypeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L140) |
| `DocumentUnitsInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L149) |
| `DragContext` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L164) |
| `DrawingAnnotationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L176) |
| `DrawingCurveSegment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L194) |
| `DrawingDimensionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L210) |
| `DrawingSketchInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L240) |
| `DrawingSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L249) |
| `DrawingViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L256) |
| `DriveDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L303) |
| `DriveFrame` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L317) |
| `DriveJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L326) |
| `DrivePlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L334) |
| `DriveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L342) |
| `DriveSettingsDTO` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L351) |
| `DriveSketch3DDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L365) |
| `DrivingParametersResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L376) |
| `DuplicateAssetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L383) |
| `EdgesOfTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L401) |
| `EdgesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L408) |
| `EditAssemblyFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L415) |
| `EditCommittedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L423) |
| `EditFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L434) |
| `EditHelixArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L444) |
| `EditSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L461) |
| `EditSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L8) |
| `EditTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L16) |
| `EndMessageSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L39) |
| `EndOfFeaturesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L46) |
| `EndOfPartResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L54) |
| `EndProgressArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L62) |
| `EnumerateEntities3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L69) |
| `EnumerateEntitiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L76) |
| `EnumeratorPage` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L83) |
| `EnvironmentChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L91) |
| `EnvironmentInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L101) |
| `EnvironmentPresetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L114) |
| `EnvironmentPresetListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L122) |
| `EnvironmentSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L129) |
| `EnvironmentView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L144) |
| `ExecuteCommandArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L297) |
| `ExplodeSketchBlockArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L304) |
| `ExplodeSketchBlockResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L312) |
| `ExportDXFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L319) |
| `ExportDXFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L327) |
| `ExportDrawingDXFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L334) |
| `ExportDrawingDXFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L342) |
| `ExportRequest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L350) |
| `ExportResponse` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L359) |
| `ExpressionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L367) |
| `ExpressionListInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L374) |
| `ExpressionValidResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L383) |
| `ExpressionWithTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L391) |
| `FaceCurvatureSample` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L399) |
| `FaceEvaluateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L423) |
| `FaceEvaluateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L434) |
| `FaceFacetsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L448) |
| `FaceSecondDerivativeSample` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L457) |
| `FaceShellInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L8) |
| `FacesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L27) |
| `FacetSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L34) |
| `FacetTolerancesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L47) |
| `FeatureAddResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L54) |
| `FeatureDependenciesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L64) |
| `FeatureDependenciesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L72) |
| `FeatureDetail` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L85) |
| `FeatureDetailResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L98) |
| `FeatureError` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L105) |
| `FeatureHealth` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L115) |
| `FeatureInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L124) |
| `FeatureInputRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L135) |
| `FeatureKindInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L147) |
| `FeatureLifecycleEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L162) |
| `FeatureOutputs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L174) |
| `FeatureRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L185) |
| `FeatureRepick` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L192) |
| `FeatureScalar` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L203) |
| `FeatureSlot` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L216) |
| `FileDialogChosenEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L227) |
| `FileDialogHookPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L238) |
| `FileDirtyEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L250) |
| `FileInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L260) |
| `FileMetadataEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L276) |
| `FileReferenceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L284) |
| `FileResolutionEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L302) |
| `FindByAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L312) |
| `FindByAttributeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L320) |
| `FindUsingRayArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L327) |
| `FindUsingRayResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L339) |
| `FitPointCloudPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L346) |
| `FitPointCloudPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L353) |
| `FlatBendLineInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L362) |
| `FlatEdgeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L371) |
| `FlatFaceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L381) |
| `FlatPatternInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L389) |
| `FlatPatternOrientationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L401) |
| `FlatPatternSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L416) |
| `FlatPunchInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L423) |
| `FlipWorkPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L438) |
| `FlipWorkPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L445) |
| `FontFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L452) |
| `FreeformCageEdge` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L8) |
| `FreeformCageFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L17) |
| `FreeformConvertToNurbsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L24) |
| `FreeformConvertToNurbsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L33) |
| `FreeformGetCageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L41) |
| `FreeformGetCageResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L48) |
| `GeneralOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L59) |
| `GetAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L66) |
| `GetCameraArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L76) |
| `GetDisplaySettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L84) |
| `GetFileArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L91) |
| `GetMarkingMenuArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L98) |
| `GetOptionGroupArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L105) |
| `GetPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L112) |
| `GetSketchSettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L121) |
| `GetStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L128) |
| `GetTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L135) |
| `GraphicsColorMapper` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L143) |
| `GraphicsNode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L151) |
| `GraphicsPrimitive` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L165) |
| `GroundOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L209) |
| `GroundPlaneView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L217) |
| `HasDocumentInterestArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L231) |
| `HasDocumentInterestResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L239) |
| `HeadsUpDisplayOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L246) |
| `HelixDefinitionView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L258) |
| `HelixEndCondition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L274) |
| `HelixShapeRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L283) |
| `HelpPathResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L293) |
| `HighlightSetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L301) |
| `HighlightSetItemsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L310) |
| `HighlightSetRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L318) |
| `ImportDWGArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L325) |
| `ImportDWGResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L333) |
| `ImportDXFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L342) |
| `ImportDXFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L350) |
| `ImportPDFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L359) |
| `ImportPDFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L367) |
| `ImportRequest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L376) |
| `ImportResponse` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L385) |
| `ImportStyleLibraryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L394) |
| `IncludeSketch2DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L401) |
| `IncludeSketch3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L410) |
| `IncludeSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L418) |
| `InferenceOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L426) |
| `InteractionState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L435) |
| `InterferenceResultInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L445) |
| `InterferenceResultsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L455) |
| `IsPointInsideArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L8) |
| `IsPointInsideResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L19) |
| `JointEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L26) |
| `JointInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L36) |
| `JointLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L65) |
| `KeyedObjectRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L79) |
| `KeyedObjectRefList` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L86) |
| `KeymapExport` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L90) |
| `LODInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L98) |
| `LODResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L106) |
| `LODsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L113) |
| `LanguageInfoResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L120) |
| `LayoutResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L127) |
| `LightInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L135) |
| `LightListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L152) |
| `LightingStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L159) |
| `LightingStyleListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L167) |
| `LightingStyleView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L174) |
| `LineStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L190) |
| `ListAddInsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L198) |
| `ListAppearancesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L205) |
| `ListAttachmentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L212) |
| `ListAttachmentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L219) |
| `ListAttributeSetsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L226) |
| `ListAttributeSetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L233) |
| `ListAttributesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L240) |
| `ListAttributesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L250) |
| `ListBindingsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L257) |
| `ListBlockDefinitionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L264) |
| `ListBlockInstancesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L271) |
| `ListBrowserPanesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L278) |
| `ListClientApplicationsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L285) |
| `ListClientGraphicsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L292) |
| `ListCommandsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L299) |
| `ListConstraints3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L306) |
| `ListConstraintsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L313) |
| `ListDerivedParameterTablesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L320) |
| `ListDimensions3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L327) |
| `ListDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L334) |
| `ListDisplayModesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L341) |
| `ListDockableWindowsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L348) |
| `ListDocumentFileReferencesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L355) |
| `ListDocumentFileReferencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L362) |
| `ListDocumentInterestsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L369) |
| `ListDocumentInterestsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L376) |
| `ListDocumentSubTypesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L383) |
| `ListDocumentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L390) |
| `ListDrawingAnnotationsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L397) |
| `ListDrawingDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L404) |
| `ListDrawingSketchesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L411) |
| `ListDrawingViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L418) |
| `ListEnvironmentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L425) |
| `ListErrorsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L432) |
| `ListFeatureKindsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L442) |
| `ListFileReferencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L449) |
| `ListFontsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L456) |
| `ListHighlightSetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L8) |
| `ListMaterialsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L15) |
| `ListMiniToolbarsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L22) |
| `ListOptionGroupsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L29) |
| `ListParameterGroupsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L36) |
| `ListParametersResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L43) |
| `ListPaths3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L50) |
| `ListPointCloudCropsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L57) |
| `ListPointCloudCropsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L64) |
| `ListPointCloudsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L71) |
| `ListProfiles3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L78) |
| `ListProfilesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L85) |
| `ListPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L92) |
| `ListPropertiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L99) |
| `ListRetrievableDimensionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L106) |
| `ListRibbonResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L113) |
| `ListSheetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L121) |
| `ListSketches3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L129) |
| `ListSketchesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L136) |
| `ListStandardsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L143) |
| `ListThemesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L151) |
| `ListViewFramesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L158) |
| `ListViewTabsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L165) |
| `ListViewportLegendsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L172) |
| `ListViewsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L179) |
| `ListViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L187) |
| `ListWebViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L196) |
| `ListWorkAxesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L203) |
| `ListWorkAxesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L211) |
| `ListWorkPlanesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L218) |
| `ListWorkPlanesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L226) |
| `ListWorkPointsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L233) |
| `ListWorkPointsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L241) |
| `ListWorkSurfacesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L248) |
| `LoadEnvironmentImageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L255) |
| `LoadFullDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L262) |
| `LocateUsingPointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L269) |
| `LocateUsingPointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L281) |
| `LocatedEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L289) |
| `LogLineSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L302) |
| `LogRecord` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L311) |
| `LogsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L329) |
| `LogsTailArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L338) |
| `ManipulatorDragEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L347) |
| `ManipulatorHandleSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L360) |
| `MapEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L372) |
| `MapEntityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L380) |
| `MarkingMenuItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L389) |
| `MarkingMenuView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L397) |
| `MassPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L406) |
| `MassPropertiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L416) |
| `MaterialInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L439) |
| `MeasureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L8) |
| `MeasureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L19) |
| `MeshColorsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L28) |
| `MessageEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L36) |
| `MessageSectionView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L44) |
| `MiniToolbarChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L90) |
| `MiniToolbarCommittedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L104) |
| `MiniToolbarControlSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L114) |
| `MiniToolbarSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L131) |
| `MinimumDistanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L148) |
| `MinimumDistanceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L157) |
| `MirrorComponentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L164) |
| `MirrorFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L173) |
| `MirrorIntoPartArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L182) |
| `ModalDialogActionEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L191) |
| `ModalDialogClosedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L202) |
| `ModalDialogSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L212) |
| `ModalPageSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L232) |
| `ModelChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L243) |
| `ModelHealthArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L252) |
| `ModelHealthResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L259) |
| `ModelStateInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L268) |
| `ModelStateNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L282) |
| `ModelStateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L290) |
| `ModelStateTableColumnRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L297) |
| `ModelStateTableCreatedRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L307) |
| `ModelStateTableDiagnostic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L315) |
| `ModelStateTableEvaluation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L325) |
| `ModelStateTableFeatureChoice` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L335) |
| `ModelStateTableParameter` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L344) |
| `ModelStateTableParameterCell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L353) |
| `ModelStateTableParameterChoice` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L361) |
| `ModelStateTableProperty` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L372) |
| `ModelStateTablePropertyCell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L381) |
| `ModelStateTablePropertyChoice` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L389) |
| `ModelStateTableResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L397) |
| `ModelStateTableRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L405) |
| `ModelStateTableRowRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L414) |
| `ModelStateTableSuppression` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L422) |
| `ModelStateTableSuppressionCell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L431) |
| `ModelStateTableVerification` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L439) |
| `ModelStateTableView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L447) |
| `ModelStatesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L8) |
| `ModelTreeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L15) |
| `MoveFreeformVerticesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L26) |
| `MoveSketchDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L35) |
| `NameValueEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L44) |
| `NameValueMap` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L51) |
| `NamedViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L55) |
| `NamedViewRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L63) |
| `NamedViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L71) |
| `NearestPointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L78) |
| `NearestPointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L86) |
| `NewOccurrencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L95) |
| `NormalDebugResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L102) |
| `OKResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L109) |
| `ObjectRefList` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L115) |
| `ObjectRenamedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L119) |
| `ObjectVisibilityView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L132) |
| `OccurrenceDOFInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L142) |
| `OccurrenceEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L156) |
| `OccurrenceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L169) |
| `OccurrenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L196) |
| `OccurrencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L203) |
| `OffsetPlanarWireArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L210) |
| `OffsetPlanarWireResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L222) |
| `OffsetSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L230) |
| `OffsetSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L242) |
| `OpenDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L251) |
| `OptionGroupView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L272) |
| `OrientationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L284) |
| `OrientationsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L291) |
| `PanelBreadcrumbClickedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L298) |
| `PanelCanvas2DSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L308) |
| `PanelControlSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L327) |
| `PanelFooterSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L395) |
| `PanelPlotSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L408) |
| `PanelReferenceRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L421) |
| `PanelReferencesChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L429) |
| `PanelValueChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L441) |
| `ParameterChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L452) |
| `ParameterConvertArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L8) |
| `ParameterDetail` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L16) |
| `ParameterExportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L41) |
| `ParameterExpressionListArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L48) |
| `ParameterGroupAddArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L58) |
| `ParameterGroupDeleteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L67) |
| `ParameterGroupDisplayNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L75) |
| `ParameterGroupInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L83) |
| `ParameterGroupMemberArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L93) |
| `ParameterImportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L101) |
| `ParameterImportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L108) |
| `ParameterInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L116) |
| `ParameterNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L127) |
| `ParameterNamesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L134) |
| `ParameterRenameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L141) |
| `ParameterSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L149) |
| `ParameterSettingsInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L159) |
| `ParameterSettingsUpdateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L173) |
| `ParameterSweepArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L187) |
| `ParameterSweepResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L194) |
| `ParameterToleranceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L201) |
| `ParameterUpdateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L213) |
| `PartDesignViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L229) |
| `PartDesignViewRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L248) |
| `PartDesignViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L255) |
| `PartDesignViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L262) |
| `PartOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L269) |
| `PatchDockableWindowControlsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L280) |
| `Path3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L288) |
| `PatternElementInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L297) |
| `PatternInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L306) |
| `PatternListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L317) |
| `PlaceByDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L324) |
| `PlaceByDefinitionBatchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L333) |
| `PlaceByDefinitionBatchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L341) |
| `PlaceOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L348) |
| `PlanSketchMoveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L357) |
| `PlanSketchMoveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L368) |
| `PlateInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L377) |
| `PlatesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L387) |
| `PlotAxisSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L394) |
| `PlotReferenceLine` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L405) |
| `PlotSeriesSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L414) |
| `PointCloudCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L427) |
| `PointCloudCropInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L435) |
| `PointCloudInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L446) |
| `PointCloudNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L461) |
| `PointCloudSpaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L8) |
| `PointCloudSpaceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L16) |
| `PositionalInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L24) |
| `PositionalResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L32) |
| `PositionalsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L39) |
| `PressKeyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L46) |
| `PressKeyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L56) |
| `ProblemEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L63) |
| `Profile3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L73) |
| `ProfileInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L83) |
| `ProgressCancelledEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L93) |
| `ProjectCutEdgesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L102) |
| `ProjectGeometryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L109) |
| `ProjectGeometryResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L118) |
| `ProjectSilhouetteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L126) |
| `PromptAnsweredEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L136) |
| `PropertyChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L147) |
| `PropertyInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L161) |
| `PropertyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L171) |
| `PunchesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L178) |
| `RectangularPatternFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L185) |
| `RedefineWorkPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L198) |
| `RedefineWorkPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L213) |
| `ReferenceKeysResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L220) |
| `RegionPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L227) |
| `RegionPropertiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L236) |
| `RegisterBalloonTipArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L250) |
| `RegisterClientApplicationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L260) |
| `RegisterClientApplicationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L267) |
| `RegisterColorMapperArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L274) |
| `RegisterDocumentSubTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L282) |
| `RegisterEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L291) |
| `RegisterHelpContextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L299) |
| `RegisterParallelEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L307) |
| `RemoveAttachmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L314) |
| `RemoveDocumentInterestArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L322) |
| `RemoveManipulatorsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L331) |
| `RemoveMiniToolbarArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L338) |
| `RemoveOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L345) |
| `RemoveSheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L352) |
| `RemoveViewCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L359) |
| `RenameFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L366) |
| `RenamePartDesignViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L374) |
| `RenameViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L382) |
| `RenameWorkSurfaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L391) |
| `ReorderFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L399) |
| `RepRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L407) |
| `ReplaceFileReferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L414) |
| `ReplaceOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L423) |
| `RepositionPatternElementArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L431) |
| `RepresentationEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L440) |
| `RepresentationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L449) |
| `RequiresUpdateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L459) |
| `ResetBindingArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L8) |
| `ResolveSketchReferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L15) |
| `ResolveSketchReferenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L22) |
| `ResolveThreadArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L32) |
| `RetrievableDimensionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L43) |
| `RetrievableDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L53) |
| `RetrieveDimensionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L60) |
| `RetrievedDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L69) |
| `RevisionTableRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L76) |
| `RibbonControlInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L85) |
| `RibbonItemInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L104) |
| `RibbonPanelInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L114) |
| `RibbonSelectorInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L123) |
| `RibbonTabInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L131) |
| `RotateViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L139) |
| `SaveCopyAsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L147) |
| `SaveDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L156) |
| `SaveDocumentAsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L163) |
| `SaveDocumentResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L171) |
| `SaveOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L179) |
| `SaveWarning` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L188) |
| `ScalarEdit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L199) |
| `ScriptRunArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L207) |
| `ScriptRunResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L215) |
| `ScrollViewportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L229) |
| `ScrollViewportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L242) |
| `SearchCommandsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L249) |
| `SearchCommandsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L256) |
| `SelectArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L263) |
| `SelectionChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L271) |
| `SelectionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L280) |
| `SetActiveSheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L289) |
| `SetAddInLoadBehaviorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L296) |
| `SetAliasArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L304) |
| `SetAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L312) |
| `SetAssemblyFeaturesSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L321) |
| `SetAssemblyOptionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L329) |
| `SetAssemblyParticipantPathsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L336) |
| `SetAssemblyParticipantsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L344) |
| `SetAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L352) |
| `SetBOMStructureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L363) |
| `SetBOMStructureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L371) |
| `SetBendOrderArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L379) |
| `SetBlockDefinitionColorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L386) |
| `SetBlockInstanceColorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L394) |
| `SetBrowserPaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L403) |
| `SetCameraArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L410) |
| `SetChordArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L424) |
| `SetClientGraphicsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L432) |
| `SetClientGraphicsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L442) |
| `SetClientGraphicsVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L451) |
| `SetColorSchemeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L459) |
| `SetCommandStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L8) |
| `SetConstraintLimitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L18) |
| `SetContextMenuArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L26) |
| `SetDimensionInspectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L35) |
| `SetDimensionTextStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L43) |
| `SetDimensionToleranceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L55) |
| `SetDisplayModeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L63) |
| `SetDisplaySettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L70) |
| `SetDockableWindowArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L78) |
| `SetDockableWindowReferencesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L85) |
| `SetDockableWindowValueArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L94) |
| `SetDockableWindowVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L103) |
| `SetDocumentUnitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L111) |
| `SetEndOfFeaturesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L124) |
| `SetEndOfPartArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L131) |
| `SetEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L138) |
| `SetFeatureSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L148) |
| `SetFlexibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L156) |
| `SetFlexibleChildArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L165) |
| `SetFlexibleOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L174) |
| `SetFreeformLevelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L182) |
| `SetHighlightSetColorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L190) |
| `SetImposedMotionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L198) |
| `SetJointFlipArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L208) |
| `SetJointLimitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L216) |
| `SetJointOriginArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L224) |
| `SetJointStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L237) |
| `SetLayoutArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L249) |
| `SetLightArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L257) |
| `SetLightingStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L265) |
| `SetManipulatorsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L272) |
| `SetMarkingMenuArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L281) |
| `SetMeshColorsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L288) |
| `SetMiniToolbarArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L296) |
| `SetModelReferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L303) |
| `SetModelReferenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L310) |
| `SetModelStateTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L317) |
| `SetNodeSelectableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L329) |
| `SetNodeTransformArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L338) |
| `SetNodeVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L347) |
| `SetNormalDebugArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L356) |
| `SetNoticeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L363) |
| `SetObjectVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L370) |
| `SetOccurrenceStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L377) |
| `SetOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L390) |
| `SetPartDesignViewBodyVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L399) |
| `SetPartDesignViewCollectionVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L408) |
| `SetPartDesignViewOptionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L417) |
| `SetPatternElementSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L428) |
| `SetPatternSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L437) |
| `SetPointCloudCropActiveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L445) |
| `SetPointCloudDensityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L454) |
| `SetPointCloudDisplayModeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L8) |
| `SetPointCloudScaleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L16) |
| `SetPointCloudTransformArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L24) |
| `SetPointCloudVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L32) |
| `SetPositionalOverrideArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L40) |
| `SetPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L50) |
| `SetSettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L60) |
| `SetSheetMetalStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L67) |
| `SetSheetRevisionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L90) |
| `SetSketch3DPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L98) |
| `SetSketchCustomLineTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L107) |
| `SetSketchEntityFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L117) |
| `SetSketchPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L125) |
| `SetSketchSettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L134) |
| `SetSplineHandleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L142) |
| `SetStandardArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L154) |
| `SetStatusTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L161) |
| `SetSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L168) |
| `SetTextFontArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L177) |
| `SetTextFontResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L187) |
| `SetTitleBlockArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L195) |
| `SetViewDisplayArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L203) |
| `SetViewLabelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L211) |
| `SetViewportLegendArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L224) |
| `SetVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L231) |
| `SetVisibleOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L240) |
| `SetWorkFeatureVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L248) |
| `SetWorkSurfaceVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L256) |
| `SetWorkspaceLayoutArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L264) |
| `SettingsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L271) |
| `ShadedDisplayModeOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L278) |
| `ShadowSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L288) |
| `SheetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L299) |
| `SheetMetalStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L322) |
| `SheetMetalStyleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L348) |
| `SheetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L355) |
| `ShowBalloonTipArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L362) |
| `ShowBalloonTipResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L369) |
| `ShowFileDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L376) |
| `ShowModalDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L389) |
| `ShowPromptArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L396) |
| `ShowPromptResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L407) |
| `ShowTaskPanelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L415) |
| `ShowTriadArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L422) |
| `ShowWebDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L429) |
| `ShrinkwrapCreateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L436) |
| `Sketch3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L448) |
| `Sketch3DEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L8) |
| `Sketch3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L25) |
| `SketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L43) |
| `SketchAxisAlignment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L50) |
| `SketchBlockDefinitionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L59) |
| `SketchBlockInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L70) |
| `SketchCoordinateFrameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L84) |
| `SketchCoordinateFrameEdit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L91) |
| `SketchCoordinateFrameView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L101) |
| `SketchCustomLineTypeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L113) |
| `SketchDependent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L123) |
| `SketchDependentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L132) |
| `SketchEditEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L139) |
| `SketchEntityFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L150) |
| `SketchEntityFormatView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L157) |
| `SketchEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L166) |
| `SketchFormatModesView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L184) |
| `SketchFrameOrigin` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L191) |
| `SketchInferenceScopeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L201) |
| `SketchInferenceScopeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L208) |
| `SketchInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L217) |
| `SketchMoveDimensionChange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L239) |
| `SketchMoveGeometricChange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L249) |
| `SketchOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L259) |
| `SketchOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L272) |
| `SketchRectangleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L286) |
| `SketchRectangleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L295) |
| `SketchReferenceKeyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L303) |
| `SketchSettingsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L310) |
| `SketchTextResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L317) |
| `SlotRepick` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L325) |
| `SnapConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L333) |
| `SolveSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L342) |
| `SolveSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L353) |
| `SplineHandleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L364) |
| `StandardStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L373) |
| `StandardStyleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L384) |
| `StatusTextResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L391) |
| `StringFromValueArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L398) |
| `StringResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L406) |
| `StrokeSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L413) |
| `StyleChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L423) |
| `StyleLibrariesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L431) |
| `StyleLibraryInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L438) |
| `SubmitCommandLineArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L447) |
| `SubstituteComponentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L454) |
| `SuppressOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L8) |
| `SymmetryGetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L16) |
| `SymmetryRealizeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L23) |
| `SymmetryRealizeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L35) |
| `SymmetrySetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L44) |
| `SymmetryState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L56) |
| `TableRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L68) |
| `TaskPanelAppliedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L76) |
| `TaskPanelClosedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L85) |
| `TaskPanelSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L95) |
| `TextStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L118) |
| `ThemeChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L127) |
| `ThemeSummary` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L136) |
| `ThemeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L145) |
| `ThreadInfoResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L154) |
| `ThreadTableQueryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L173) |
| `ThreadTableQueryResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L183) |
| `TitleBlockField` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L193) |
| `TitleBlockFieldsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L202) |
| `TitleBlockFieldsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L209) |
| `ToleranceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L217) |
| `TopologyRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L228) |
| `TransactionBeginArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L237) |
| `TransactionEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L244) |
| `TransactionHistory` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L254) |
| `TransactionHistoryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L264) |
| `TransactionHistoryEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L271) |
| `TransactionJumpToArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L279) |
| `Transform3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L287) |
| `Transform3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L300) |
| `TransformOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L308) |
| `TransformSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L316) |
| `TransformSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L329) |
| `TreeNode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L336) |
| `TriadDragEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L346) |
| `TriadSegmentEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L359) |
| `TriadSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L369) |
| `UndoState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L382) |
| `UnfoldResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L392) |
| `UnitStringArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L399) |
| `UnitsTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L406) |
| `UnitsTypeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L413) |
| `UnregisterClientApplicationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L420) |
| `UpdateAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L427) |
| `UpdateClientGraphicsScalarsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L444) |
| `UpdateDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L455) |
| `UpdateDocumentResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L8) |
| `UpdateInteractionGraphicsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L16) |
| `UpdateMiniToolbarArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L24) |
| `UpdateModalDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L32) |
| `UpdateProgressArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L39) |
| `UpdateProgressResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L48) |
| `UpdateTaskPanelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L56) |
| `ValidateBodyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L63) |
| `ValidateBodyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L71) |
| `ValueResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L79) |
| `ViewCurvesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L86) |
| `ViewCurvesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L93) |
| `ViewFrameInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L100) |
| `ViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L110) |
| `ViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L122) |
| `ViewTabInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L129) |
| `ViewportLegendSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L139) |
| `WebDialogChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L161) |
| `WebDialogSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L171) |
| `WireInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L183) |
| `WirePolyline` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L196) |
| `WireframeDisplayModeOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L204) |
| `WorkAxisInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L213) |
| `WorkPlaneInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L232) |
| `WorkPlaneRefSlot` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L262) |
| `WorkPlaneScalar` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L271) |
| `WorkPointInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L281) |
| `WorkSurfaceDetailResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L300) |
| `WorkSurfaceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L307) |
| `WorkSurfaceRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L322) |
| `WorkspaceLayoutSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L329) |

## featureargs

| Type or trait | Source |
| --- | --- |
| `AlignSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L8) |
| `Arg` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L28) |
| `BendOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L34) |
| `BendPart` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L50) |
| `BlendCurve` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L68) |
| `Boss` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L91) |
| `BoundaryPatch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L105) |
| `BridgeSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L124) |
| `Chamfer` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L137) |
| `Coil` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L165) |
| `Combine` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L193) |
| `ConvertToBaseFeature` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L211) |
| `CoreCavity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L225) |
| `CornerRoundEdgeSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L239) |
| `CurveEndpointSnap` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L247) |
| `CvCurve` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L259) |
| `CvSculpt` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L278) |
| `CvSculptDelta` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L295) |
| `CvSculptFalloff` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L306) |
| `DatumLabel` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L314) |
| `Deform` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L322) |
| `DeleteFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L342) |
| `DirectEdit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L355) |
| `Draft` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L376) |
| `EditPointCurve` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L395) |
| `Emboss` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L414) |
| `Extend` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L437) |
| `Extrude` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L8) |
| `FaceOffset` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L43) |
| `FacePair` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L57) |
| `FairSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L65) |
| `FillSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L86) |
| `Fillet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L99) |
| `FilletEdgeSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L127) |
| `FilletRadiusPoint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L138) |
| `FitSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L146) |
| `FlangeEdgeSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L161) |
| `FlangeWidthExtent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L169) |
| `FreeformBox` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L179) |
| `FreeformPlane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L194) |
| `FreeformQuadBall` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L208) |
| `FullRoundFillet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L221) |
| `GeomEdgeSel` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L235) |
| `GeomFaceSel` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L243) |
| `Grill` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L251) |
| `Hole` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L265) |
| `HoleClearance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L327) |
| `Hull` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L339) |
| `Lip` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L58) |
| `Loft` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L73) |
| `LoftAreaStop` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L121) |
| `LoftEnd` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L129) |
| `LoftRail` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L139) |
| `LoftSection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L148) |
| `Mesh` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L164) |
| `MidSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L177) |
| `Mirror` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L192) |
| `ModelTolerance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L215) |
| `MoveBody` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L228) |
| `MoveBodyOp` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L242) |
| `MoveFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L256) |
| `NetworkSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L272) |
| `NonParametricBaseFeature` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L285) |
| `PatternBoundary` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L304) |
| `PatternCircular` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L314) |
| `PatternPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L334) |
| `PatternRectangular` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L347) |
| `PatternSketchDriven` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L369) |
| `RebuildSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L382) |
| `ReplaceFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L401) |
| `Rest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L415) |
| `Revolve` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L431) |
| `Rib` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L8) |
| `RuleFillet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L34) |
| `RuledSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L47) |
| `Sculpt` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L69) |
| `SculptSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L84) |
| `SheetMetalBend` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L92) |
| `SheetMetalContourFlange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L108) |
| `SheetMetalContourRoll` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L128) |
| `SheetMetalCorner` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L143) |
| `SheetMetalCornerSeam` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L165) |
| `SheetMetalCosmeticBend` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L188) |
| `SheetMetalCut` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L203) |
| `SheetMetalFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L219) |
| `SheetMetalFlange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L234) |
| `SheetMetalFold` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L266) |
| `SheetMetalHem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L283) |
| `SheetMetalLip` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L305) |
| `SheetMetalLoftedFlange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L322) |
| `SheetMetalPunch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L344) |
| `SheetMetalRefold` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L364) |
| `SheetMetalRip` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L376) |
| `SheetMetalUnfold` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L399) |
| `Shell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L411) |
| `ShellFaceThickness` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L430) |
| `Simplify` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L439) |
| `SnapFit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L452) |
| `Split` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L8) |
| `SplitSolid` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L20) |
| `Stitch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L41) |
| `SurfaceFillet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L54) |
| `SurfaceOffset` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L75) |
| `SurfacingEntityRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L87) |
| `Sweep` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L98) |
| `SweepTwistStation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L133) |
| `Thicken` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L141) |
| `Thread` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L160) |
| `ToleranceFrame` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L183) |
| `Trim` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L193) |
| `Unwrap` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L216) |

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
| `Analysis` | `continuity` | `METHOD_ANALYSIS_CONTINUITY` |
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
| `Body` | `edge_evaluate` | `METHOD_BODY_EDGE_EVALUATE` |
| `Body` | `edge_geometry` | `METHOD_BODY_EDGE_GEOMETRY` |
| `Body` | `existing_facets` | `METHOD_BODY_EXISTING_FACETS` |
| `Body` | `existing_strokes` | `METHOD_BODY_EXISTING_STROKES` |
| `Body` | `face_calculate_facets` | `METHOD_FACE_CALCULATE_FACETS` |
| `Body` | `face_calculate_strokes` | `METHOD_FACE_CALCULATE_STROKES` |
| `Body` | `face_evaluate` | `METHOD_BODY_FACE_EVALUATE` |
| `Body` | `face_geometry` | `METHOD_BODY_FACE_GEOMETRY` |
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
| `Collections` | `assign_bodies` | `METHOD_COLLECTIONS_ASSIGN_BODIES` |
| `Collections` | `create` | `METHOD_COLLECTIONS_CREATE` |
| `Collections` | `delete` | `METHOD_COLLECTIONS_DELETE` |
| `Collections` | `list` | `METHOD_COLLECTIONS_LIST` |
| `Collections` | `rename` | `METHOD_COLLECTIONS_RENAME` |
| `Collections` | `set_properties` | `METHOD_COLLECTIONS_SET_PROPERTIES` |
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
| `Constrain` | `glyph_visibility` | `METHOD_SKETCH_CONSTRAINT_GLYPH_VISIBILITY` |
| `Constrain` | `set_all_glyphs_visible` | `METHOD_SKETCH_SET_ALL_CONSTRAINT_GLYPHS_VISIBILITY` |
| `Constrain` | `set_glyph_visible` | `METHOD_SKETCH_SET_CONSTRAINT_GLYPH_VISIBILITY` |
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
| `Dialogs` | `close_modal` | `METHOD_DIALOGS_CLOSE_MODAL` |
| `Dialogs` | `close_web_dialog` | `METHOD_DIALOGS_CLOSE_WEB_DIALOG` |
| `Dialogs` | `list_web_views` | `METHOD_DIALOGS_LIST_WEB_VIEWS` |
| `Dialogs` | `show_file_dialog` | `METHOD_DIALOGS_SHOW_FILE_DIALOG` |
| `Dialogs` | `show_modal` | `METHOD_DIALOGS_SHOW_MODAL` |
| `Dialogs` | `show_web_dialog` | `METHOD_DIALOGS_SHOW_WEB_DIALOG` |
| `Dialogs` | `update_modal` | `METHOD_DIALOGS_UPDATE_MODAL` |
| `Dimension` | `add` | `METHOD_SKETCH_ADD_DIMENSION` |
| `Dimension` | `add_with` | `METHOD_SKETCH_ADD_DIMENSION` |
| `Dimension` | `delete` | `METHOD_SKETCH_DELETE_DIMENSION` |
| `Dimension` | `move_` | `METHOD_SKETCH_MOVE_DIMENSION` |
| `Dimension` | `edit` | `METHOD_SKETCH_DRIVE_DIMENSION` |
| `Display` | `options` | `METHOD_DISPLAY_GET_OPTIONS` |
| `Display` | `set_options` | `METHOD_DISPLAY_SET_OPTIONS` |
| `Display` | `set_settings` | `METHOD_DOCUMENT_SET_DISPLAY_SETTINGS` |
| `Display` | `settings` | `METHOD_DOCUMENT_GET_DISPLAY_SETTINGS` |
| `DockableWindows` | `append_log` | `METHOD_DOCKABLE_WINDOWS_APPEND_LOG` |
| `DockableWindows` | `delete` | `METHOD_DOCKABLE_WINDOWS_DELETE` |
| `DockableWindows` | `list` | `METHOD_DOCKABLE_WINDOWS_LIST` |
| `DockableWindows` | `patch_controls` | `METHOD_DOCKABLE_WINDOWS_PATCH_CONTROLS` |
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
| `Documents` | `load_full` | `METHOD_DOCUMENTS_LOAD_FULL` |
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
| `Features` | `dependencies` | `METHOD_FEATURES_DEPENDENCIES` |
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
| `Freeform` | `convert_to_nurbs` | `METHOD_FREEFORM_CONVERT_TO_NURBS` |
| `Freeform` | `crease_edges` | `METHOD_FREEFORM_CREASE_EDGES` |
| `Freeform` | `get_cage` | `METHOD_FREEFORM_GET_CAGE` |
| `Freeform` | `move_vertices` | `METHOD_FREEFORM_MOVE_VERTICES` |
| `Freeform` | `set_level` | `METHOD_FREEFORM_SET_LEVEL` |
| `Graphics` | `color_mappers` | `METHOD_CLIENT_GRAPHICS_LIST_MAPPERS` |
| `Graphics` | `delete` | `METHOD_CLIENT_GRAPHICS_DELETE` |
| `Graphics` | `delete_legend` | `METHOD_CLIENT_GRAPHICS_DELETE_LEGEND` |
| `Graphics` | `legends` | `METHOD_CLIENT_GRAPHICS_LIST_LEGENDS` |
| `Graphics` | `list` | `METHOD_CLIENT_GRAPHICS_LIST` |
| `Graphics` | `register_color_mapper` | `METHOD_CLIENT_GRAPHICS_REGISTER_MAPPER` |
| `Graphics` | `set` | `METHOD_CLIENT_GRAPHICS_SET` |
| `Graphics` | `set_legend` | `METHOD_CLIENT_GRAPHICS_SET_LEGEND` |
| `Graphics` | `set_node_selectable` | `METHOD_GRAPHICS_NODE_SET_SELECTABLE` |
| `Graphics` | `set_node_transform` | `METHOD_GRAPHICS_NODE_SET_TRANSFORM` |
| `Graphics` | `set_node_visible` | `METHOD_GRAPHICS_NODE_SET_VISIBLE` |
| `Graphics` | `set_visible` | `METHOD_CLIENT_GRAPHICS_SET_VISIBLE` |
| `Graphics` | `update_scalars` | `METHOD_CLIENT_GRAPHICS_UPDATE_SCALARS` |
| `Help` | `display` | `METHOD_HELP_DISPLAY` |
| `Help` | `language_info` | `METHOD_LANGUAGE_INFO` |
| `Help` | `path` | `METHOD_HELP_PATH` |
| `Help` | `register_context` | `METHOD_HELP_REGISTER_CONTEXT` |
| `Inspect` | `deviation_map` | `METHOD_INSPECT_DEVIATION_MAP` |
| `Inspect` | `set_diagnostic_shading` | `METHOD_INSPECT_SET_DIAGNOSTIC_SHADING` |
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
| `ModelStates` | `get_table` | `METHOD_MODEL_STATES_GET_TABLE` |
| `ModelStates` | `list` | `METHOD_MODEL_STATES_LIST` |
| `ModelStates` | `rename` | `METHOD_MODEL_STATES_RENAME` |
| `ModelStates` | `set_table` | `METHOD_MODEL_STATES_SET_TABLE` |
| `ModelStates` | `verify_table` | `METHOD_MODEL_STATES_VERIFY_TABLE` |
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
| `PartDesignViews` | `activate` | `METHOD_PART_DESIGN_VIEWS_ACTIVATE` |
| `PartDesignViews` | `camera` | `METHOD_PART_DESIGN_VIEWS_GET_CAMERA` |
| `PartDesignViews` | `capture_camera` | `METHOD_PART_DESIGN_VIEWS_CAPTURE_CAMERA` |
| `PartDesignViews` | `copy` | `METHOD_PART_DESIGN_VIEWS_COPY` |
| `PartDesignViews` | `delete` | `METHOD_PART_DESIGN_VIEWS_DELETE` |
| `PartDesignViews` | `list` | `METHOD_PART_DESIGN_VIEWS_LIST` |
| `PartDesignViews` | `rename` | `METHOD_PART_DESIGN_VIEWS_RENAME` |
| `PartDesignViews` | `set_body_visibility` | `METHOD_PART_DESIGN_VIEWS_SET_BODY_VISIBILITY` |
| `PartDesignViews` | `set_collection_visibility` | `METHOD_PART_DESIGN_VIEWS_SET_COLLECTION_VISIBILITY` |
| `PartDesignViews` | `set_options` | `METHOD_PART_DESIGN_VIEWS_SET_OPTIONS` |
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
| `Sketch` | `add_associative_entity` | `METHOD_SKETCH_ADD_ASSOCIATIVE_ENTITY` |
| `Sketch` | `add_block_instance` | `METHOD_SKETCH_ADD_BLOCK_INSTANCE` |
| `Sketch` | `add_entity` | `METHOD_SKETCH_ADD_ENTITY` |
| `Sketch` | `add_fill_region` | `METHOD_SKETCH_ADD_FILL_REGION` |
| `Sketch` | `add_image` | `METHOD_SKETCH_ADD_IMAGE` |
| `Sketch` | `add_text` | `METHOD_SKETCH_ADD_TEXT` |
| `Sketch` | `add_text_with` | `METHOD_SKETCH_ADD_TEXT` |
| `Sketch` | `auto_dimension` | `METHOD_SKETCH_AUTO_DIMENSION` |
| `Sketch` | `block_definitions` | `METHOD_SKETCH_BLOCK_DEFINITION_LIST` |
| `Sketch` | `block_instances` | `METHOD_SKETCH_LIST_BLOCK_INSTANCES` |
| `Sketch` | `commit_move` | `METHOD_SKETCH_COMMIT_MOVE` |
| `Sketch` | `constraint_status` | `METHOD_SKETCH_CONSTRAINT_STATUS` |
| `Sketch` | `constraints` | `METHOD_SKETCH_CONSTRAINTS` |
| `Sketch` | `coordinate_frame` | `METHOD_SKETCH_GET_COORDINATE_FRAME` |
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
| `Sketch` | `explode_block_instance` | `METHOD_SKETCH_EXPLODE_BLOCK_INSTANCE` |
| `Sketch` | `format_modes` | `METHOD_SKETCH_GET_FORMAT_MODES` |
| `Sketch` | `get` | `METHOD_SKETCH_GET` |
| `Sketch` | `get_custom_line_type` | `METHOD_SKETCH_GET_CUSTOM_LINE_TYPE` |
| `Sketch` | `get_text` | `METHOD_SKETCH_GET_TEXT` |
| `Sketch` | `inference_options` | `METHOD_SKETCH_GET_INFERENCE_OPTIONS` |
| `Sketch` | `inference_scope` | `METHOD_SKETCH_GET_INFERENCE_SCOPE` |
| `Sketch` | `list` | `METHOD_SKETCH_LIST` |
| `Sketch` | `offset` | `METHOD_SKETCH_OFFSET` |
| `Sketch` | `offset_chain` | `METHOD_SKETCH_OFFSET` |
| `Sketch` | `plan_move` | `METHOD_SKETCH_PLAN_MOVE` |
| `Sketch` | `preview_coordinate_frame` | `METHOD_SKETCH_PREVIEW_COORDINATE_FRAME` |
| `Sketch` | `profiles` | `METHOD_SKETCH_PROFILES` |
| `Sketch` | `project` | `METHOD_SKETCH_PROJECT` |
| `Sketch` | `project_cut_edges` | `METHOD_SKETCH_PROJECT_CUT_EDGES` |
| `Sketch` | `project_silhouette` | `METHOD_SKETCH_PROJECT_SILHOUETTE` |
| `Sketch` | `rectangle` | `METHOD_SKETCH_RECTANGLE` |
| `Sketch` | `reference_key` | `METHOD_SKETCH_REFERENCE_KEY` |
| `Sketch` | `region_properties` | `METHOD_SKETCH_REGION_PROPERTIES` |
| `Sketch` | `resolve_reference` | `METHOD_SKETCH_RESOLVE_REFERENCE` |
| `Sketch` | `set_block_definition_color` | `METHOD_SKETCH_SET_BLOCK_DEFINITION_COLOR` |
| `Sketch` | `set_block_instance_color` | `METHOD_SKETCH_SET_BLOCK_INSTANCE_COLOR` |
| `Sketch` | `set_coordinate_frame` | `METHOD_SKETCH_SET_COORDINATE_FRAME` |
| `Sketch` | `set_custom_line_type` | `METHOD_SKETCH_SET_CUSTOM_LINE_TYPE` |
| `Sketch` | `set_entity_format` | `METHOD_SKETCH_SET_ENTITY_FORMAT` |
| `Sketch` | `set_format_modes` | `METHOD_SKETCH_SET_FORMAT_MODES` |
| `Sketch` | `set_inference_options` | `METHOD_SKETCH_SET_INFERENCE_OPTIONS` |
| `Sketch` | `set_inference_scope` | `METHOD_SKETCH_SET_INFERENCE_SCOPE` |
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
| `Symmetry` | `get` | `METHOD_SYMMETRY_GET` |
| `Symmetry` | `realize` | `METHOD_SYMMETRY_REALIZE` |
| `Symmetry` | `set` | `METHOD_SYMMETRY_SET` |
| `TaskPanels` | `close` | `METHOD_TASK_PANEL_CLOSE` |
| `TaskPanels` | `show` | `METHOD_TASK_PANEL_SHOW` |
| `TaskPanels` | `update` | `METHOD_TASK_PANEL_UPDATE` |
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
| `TransientBRep` | `to_definition` | `METHOD_BREP_TO_DEFINITION` |
| `TransientBRep` | `transform` | `METHOD_BREP_TRANSFORM` |
| `Triad` | `get` | `METHOD_TRIAD_GET` |
| `Triad` | `hide` | `METHOD_TRIAD_HIDE` |
| `Triad` | `show` | `METHOD_TRIAD_SHOW` |
| `Triad` | `update` | `METHOD_TRIAD_UPDATE` |
| `UI` | `activate_environment` | `METHOD_UI_ACTIVATE_ENVIRONMENT` |
| `UI` | `activate_parallel_environment` | `METHOD_UI_ACTIVATE_PARALLEL_ENVIRONMENT` |
| `UI` | `exit_parallel_environment` | `METHOD_UI_EXIT_PARALLEL_ENVIRONMENT` |
| `UI` | `marking_menu` | `METHOD_UI_GET_MARKING_MENU` |
| `UI` | `object_visibility` | `METHOD_UI_GET_OBJECT_VISIBILITY` |
| `UI` | `register_environment` | `METHOD_UI_REGISTER_ENVIRONMENT` |
| `UI` | `register_parallel_environment` | `METHOD_UI_REGISTER_PARALLEL_ENVIRONMENT` |
| `UI` | `search` | `METHOD_UI_SEARCH` |
| `UI` | `set_context_menu` | `METHOD_UI_SET_CONTEXT_MENU` |
| `UI` | `set_marking_menu` | `METHOD_UI_SET_MARKING_MENU` |
| `UI` | `set_object_visibility` | `METHOD_UI_SET_OBJECT_VISIBILITY` |
| `UI` | `set_workspace_layout` | `METHOD_UI_SET_WORKSPACE_LAYOUT` |
| `UI` | `workspace_layout` | `METHOD_UI_GET_WORKSPACE_LAYOUT` |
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
