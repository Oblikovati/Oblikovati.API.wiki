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
| `AutomationEffect` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L237) |
| `AvailableUpdateInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L248) |
| `BOMStructure` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L280) |
| `BOMViewKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L291) |
| `BSplineCurve2dDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L296) |
| `BSplineCurveDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L309) |
| `BSplineSurfaceDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L322) |
| `BackFaceCullingEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L340) |
| `BackgroundTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L351) |
| `BaseViewOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L372) |
| `BendPartType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L392) |
| `BendTransition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L399) |
| `BooleanType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L419) |
| `BorderLabelMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L428) |
| `Box` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L445) |
| `Box2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L453) |
| `BreakOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L463) |
| `BrepBodyDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L10) |
| `BrepCurveDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L21) |
| `BrepDefinitionIssue` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L41) |
| `BrepEdgeDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L49) |
| `BrepEdgeUseDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L59) |
| `BrepFaceDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L70) |
| `BrepLoopDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L83) |
| `BrepLumpDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L90) |
| `BrepShellDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L98) |
| `BrepSurfaceDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L105) |
| `BrepVertexDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L125) |
| `BrepWireDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L134) |
| `BrowserNodeStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L141) |
| `ButtonStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L171) |
| `CachedGraphicsStatusEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L188) |
| `CalloutSeverity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L197) |
| `Canvas2DKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L222) |
| `ChamferConcaveStrategy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L251) |
| `ChamferType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L265) |
| `ClientGraphicsTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L344) |
| `Color` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L352) |
| `Color3` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L363) |
| `ColorBindingEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L372) |
| `ColorSourceTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L377) |
| `CommandPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L396) |
| `ConstraintInferenceKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L435) |
| `ConstraintInferencePriority` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L440) |
| `ConstraintStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L460) |
| `Containment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L26) |
| `ControlKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L51) |
| `CoordinateSystemType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L75) |
| `CornerReliefPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L93) |
| `CornerReliefShape` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L98) |
| `CornerSeamDefinitionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L108) |
| `CornerSeamType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L128) |
| `CropBreakMarkLineType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L139) |
| `Curve2dType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L158) |
| `CurveGeometryForm` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L168) |
| `CurveType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L173) |
| `CustomPropertyPrecision` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L184) |
| `CustomPropertyType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L192) |
| `DSDOFImposedMotionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L208) |
| `DSJointType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L228) |
| `DXFVersion` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L241) |
| `DeriveStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L264) |
| `Dimension3DConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L345) |
| `DimensionConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L350) |
| `DimensionDisplayType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L367) |
| `DimensionTolerance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L379) |
| `DimensionToleranceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L390) |
| `DimensionUnit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L395) |
| `DirectEditOperationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L406) |
| `DisplayModeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L435) |
| `DisplayModeSourceTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L440) |
| `DisplayQualityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L445) |
| `DisplaySeparateColorsTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L450) |
| `DisplayTransformBehaviorEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L455) |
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
| `Geometric3DConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L119) |
| `GeometricCharacteristic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L124) |
| `GeometricConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L129) |
| `GeometricEdgeRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L134) |
| `GeometryMoveableStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L144) |
| `GraphicsColorBinding` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L155) |
| `GraphicsLane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L175) |
| `GraphicsLineType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L201) |
| `GraphicsNormalBinding` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L209) |
| `GraphicsPointStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L235) |
| `GraphicsPrimitiveKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L243) |
| `GraphicsSelectabilityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L248) |
| `GraphicsVisibilityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L270) |
| `GridCell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L275) |
| `GridTrack` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L285) |
| `GridTrackKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L301) |
| `GroundShadowEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L321) |
| `HatchPattern` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L337) |
| `HeadsUpDisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L342) |
| `HealthStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L362) |
| `HelicalShapeDefinitionKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L381) |
| `HelixEndKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L390) |
| `HoleNoteQuantity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L428) |
| `InspectionDimension` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L58) |
| `InspectionShape` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L67) |
| `InstallOriginKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L72) |
| `IsotropyClass` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L136) |
| `KeyChord` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L178) |
| `LegendPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L209) |
| `LightDefinitionTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L220) |
| `LightTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L237) |
| `LightingStyleTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L242) |
| `LineDefinitionSpaceEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L254) |
| `LoftAreaStop` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L295) |
| `LoftCondition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L303) |
| `LoftType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L329) |
| `LoftedFlangeOutputType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L343) |
| `Magnetic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L351) |
| `MagneticClass` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L369) |
| `MassPropertiesAccuracy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L374) |
| `MateConstraintSolutionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L388) |
| `MaterialRemoval` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L405) |
| `Matrix` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L79) |
| `Matrix2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L90) |
| `MeasureType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L433) |
| `Mechanical` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L438) |
| `MeshResolution` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L455) |
| `MessageSeverity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L8) |
| `MiniToolbarControlKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L32) |
| `ModalNavigationKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L71) |
| `ModelDiameterFromThread` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L76) |
| `ModelStatePropertyKey` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L88) |
| `ModelStateTableColumnKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L96) |
| `ModelValueType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L116) |
| `MoveOperationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L131) |
| `NewFileMetadata` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L157) |
| `NormalBindingEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L222) |
| `ObjectKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L234) |
| `ObjectRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L254) |
| `OccurrenceDOFState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L262) |
| `OccurrencePatternSuppression` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L267) |
| `OffsetCornerClosureType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L272) |
| `OpenPBRBase` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L285) |
| `OpenPBRCoat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L299) |
| `OpenPBREmission` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L317) |
| `OpenPBRFuzz` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L327) |
| `OpenPBRGeometry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L339) |
| `OpenPBRSpecular` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L357) |
| `OpenPBRSubsurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L373) |
| `OpenPBRThinFilm` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L389) |
| `OpenPBRTransmission` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L401) |
| `OrbitTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L421) |
| `OrientedBox` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L438) |
| `OverConstrainedDimensionBehavior` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L8) |
| `OverlayColorRole` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L20) |
| `PanelControlKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L70) |
| `ParamAnomaly` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L122) |
| `ParameterDisplayFormat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L132) |
| `ParameterGroupKey` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L137) |
| `ParameterKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L142) |
| `PartAnnotationScale` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L157) |
| `PartAnnotationScaleMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L175) |
| `PartDesignViewCamera` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L180) |
| `PatternBoundaryInclusion` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L223) |
| `PatternComputeType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L228) |
| `PatternOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L233) |
| `PatternPositioningMethod` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L238) |
| `PatternSpacingType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L243) |
| `PhysicalProperties` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L269) |
| `PlotAxisScale` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L299) |
| `PlotSeriesKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L316) |
| `Point` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L34) |
| `Point2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L35) |
| `PointCloudDisplayMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L330) |
| `PointInferenceKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L344) |
| `PointRenderStyleEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L362) |
| `ProjectCurveToSurfaceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L23) |
| `ProjectionDirection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L44) |
| `ProjectionTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L49) |
| `PromptRestriction` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L59) |
| `PunchRepresentationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L76) |
| `RayTracingQualityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L107) |
| `ReferenceStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L123) |
| `ReliefShape` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L138) |
| `RepresentationKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L158) |
| `Rgba` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L192) |
| `RibbonKey` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L202) |
| `RipType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L210) |
| `ScreenQuadrant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L230) |
| `SectionPlane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L248) |
| `SectionViewType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L257) |
| `ShadowDirectionEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L283) |
| `SheetOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L293) |
| `SheetSize` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L300) |
| `ShrinkwrapEnvelopeStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L327) |
| `ShrinkwrapRemoveStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L332) |
| `Sketch3DEntityKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L381) |
| `SketchEntityFormat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L448) |
| `SketchEntityKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L463) |
| `SketchFormatModes` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L46) |
| `SketchInferenceScope` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L101) |
| `SketchInferenceTypes` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L106) |
| `SketchLineType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L132) |
| `SketchMoveDimensionPolicy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L146) |
| `SketchMoveGeometricPolicy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L160) |
| `SketchPatternKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L171) |
| `SketchPointInferenceKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L179) |
| `SketchRelaxTypes` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L216) |
| `SketchSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L224) |
| `SketchTextField` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L255) |
| `SketchTextFieldKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L270) |
| `SketchTextFraction` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L280) |
| `SketchTextLineSpacing` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L288) |
| `SketchTextRun` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L296) |
| `SketchTextStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L313) |
| `SolutionNature` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L348) |
| `SplineFitMethod` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L377) |
| `SplitType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L390) |
| `StartupActionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L403) |
| `StartupSketchPlane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L432) |
| `StyleLocationEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L454) |
| `SurfaceContinuity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L8) |
| `SurfaceGeometryForm` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L28) |
| `SurfaceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L36) |
| `SweepDefinitionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L41) |
| `SweepProfileOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L46) |
| `SweepProfileScaling` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L51) |
| `SweepType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L56) |
| `TextHorizontalAlign` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L101) |
| `TextLineSpacingMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L112) |
| `TextVerticalAlign` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L128) |
| `ThemeKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L139) |
| `ThemeToken` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L147) |
| `Thermal` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L152) |
| `ThumbnailSaveOption` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L196) |
| `TitleBlockLocation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L201) |
| `Tolerance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L325) |
| `ToleranceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L369) |
| `TransactionPoint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L385) |
| `TransparencyTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L410) |
| `TriadMoveType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L420) |
| `TriadSegment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L439) |
| `UnfoldMethodType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L39) |
| `UnitVector` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L64) |
| `UnitVector2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L65) |
| `UnitsType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L56) |
| `UpdateChannel` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L91) |
| `UpdatePhase` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L102) |
| `UpdateStatusInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L131) |
| `ValueType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L147) |
| `Variant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/variant.rs#L22) |
| `Vector` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L36) |
| `Vector2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L37) |
| `ViewJustification` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L163) |
| `ViewLayout` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L168) |
| `ViewOperationTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L173) |
| `ViewOrientationTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L178) |
| `ViewTileTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L185) |
| `ViewTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L190) |
| `WindowStartupPolicy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L203) |
| `WindowState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L218) |
| `WorkAxisKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L246) |
| `WorkPlaneKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L278) |
| `WorkPointKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_011.rs#L331) |

## contract

| Type or trait | Source |
| --- | --- |
| `AddInAutomation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L7) |
| `AddInRegistry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L17) |
| `AngleConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L27) |
| `Appearance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L33) |
| `ApplicationUpdater` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L61) |
| `Arc2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L81) |
| `Arc3d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L89) |
| `AssemblyComponentDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L99) |
| `AssemblyConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L105) |
| `AssemblyConstraints` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L123) |
| `AssemblyConstraintsEnumerator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L134) |
| `AssemblyFeatures` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L145) |
| `AssemblyJoint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L155) |
| `AssemblyJointDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L184) |
| `AssemblyJointProxy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L197) |
| `AssemblyJoints` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L203) |
| `AssemblyJointsEnumerator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L213) |
| `AssemblyLoading` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L223) |
| `AssemblySymmetryConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L231) |
| `BOM` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L234) |
| `BOMRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L240) |
| `BOMView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L250) |
| `BSplineCurve` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L256) |
| `BSplineCurve2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L261) |
| `BSplineSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L266) |
| `BackgroundDisplaySettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L271) |
| `BatchSave` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L279) |
| `BatchSaveOutcome` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L298) |
| `BodyQueries` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L304) |
| `Circle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L317) |
| `Circle2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L324) |
| `ClientGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L330) |
| `ColorScheme` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L342) |
| `ColorSchemes` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L360) |
| `ColorStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L374) |
| `ColorStyles` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L394) |
| `ComponentGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L402) |
| `ComponentOccurrence` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L412) |
| `ComponentOccurrences` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L428) |
| `Cone` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L434) |
| `ConstraintGlyphVisibility` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L441) |
| `ConstraintLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_000.rs#L449) |
| `ContactSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L7) |
| `ContactSets` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L17) |
| `ContactSolver` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L27) |
| `Curve` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L35) |
| `Curve2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L51) |
| `Curve2dEvaluator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L62) |
| `CurveEvaluator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L95) |
| `CurveGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L128) |
| `CustomConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L134) |
| `Cylinder` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L142) |
| `DSDegreesOfFreedom` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L149) |
| `DSJoint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L159) |
| `DSJointDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L173) |
| `DSJoints` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L179) |
| `DerivedAssemblyComponent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L189) |
| `DesignViewRepresentation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L201) |
| `DesignViewRepresentations` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L207) |
| `DetailDrawingView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L219) |
| `DisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L225) |
| `DisplaySettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L253) |
| `Document` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L262) |
| `DocumentDirtyState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L270) |
| `DocumentIdentity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L278) |
| `DocumentInterest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L292) |
| `DocumentInterests` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L306) |
| `DocumentLifecycle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L320) |
| `DrawingBorder` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L333) |
| `DrawingDimension` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L339) |
| `DrawingDimensionStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L357) |
| `DrawingLineStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L373) |
| `DrawingSheet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L381) |
| `DrawingStandardStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L398) |
| `DrawingStylesManager` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L408) |
| `DrawingTextStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L416) |
| `DrawingTitleBlock` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L426) |
| `DrawingView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_001.rs#L434) |
| `DriveSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L7) |
| `EdgeDisplaySettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L23) |
| `EditableModelState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L35) |
| `EllipseFull` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L48) |
| `EllipseFull2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L57) |
| `EllipticalArc` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L65) |
| `EllipticalArc2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L76) |
| `EllipticalCone` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L86) |
| `EllipticalCylinder` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L95) |
| `EndOfFeatures` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L104) |
| `EndOfPart` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L116) |
| `Enumerable` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L128) |
| `FaceShell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L136) |
| `FaceShells` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L152) |
| `File` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L162) |
| `FileAttachment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L184) |
| `FileAttachments` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L204) |
| `FileDescriptor` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L223) |
| `FileReferenceIdentity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L231) |
| `FileReferenceRepair` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L249) |
| `FileReferenceStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L255) |
| `FlushConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L269) |
| `GraphicsColorMapper` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L272) |
| `GraphicsColorSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L280) |
| `GraphicsCoordinateSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L287) |
| `GraphicsDataSets` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L293) |
| `GraphicsImageSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L305) |
| `GraphicsIndexSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L311) |
| `GraphicsNormalSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L317) |
| `GraphicsObjectNode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L324) |
| `GraphicsPrimitive` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L342) |
| `GraphicsTextureCoordinateSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L354) |
| `GroundPlaneSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L360) |
| `GroundShadowSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L380) |
| `HelicalCurveDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L396) |
| `Helix` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L411) |
| `ImageGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L422) |
| `InsertConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L432) |
| `InterferenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L438) |
| `InterferenceResults` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L447) |
| `JointLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_002.rs#L455) |
| `LevelOfDetailRepresentation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L7) |
| `LevelOfDetailRepresentations` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L13) |
| `Light` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L26) |
| `LightingStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L50) |
| `Line` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L76) |
| `Line2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L82) |
| `LineGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L88) |
| `LineSegment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L94) |
| `LineSegment2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L100) |
| `LineStripGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L106) |
| `MateConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L109) |
| `Material` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L115) |
| `MeshTranslator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L141) |
| `ModelState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L151) |
| `ModelStateTable` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L165) |
| `ModelStates` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L171) |
| `NameValueMap` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L181) |
| `ObjectCollection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L209) |
| `ObjectCollectionByVariant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L221) |
| `ObjectsEnumerator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L233) |
| `ObjectsEnumeratorByVariant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L243) |
| `OccurrencePattern` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L255) |
| `OccurrencePatternElement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L267) |
| `OccurrencePatterns` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L275) |
| `Parameter` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L286) |
| `PartDesignView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L310) |
| `Plane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L324) |
| `PointGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L332) |
| `Polyline2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L338) |
| `Polyline3d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L343) |
| `PositionalRepresentation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L348) |
| `PositionalRepresentations` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L354) |
| `Profile` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L366) |
| `Profile3D` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L374) |
| `ReferencedFileDescriptor` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L382) |
| `RegionProperties` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L396) |
| `Representation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L414) |
| `RepresentationsManager` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L426) |
| `RotateRotateConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_003.rs#L458) |
| `RotateTranslateConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L7) |
| `SaveOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L13) |
| `SectionDrawingView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L29) |
| `ShadedDisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L41) |
| `Sketch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L53) |
| `Sketch3D` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L65) |
| `SketchBlock` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L77) |
| `SketchBlockColor` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L85) |
| `SketchBlockDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L94) |
| `SketchBlockDefinitionColor` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L104) |
| `SketchBlockExploder` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L113) |
| `SketchInferenceScope` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L119) |
| `Sphere` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L127) |
| `StyleManager` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L133) |
| `Surface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L145) |
| `SurfaceDifferential` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L163) |
| `SurfaceEvaluator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L185) |
| `SurfaceExtents` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L194) |
| `SurfaceGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L206) |
| `SurfaceIso` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L212) |
| `SurfaceProjection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L224) |
| `SweepGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L232) |
| `TangentConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L238) |
| `TextGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L244) |
| `Theme` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L254) |
| `Torus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L264) |
| `TransientBRep` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L272) |
| `TransientBody` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L335) |
| `TransientCurves2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L347) |
| `TransientCurves3d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L7) |
| `TransientGeometry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L89) |
| `TransientObjects` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L97) |
| `TransientSurfaces` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L112) |
| `TransitionalConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L171) |
| `TranslateTranslateConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L174) |
| `TriangleFanGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L180) |
| `TriangleGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L183) |
| `TriangleStripGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L189) |
| `WindowDisplaySettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L192) |
| `Wire` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L202) |
| `WireframeDisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L211) |
| `Wires` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L221) |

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
| `AddArcLengthDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L78) |
| `AddAssemblyChamferArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L89) |
| `AddAssemblyExtrudeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L97) |
| `AddAssemblyFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L107) |
| `AddAssemblyFilletArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L116) |
| `AddAssemblyHoleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L125) |
| `AddAssemblyMoveFaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L135) |
| `AddAssemblyRevolveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L143) |
| `AddAssemblySweepArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L155) |
| `AddAttachmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L165) |
| `AddAuxiliaryViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L175) |
| `AddBalloonArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L186) |
| `AddBaseViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L198) |
| `AddBendNoteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L210) |
| `AddBreakViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L219) |
| `AddBreakoutViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L233) |
| `AddCenterMarksArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L246) |
| `AddCenterlineArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L253) |
| `AddCenterlinesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L261) |
| `AddChamferNoteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L269) |
| `AddCoGMarkerArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L279) |
| `AddConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L287) |
| `AddConstraintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L301) |
| `AddCustomArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L310) |
| `AddCustomTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L320) |
| `AddDSJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L333) |
| `AddDatumFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L342) |
| `AddDefaultBorderArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L352) |
| `AddDetailViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L363) |
| `AddDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L377) |
| `AddDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L397) |
| `AddDimensionSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L408) |
| `AddDocumentInterestArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L419) |
| `AddDraftViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L427) |
| `AddDrawingNoteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L438) |
| `AddDrawingSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L450) |
| `AddDrawingSketchEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L457) |
| `AddEntityIDResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L8) |
| `AddErrorMessageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L15) |
| `AddFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L23) |
| `AddFeatureControlFrameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L31) |
| `AddFillRegionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L43) |
| `AddFlushArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L52) |
| `AddHatchRegionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L61) |
| `AddHoleNotesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L74) |
| `AddHoleTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L86) |
| `AddInInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L96) |
| `AddInManifest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L117) |
| `AddInRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L134) |
| `AddInsChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L141) |
| `AddInsertArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L151) |
| `AddJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L161) |
| `AddLightArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L172) |
| `AddLinearDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L179) |
| `AddMateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L195) |
| `AddOrdinateDimensionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L205) |
| `AddOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L221) |
| `AddPartsListArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L234) |
| `AddPointCloudCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L243) |
| `AddProjectedViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L252) |
| `AddProxyCutFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L263) |
| `AddRadialDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L271) |
| `AddRevisionCloudArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L286) |
| `AddRevisionTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L298) |
| `AddRevisionTagArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L308) |
| `AddRotateRotateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L318) |
| `AddRotateTranslateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L327) |
| `AddSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L336) |
| `AddSectionViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L344) |
| `AddSheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L363) |
| `AddSheetUsingFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L374) |
| `AddSketch3DConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L382) |
| `AddSketch3DConstraintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L393) |
| `AddSketch3DDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L402) |
| `AddSketch3DDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L413) |
| `AddSketch3DEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L424) |
| `AddSketch3DEntityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L8) |
| `AddSketch3DSurfaceCurveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L17) |
| `AddSketch3DSurfaceCurveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L43) |
| `AddSketchBlockArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L52) |
| `AddSketchBlockResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L63) |
| `AddSketchEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L70) |
| `AddSketchEntityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L108) |
| `AddSketchImageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L120) |
| `AddSketchImageResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L133) |
| `AddSketchPatternArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L140) |
| `AddSketchPatternResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L158) |
| `AddSliceViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L165) |
| `AddSurfaceTextureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L179) |
| `AddSymmetryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L190) |
| `AddTangentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L199) |
| `AddTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L208) |
| `AddTransitionalArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L231) |
| `AddTranslateTranslateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L239) |
| `AddViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L248) |
| `AddViewCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L257) |
| `AddVirtualArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L274) |
| `AlignViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L284) |
| `AllConstraintGlyphsVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L294) |
| `AnalysisContinuityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L302) |
| `AnalysisContinuityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L313) |
| `AnalyzeInterferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L331) |
| `AnnotationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L338) |
| `AppearanceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L345) |
| `AppendDockableWindowLogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L363) |
| `ApplicationApiVersionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L373) |
| `AppliedConstraintInference` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L382) |
| `AppliedPointInference` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L391) |
| `ApplyUpdateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L400) |
| `AssemblyConstraintInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L407) |
| `AssemblyEdgeRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L423) |
| `AssemblyFaceRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L431) |
| `AssemblyFeatureHealth` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L439) |
| `AssemblyFeatureInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L448) |
| `AssemblyFeatureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L8) |
| `AssemblyFeaturesChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L15) |
| `AssemblyFeaturesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L24) |
| `AssemblyHealthResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L33) |
| `AssemblyJointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L45) |
| `AssemblyJointsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L52) |
| `AssemblyOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L59) |
| `AssemblyOptionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L75) |
| `AssetRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L82) |
| `AssignAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L89) |
| `AssignMaterialArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L98) |
| `AttachPointCloudArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L106) |
| `AttachmentInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L114) |
| `AttributeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L128) |
| `AttributeMatch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L138) |
| `AttributeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L146) |
| `AutoDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L154) |
| `AutomationDescription` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L164) |
| `AutomationMethodInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L171) |
| `BOMExportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L181) |
| `BOMExportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L189) |
| `BOMRowInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L196) |
| `BOMViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L209) |
| `BOMViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L216) |
| `BalloonTipClickedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L224) |
| `BatchPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L233) |
| `BatchSaveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L241) |
| `BatchSaveItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L249) |
| `BatchSaveItemResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L257) |
| `BatchSaveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L268) |
| `BeginMessageSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L276) |
| `BeginMessageSectionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L283) |
| `BeginPickArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L290) |
| `BeginProgressArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L300) |
| `BeginProgressResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L308) |
| `BendAllowanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L315) |
| `BendAllowanceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L323) |
| `BendInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L331) |
| `BendOrderInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L343) |
| `BendOrderResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L353) |
| `BendsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L360) |
| `BindTransientKeyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L368) |
| `BindTransientKeyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L376) |
| `BindingInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L385) |
| `BodyCollectionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L403) |
| `BodyEdgeEvaluateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L415) |
| `BodyEdgeEvaluateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L426) |
| `BodyEdgeGeometryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L439) |
| `BodyEdgeGeometryResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L449) |
| `BodyFaceGeometryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L459) |
| `BodyFaceGeometryResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L8) |
| `BodyIndexArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L17) |
| `BodyInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L24) |
| `BodyInfoResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L48) |
| `BodyListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L55) |
| `BodyPhysicalPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L62) |
| `BodyRangeBoxArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L72) |
| `BodyRangeBoxResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L82) |
| `BodyRenameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L94) |
| `BodySetVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L102) |
| `BodyShellsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L110) |
| `BodyTopology` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L117) |
| `BodyWiresResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L126) |
| `BreadcrumbItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L133) |
| `BrepBodyRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L141) |
| `BrepBodyStats` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L149) |
| `BrepBooleanArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L162) |
| `BrepCopyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L171) |
| `BrepCreateFromDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L178) |
| `BrepCreateFromDefinitionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L185) |
| `BrepDeleteFacesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L194) |
| `BrepHandleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L203) |
| `BrepHandleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L210) |
| `BrepIdenticalBodiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L218) |
| `BrepIdenticalBodiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L230) |
| `BrepImprintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L237) |
| `BrepImprintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L247) |
| `BrepListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L259) |
| `BrepOffsetFacesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L266) |
| `BrepRuledSurfaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L277) |
| `BrepSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L285) |
| `BrepSilhouetteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L294) |
| `BrepSplitFacesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L305) |
| `BrepSplitFacesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L316) |
| `BrepStitchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L325) |
| `BrepToDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L334) |
| `BrepToDefinitionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L343) |
| `BrepTransformArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L350) |
| `BrepUVCurve2D` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L358) |
| `BrepWireRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L366) |
| `BrepWiresResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L374) |
| `BrowserMenuItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L382) |
| `BrowserNodeEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L391) |
| `BrowserNodeSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L404) |
| `BrowserPaneSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L425) |
| `CalculateFacetsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L434) |
| `CalculateStrokesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L444) |
| `CallAddInAutomationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L452) |
| `CallAddInAutomationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L461) |
| `CameraChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L8) |
| `CameraView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L16) |
| `CancelPickArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L31) |
| `CanvasCalloutHotspot` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L38) |
| `CaptureNamedViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L46) |
| `CapturePartDesignViewCameraArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L54) |
| `CaptureRepArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L62) |
| `CaptureViewportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L69) |
| `CaptureViewportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L76) |
| `CaptureWindowArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L85) |
| `CaptureWindowResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L92) |
| `CenterMarksResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L101) |
| `CenterlineInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L108) |
| `CenterlinesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L117) |
| `CircularPatternFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L124) |
| `ClickViewportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L136) |
| `ClickViewportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L152) |
| `ClientApplicationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L161) |
| `ClientGraphicsInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L169) |
| `ClientOperationEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L180) |
| `ClippingPlanesView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L191) |
| `CloseAllDocumentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L199) |
| `CloseDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L206) |
| `CloseDocumentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L214) |
| `CloseModalDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L222) |
| `CloseTaskPanelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L229) |
| `CloseViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L236) |
| `CloseViewTabArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L244) |
| `CloseWebDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L252) |
| `CollectionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L259) |
| `CollectionsAssignBodiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L266) |
| `CollectionsCreateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L275) |
| `CollectionsDeleteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L286) |
| `CollectionsDeleteResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L293) |
| `CollectionsListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L301) |
| `CollectionsRenameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L308) |
| `CollectionsSetPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L316) |
| `ColorMapperInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L326) |
| `ColorMappersResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L334) |
| `ColorSchemeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L341) |
| `ColorSchemesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L356) |
| `ColorStyleView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L363) |
| `ColorStylesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L377) |
| `CommandInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L384) |
| `CommandLineResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L410) |
| `CommandStartedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L420) |
| `CommitSketchMoveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L429) |
| `CommitSketchMoveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L438) |
| `CompatibleUnitsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L445) |
| `Constraint3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L452) |
| `ConstraintEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L8) |
| `ConstraintGeomRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L18) |
| `ConstraintGlyphVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L26) |
| `ConstraintGlyphsVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L35) |
| `ConstraintGlyphsVisibilityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L42) |
| `ConstraintInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L51) |
| `ConstraintLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L63) |
| `ConstraintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L75) |
| `ConstraintStatusResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L82) |
| `ConstraintsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L93) |
| `ContactMemberArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L100) |
| `ContactSetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L108) |
| `ContactSetRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L117) |
| `ContactSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L124) |
| `ContactSetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L131) |
| `ContactSolverEnableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L138) |
| `ContactSolverInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L145) |
| `ContactSolverResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L153) |
| `ContextMenuItemSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L160) |
| `ContinuityEntityRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L168) |
| `ContinuitySample` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L180) |
| `ContinuityTolerances` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L193) |
| `ConvertUnitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L202) |
| `ConvertUnitsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L211) |
| `ConvexityEdgesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L218) |
| `ConvexityEdgesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L226) |
| `CopyComponentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L233) |
| `CopyPartDesignViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L242) |
| `CopySheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L250) |
| `CopySketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L257) |
| `CopySketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L267) |
| `CreaseFreeformEdgesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L275) |
| `CreateAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L284) |
| `CreateBlockDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L292) |
| `CreateCommandArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L301) |
| `CreateContactSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L328) |
| `CreateDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L335) |
| `CreateHighlightSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L344) |
| `CreateModelStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L352) |
| `CreatePatternArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L362) |
| `CreatePatternResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L382) |
| `CreatePrimitiveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L390) |
| `CreateSketch3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L408) |
| `CreateSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L415) |
| `CreateSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L422) |
| `CreateSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L431) |
| `CreateWorkAxisArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L439) |
| `CreateWorkAxisResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L451) |
| `CreateWorkPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L8) |
| `CreateWorkPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L28) |
| `CreateWorkPointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L38) |
| `CreateWorkPointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L54) |
| `CustomPropertyFormatInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L72) |
| `CustomTableSource` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L84) |
| `DSDOFInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L92) |
| `DSJointInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L101) |
| `DSJointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L113) |
| `DSJointsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L120) |
| `DatabaseUnitsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L127) |
| `DefineSheetFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L135) |
| `DeleteAnnotationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L151) |
| `DeleteAssemblyConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L158) |
| `DeleteAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L165) |
| `DeleteAttributeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L175) |
| `DeleteBlockDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L182) |
| `DeleteBrowserPaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L189) |
| `DeleteCenterlineArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L196) |
| `DeleteClientGraphicsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L203) |
| `DeleteConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L210) |
| `DeleteDSJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L218) |
| `DeleteDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L225) |
| `DeleteDockableWindowArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L232) |
| `DeleteFeatureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L239) |
| `DeleteJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L247) |
| `DeleteOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L253) |
| `DeletePatternArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L260) |
| `DeletePatternResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L267) |
| `DeletePointCloudCropResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L274) |
| `DeletePointCloudResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L282) |
| `DeleteSketch3DConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L290) |
| `DeleteSketchDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L298) |
| `DeleteSketchDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L306) |
| `DeleteViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L313) |
| `DeleteViewBreakArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L320) |
| `DeleteViewportLegendArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L328) |
| `DeleteWorkFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L335) |
| `DeleteWorkFeatureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L343) |
| `DeriveBreakLinkArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L350) |
| `DeriveCreateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L357) |
| `DeriveStatusArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L364) |
| `DeriveStatusResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L371) |
| `DerivedParameterReference` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L382) |
| `DerivedParameterTableAddArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L391) |
| `DerivedParameterTableDeleteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L399) |
| `DerivedParameterTableInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L406) |
| `DerivedParameterTableSetLinkedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L423) |
| `DeselectArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L431) |
| `DesignViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L438) |
| `DesignViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L449) |
| `DesignViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L456) |
| `DeviationMapArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L8) |
| `DeviationMapResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L21) |
| `DeviationSample` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L33) |
| `DiagnosticShadingArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L42) |
| `DiagnosticShadingResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L57) |
| `Dimension3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L65) |
| `DimensionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L77) |
| `DimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L95) |
| `DimensionSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L102) |
| `DimensionStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L109) |
| `DisplayHelpArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L122) |
| `DisplayModeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L130) |
| `DisplayModeOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L139) |
| `DisplayModeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L157) |
| `DisplayOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L165) |
| `DisplaySettingsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L178) |
| `DockPlacementSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L199) |
| `DockableWindowChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L218) |
| `DockableWindowSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L228) |
| `DocumentFileReferenceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L244) |
| `DocumentInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L255) |
| `DocumentSubTypeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L271) |
| `DocumentUnitsInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L280) |
| `DragContext` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L295) |
| `DrawingAnnotationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L307) |
| `DrawingCurveSegment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L325) |
| `DrawingDimensionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L341) |
| `DrawingSketchInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L374) |
| `DrawingSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L383) |
| `DrawingViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L390) |
| `DriveCollision` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L441) |
| `DriveDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L449) |
| `DriveFrame` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L8) |
| `DriveJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L18) |
| `DrivePlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L26) |
| `DriveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L34) |
| `DriveSettingsDTO` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L44) |
| `DriveSketch3DDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L58) |
| `DrivingParametersResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L69) |
| `DuplicateAssetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L76) |
| `EdgesOfTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L94) |
| `EdgesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L101) |
| `EditAssemblyFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L108) |
| `EditCommittedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L116) |
| `EditFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L127) |
| `EditHelixArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L137) |
| `EditInPlaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L154) |
| `EditSheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L161) |
| `EditSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L173) |
| `EditSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L181) |
| `EditTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L189) |
| `EndMessageSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L212) |
| `EndOfFeaturesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L219) |
| `EndOfPartResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L227) |
| `EndProgressArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L235) |
| `EnumerateEntities3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L242) |
| `EnumerateEntitiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L249) |
| `EnumeratorPage` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L256) |
| `EnvironmentChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L264) |
| `EnvironmentInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L274) |
| `EnvironmentPresetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L287) |
| `EnvironmentPresetListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L295) |
| `EnvironmentSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L302) |
| `EnvironmentView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L317) |
| `ExecuteCommandArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L14) |
| `ExplodeSketchBlockArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L21) |
| `ExplodeSketchBlockResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L29) |
| `ExportDXFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L36) |
| `ExportDXFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L44) |
| `ExportDrawingDXFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L51) |
| `ExportDrawingDXFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L59) |
| `ExportRequest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L67) |
| `ExportResponse` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L79) |
| `ExpressionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L87) |
| `ExpressionListInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L94) |
| `ExpressionValidResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L103) |
| `ExpressionWithTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L111) |
| `FaceCurvatureSample` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L119) |
| `FaceEvaluateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L143) |
| `FaceEvaluateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L154) |
| `FaceFacetsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L168) |
| `FaceSecondDerivativeSample` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L177) |
| `FaceShellInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L186) |
| `FacesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L205) |
| `FacetSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L212) |
| `FacetTolerancesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L225) |
| `FeatureAddResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L232) |
| `FeatureDependenciesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L242) |
| `FeatureDependenciesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L250) |
| `FeatureDetail` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L263) |
| `FeatureDetailResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L276) |
| `FeatureError` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L283) |
| `FeatureHealth` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L293) |
| `FeatureInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L302) |
| `FeatureInputRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L313) |
| `FeatureKindInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L325) |
| `FeatureLifecycleEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L340) |
| `FeatureOutputs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L352) |
| `FeatureRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L363) |
| `FeatureRepick` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L370) |
| `FeatureScalar` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L381) |
| `FeatureSlot` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L394) |
| `FileDialogChosenEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L405) |
| `FileDialogHookPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L416) |
| `FileDirtyEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L428) |
| `FileInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L438) |
| `FileMetadataEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L454) |
| `FileReferenceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L8) |
| `FileResolutionEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L26) |
| `FindByAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L36) |
| `FindByAttributeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L44) |
| `FindUsingRayArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L51) |
| `FindUsingRayResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L63) |
| `FitPointCloudPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L70) |
| `FitPointCloudPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L77) |
| `FlatBendLineInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L86) |
| `FlatEdgeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L95) |
| `FlatFaceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L105) |
| `FlatPatternInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L113) |
| `FlatPatternOrientationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L125) |
| `FlatPatternSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L140) |
| `FlatPunchInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L147) |
| `FlipWorkPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L162) |
| `FlipWorkPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L169) |
| `FontFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L176) |
| `FreeformCageEdge` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L188) |
| `FreeformCageFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L197) |
| `FreeformConvertToNurbsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L204) |
| `FreeformConvertToNurbsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L213) |
| `FreeformGetCageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L221) |
| `FreeformGetCageResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L228) |
| `GeneralOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L239) |
| `GetAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L246) |
| `GetCameraArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L256) |
| `GetDisplaySettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L264) |
| `GetFileArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L271) |
| `GetMarkingMenuArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L278) |
| `GetOptionGroupArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L285) |
| `GetPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L292) |
| `GetSketchSettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L301) |
| `GetStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L308) |
| `GetTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L315) |
| `GraphicsColorMapper` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L323) |
| `GraphicsNode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L331) |
| `GraphicsPrimitive` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L345) |
| `GroundOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L389) |
| `GroundPlaneView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L397) |
| `HasDocumentInterestArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L411) |
| `HasDocumentInterestResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L419) |
| `HeadsUpDisplayOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L426) |
| `HelixDefinitionView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L438) |
| `HelixEndCondition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L454) |
| `HelixShapeRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L8) |
| `HelpPathResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L18) |
| `HighlightSetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L26) |
| `HighlightSetItemsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L35) |
| `HighlightSetRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L43) |
| `ImportDWGArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L50) |
| `ImportDWGResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L58) |
| `ImportDXFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L67) |
| `ImportDXFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L75) |
| `ImportPDFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L84) |
| `ImportPDFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L92) |
| `ImportRequest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L101) |
| `ImportResponse` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L110) |
| `ImportStyleLibraryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L119) |
| `InPlaceEditLevel` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L126) |
| `InPlaceEditState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L136) |
| `IncludeSketch2DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L143) |
| `IncludeSketch3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L152) |
| `IncludeSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L160) |
| `InferenceOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L168) |
| `InteractionState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L177) |
| `InterferenceResultInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L187) |
| `InterferenceResultsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L197) |
| `IsPointInsideArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L205) |
| `IsPointInsideResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L216) |
| `JointEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L223) |
| `JointInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L233) |
| `JointLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L262) |
| `KeyedObjectRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L276) |
| `KeyedObjectRefList` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L283) |
| `KeymapExport` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L287) |
| `LODInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L295) |
| `LODResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L303) |
| `LODsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L310) |
| `LanguageInfoResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L317) |
| `LayoutResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L324) |
| `LightInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L332) |
| `LightListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L349) |
| `LightingStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L356) |
| `LightingStyleListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L364) |
| `LightingStyleView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L371) |
| `LineStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L387) |
| `ListAddInsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L395) |
| `ListAppearancesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L402) |
| `ListAttachmentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L409) |
| `ListAttachmentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L416) |
| `ListAttributeSetsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L423) |
| `ListAttributeSetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L430) |
| `ListAttributesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L437) |
| `ListAttributesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L447) |
| `ListBindingsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L454) |
| `ListBlockDefinitionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L461) |
| `ListBlockInstancesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L8) |
| `ListBrowserPanesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L15) |
| `ListClientApplicationsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L22) |
| `ListClientGraphicsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L29) |
| `ListCommandsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L36) |
| `ListConstraints3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L43) |
| `ListConstraintsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L50) |
| `ListDerivedParameterTablesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L57) |
| `ListDimensions3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L64) |
| `ListDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L71) |
| `ListDisplayModesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L78) |
| `ListDockableWindowsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L85) |
| `ListDocumentFileReferencesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L92) |
| `ListDocumentFileReferencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L99) |
| `ListDocumentInterestsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L106) |
| `ListDocumentInterestsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L113) |
| `ListDocumentSubTypesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L120) |
| `ListDocumentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L127) |
| `ListDrawingAnnotationsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L134) |
| `ListDrawingDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L141) |
| `ListDrawingSketchesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L148) |
| `ListDrawingViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L155) |
| `ListEnvironmentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L162) |
| `ListErrorsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L169) |
| `ListFeatureKindsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L179) |
| `ListFileReferencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L186) |
| `ListFontsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L193) |
| `ListHighlightSetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L200) |
| `ListMaterialsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L207) |
| `ListMiniToolbarsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L214) |
| `ListOptionGroupsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L221) |
| `ListParameterGroupsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L228) |
| `ListParametersResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L235) |
| `ListPaths3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L242) |
| `ListPointCloudCropsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L249) |
| `ListPointCloudCropsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L256) |
| `ListPointCloudsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L263) |
| `ListProfiles3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L270) |
| `ListProfilesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L277) |
| `ListPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L284) |
| `ListPropertiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L291) |
| `ListRetrievableDimensionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L298) |
| `ListRibbonResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L305) |
| `ListSheetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L313) |
| `ListSketches3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L321) |
| `ListSketchesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L328) |
| `ListStandardsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L335) |
| `ListThemesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L343) |
| `ListViewFramesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L350) |
| `ListViewTabsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L357) |
| `ListViewportLegendsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L364) |
| `ListViewsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L371) |
| `ListViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L379) |
| `ListWebViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L388) |
| `ListWorkAxesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L395) |
| `ListWorkAxesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L403) |
| `ListWorkPlanesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L410) |
| `ListWorkPlanesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L418) |
| `ListWorkPointsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L425) |
| `ListWorkPointsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L433) |
| `ListWorkSurfacesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L440) |
| `LoadEnvironmentImageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L447) |
| `LoadFullDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_013.rs#L454) |
| `LocateUsingPointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L8) |
| `LocateUsingPointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L20) |
| `LocatedEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L28) |
| `LogLineSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L41) |
| `LogRecord` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L50) |
| `LogsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L68) |
| `LogsTailArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L77) |
| `ManipulatorDragEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L86) |
| `ManipulatorHandleSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L99) |
| `MapEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L111) |
| `MapEntityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L119) |
| `MarkingMenuItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L128) |
| `MarkingMenuView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L136) |
| `MassOverride` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L145) |
| `MassPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L156) |
| `MassPropertiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L172) |
| `MaterialInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L195) |
| `MeasureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L215) |
| `MeasureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L226) |
| `MeshColorsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L235) |
| `MessageEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L243) |
| `MessageSectionView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_014.rs#L251) |
| `MiniToolbarChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L335) |
| `MiniToolbarCommittedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L349) |
| `MiniToolbarControlSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L359) |
| `MiniToolbarSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L376) |
| `MinimumDistanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L393) |
| `MinimumDistanceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L402) |
| `MirrorComponentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L409) |
| `MirrorFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L418) |
| `MirrorIntoPartArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L427) |
| `ModalDialogActionEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L436) |
| `ModalDialogClosedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L447) |
| `ModalDialogSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L8) |
| `ModalPageSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L28) |
| `ModelChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L39) |
| `ModelHealthArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L48) |
| `ModelHealthResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L55) |
| `ModelStateInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L64) |
| `ModelStateNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L78) |
| `ModelStateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L86) |
| `ModelStateTableColumnRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L93) |
| `ModelStateTableCreatedRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L103) |
| `ModelStateTableDiagnostic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L111) |
| `ModelStateTableEvaluation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L121) |
| `ModelStateTableFeatureChoice` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L131) |
| `ModelStateTableParameter` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L140) |
| `ModelStateTableParameterCell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L149) |
| `ModelStateTableParameterChoice` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L157) |
| `ModelStateTableProperty` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L168) |
| `ModelStateTablePropertyCell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L177) |
| `ModelStateTablePropertyChoice` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L185) |
| `ModelStateTableResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L193) |
| `ModelStateTableRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L201) |
| `ModelStateTableRowRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L210) |
| `ModelStateTableSuppression` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L218) |
| `ModelStateTableSuppressionCell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L227) |
| `ModelStateTableVerification` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L235) |
| `ModelStateTableView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L243) |
| `ModelStatesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L260) |
| `ModelTreeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L267) |
| `MoveFreeformVerticesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L278) |
| `MoveSketchDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L287) |
| `NameValueEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L296) |
| `NameValueMap` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L303) |
| `NamedViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L307) |
| `NamedViewRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L315) |
| `NamedViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L323) |
| `NearestPointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L330) |
| `NearestPointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L338) |
| `NewOccurrencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L347) |
| `NormalDebugResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L354) |
| `OKResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L361) |
| `ObjectRefList` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L367) |
| `ObjectRenamedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L371) |
| `ObjectVisibilityView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L384) |
| `OccurrenceDOFInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L394) |
| `OccurrenceEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L408) |
| `OccurrenceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L421) |
| `OccurrenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L448) |
| `OccurrencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L455) |
| `OffsetPlanarWireArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L8) |
| `OffsetPlanarWireResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L20) |
| `OffsetSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L28) |
| `OffsetSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L40) |
| `OpenDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L49) |
| `OptionGroupView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L70) |
| `OrientationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L82) |
| `OrientationsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L89) |
| `PanelBreadcrumbClickedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L96) |
| `PanelCanvas2DSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L106) |
| `PanelControlSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L125) |
| `PanelFooterSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L193) |
| `PanelPlotSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L206) |
| `PanelReferenceRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L219) |
| `PanelReferencesChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L227) |
| `PanelValueChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L239) |
| `ParameterChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L250) |
| `ParameterConvertArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L260) |
| `ParameterDetail` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L268) |
| `ParameterExportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L293) |
| `ParameterExpressionListArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L300) |
| `ParameterGroupAddArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L310) |
| `ParameterGroupDeleteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L319) |
| `ParameterGroupDisplayNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L327) |
| `ParameterGroupInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L335) |
| `ParameterGroupMemberArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L345) |
| `ParameterImportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L353) |
| `ParameterImportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L360) |
| `ParameterInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L368) |
| `ParameterNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L379) |
| `ParameterNamesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L386) |
| `ParameterRenameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L393) |
| `ParameterSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L401) |
| `ParameterSettingsInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L411) |
| `ParameterSettingsUpdateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L425) |
| `ParameterSweepArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L439) |
| `ParameterSweepResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L446) |
| `ParameterToleranceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L453) |
| `ParameterUpdateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L8) |
| `PartDesignViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L24) |
| `PartDesignViewRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L43) |
| `PartDesignViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L50) |
| `PartDesignViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L57) |
| `PartOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L64) |
| `PatchDockableWindowControlsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L75) |
| `Path3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L83) |
| `PatternElementInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L92) |
| `PatternInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L101) |
| `PatternListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L112) |
| `PlaceByDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L119) |
| `PlaceByDefinitionBatchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L128) |
| `PlaceByDefinitionBatchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L136) |
| `PlaceOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L143) |
| `PlanSketchMoveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L152) |
| `PlanSketchMoveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L163) |
| `PlateInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L172) |
| `PlatesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L182) |
| `PlotAxisSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L189) |
| `PlotReferenceLine` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L200) |
| `PlotSeriesSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L209) |
| `PointCloudCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L223) |
| `PointCloudCropInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L231) |
| `PointCloudInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L242) |
| `PointCloudNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L257) |
| `PointCloudSpaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L264) |
| `PointCloudSpaceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L272) |
| `PositionalInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L280) |
| `PositionalResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L288) |
| `PositionalsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L295) |
| `PressKeyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L302) |
| `PressKeyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L312) |
| `ProblemEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L319) |
| `Profile3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L329) |
| `ProfileInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L339) |
| `ProgressCancelledEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L349) |
| `ProjectCutEdgesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L358) |
| `ProjectGeometryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L365) |
| `ProjectGeometryResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L374) |
| `ProjectSilhouetteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L382) |
| `PromptAnsweredEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L392) |
| `PropertyChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L403) |
| `PropertyInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L417) |
| `PropertyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L427) |
| `PunchesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L434) |
| `RectangularPatternFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L441) |
| `RedefineWorkPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L454) |
| `RedefineWorkPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L8) |
| `ReferenceKeysResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L15) |
| `RegionPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L22) |
| `RegionPropertiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L31) |
| `RegisterBalloonTipArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L45) |
| `RegisterClientApplicationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L55) |
| `RegisterClientApplicationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L62) |
| `RegisterColorMapperArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L69) |
| `RegisterDocumentSubTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L77) |
| `RegisterEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L86) |
| `RegisterHelpContextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L94) |
| `RegisterParallelEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L102) |
| `RemoveAttachmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L109) |
| `RemoveDocumentInterestArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L117) |
| `RemoveManipulatorsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L126) |
| `RemoveMiniToolbarArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L133) |
| `RemoveOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L140) |
| `RemoveSheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L147) |
| `RemoveViewCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L154) |
| `RenameFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L161) |
| `RenamePartDesignViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L169) |
| `RenameViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L177) |
| `RenameWorkSurfaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L186) |
| `ReorderFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L194) |
| `RepRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L202) |
| `ReplaceFileReferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L209) |
| `ReplaceOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L218) |
| `RepositionPatternElementArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L226) |
| `RepresentationEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L235) |
| `RepresentationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L244) |
| `RequiresUpdateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L254) |
| `ResetBindingArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L261) |
| `ResolveSketchReferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L268) |
| `ResolveSketchReferenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L275) |
| `ResolveThreadArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L285) |
| `RetrievableDimensionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L296) |
| `RetrievableDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L306) |
| `RetrieveDimensionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L313) |
| `RetrievedDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L322) |
| `RevisionTableRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L329) |
| `RibbonControlInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L338) |
| `RibbonItemInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L357) |
| `RibbonPanelInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L367) |
| `RibbonSelectorInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L376) |
| `RibbonTabInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L384) |
| `RotateViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L392) |
| `SaveCopyAsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L400) |
| `SaveDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L409) |
| `SaveDocumentAsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L416) |
| `SaveDocumentResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L424) |
| `SaveOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L432) |
| `SaveWarning` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L441) |
| `ScalarEdit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L452) |
| `ScriptRunArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L460) |
| `ScriptRunResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L8) |
| `ScrollViewportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L22) |
| `ScrollViewportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L35) |
| `SearchCommandsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L42) |
| `SearchCommandsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L49) |
| `SelectArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L56) |
| `SelectionChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L64) |
| `SelectionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L73) |
| `SetActiveSheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L82) |
| `SetAddInLoadBehaviorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L89) |
| `SetAliasArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L97) |
| `SetAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L105) |
| `SetAssemblyFeaturesSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L114) |
| `SetAssemblyOptionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L122) |
| `SetAssemblyParticipantPathsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L129) |
| `SetAssemblyParticipantsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L137) |
| `SetAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L145) |
| `SetBOMStructureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L156) |
| `SetBOMStructureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L164) |
| `SetBendOrderArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L172) |
| `SetBlockDefinitionColorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L179) |
| `SetBlockInstanceColorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L187) |
| `SetBrowserPaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L196) |
| `SetCameraArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L203) |
| `SetChordArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L220) |
| `SetClientGraphicsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L228) |
| `SetClientGraphicsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L238) |
| `SetClientGraphicsVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L247) |
| `SetClippingPlanesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L255) |
| `SetColorSchemeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L263) |
| `SetCommandStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L270) |
| `SetConstraintLimitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L280) |
| `SetConstraintValueArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L288) |
| `SetContextMenuArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L296) |
| `SetDimensionInspectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L305) |
| `SetDimensionTextStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L313) |
| `SetDimensionToleranceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L325) |
| `SetDisplayModeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L333) |
| `SetDisplaySettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L340) |
| `SetDockableWindowArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L348) |
| `SetDockableWindowReferencesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L355) |
| `SetDockableWindowValueArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L364) |
| `SetDockableWindowVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L373) |
| `SetDocumentUnitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L381) |
| `SetEndOfFeaturesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L394) |
| `SetEndOfPartArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L401) |
| `SetEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L408) |
| `SetFeatureSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L418) |
| `SetFlexibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L426) |
| `SetFlexibleChildArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L435) |
| `SetFlexibleOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L444) |
| `SetFreeformLevelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L452) |
| `SetHighlightSetColorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L460) |
| `SetImposedMotionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L8) |
| `SetJointFlipArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L18) |
| `SetJointLimitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L26) |
| `SetJointOriginArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L34) |
| `SetJointStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L47) |
| `SetLayoutArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L59) |
| `SetLightArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L67) |
| `SetLightingStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L75) |
| `SetManipulatorsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L82) |
| `SetMarkingMenuArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L91) |
| `SetMeshColorsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L98) |
| `SetMiniToolbarArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L106) |
| `SetModelReferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L113) |
| `SetModelReferenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L120) |
| `SetModelStateTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L127) |
| `SetNodeSelectableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L139) |
| `SetNodeTransformArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L148) |
| `SetNodeVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L157) |
| `SetNormalDebugArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L166) |
| `SetNoticeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L173) |
| `SetObjectVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L180) |
| `SetOccurrenceStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L187) |
| `SetOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L200) |
| `SetPartDesignViewBodyVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L209) |
| `SetPartDesignViewCollectionVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L218) |
| `SetPartDesignViewOptionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L227) |
| `SetPatternElementSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L238) |
| `SetPatternSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L247) |
| `SetPointCloudCropActiveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L255) |
| `SetPointCloudDensityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L264) |
| `SetPointCloudDisplayModeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L272) |
| `SetPointCloudScaleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L280) |
| `SetPointCloudTransformArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L288) |
| `SetPointCloudVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L296) |
| `SetPositionalOverrideArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L304) |
| `SetPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L314) |
| `SetSettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L324) |
| `SetSheetMetalStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L331) |
| `SetSheetRevisionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L354) |
| `SetSketch3DPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L362) |
| `SetSketchCustomLineTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L371) |
| `SetSketchEntityFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L381) |
| `SetSketchPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L389) |
| `SetSketchSettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L398) |
| `SetSplineHandleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L406) |
| `SetStandardArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L418) |
| `SetStatusTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L425) |
| `SetSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L432) |
| `SetTextFontArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L441) |
| `SetTextFontResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L451) |
| `SetTitleBlockArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L459) |
| `SetUpdateChannelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L8) |
| `SetViewDisplayArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L15) |
| `SetViewLabelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L23) |
| `SetViewportLegendArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L36) |
| `SetVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L43) |
| `SetVisibleOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L52) |
| `SetWorkFeatureVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L60) |
| `SetWorkSurfaceVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L68) |
| `SetWorkspaceLayoutArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L76) |
| `SettingsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L83) |
| `ShadedDisplayModeOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L90) |
| `ShadowSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L100) |
| `SheetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L111) |
| `SheetMetalStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L134) |
| `SheetMetalStyleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L160) |
| `SheetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L167) |
| `ShowBalloonTipArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L174) |
| `ShowBalloonTipResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L181) |
| `ShowFileDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L188) |
| `ShowModalDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L201) |
| `ShowPromptArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L208) |
| `ShowPromptResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L219) |
| `ShowTaskPanelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L227) |
| `ShowTriadArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L234) |
| `ShowWebDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L241) |
| `ShrinkwrapCreateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L248) |
| `Sketch3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L260) |
| `Sketch3DEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L267) |
| `Sketch3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L284) |
| `SketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L302) |
| `SketchAxisAlignment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L309) |
| `SketchBlockDefinitionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L318) |
| `SketchBlockInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L329) |
| `SketchCoordinateFrameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L343) |
| `SketchCoordinateFrameEdit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L350) |
| `SketchCoordinateFrameView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L360) |
| `SketchCustomLineTypeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L372) |
| `SketchDependent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L382) |
| `SketchDependentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L391) |
| `SketchEditEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L398) |
| `SketchEntityFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L409) |
| `SketchEntityFormatView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L416) |
| `SketchEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L425) |
| `SketchFormatModesView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L443) |
| `SketchFrameOrigin` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L450) |
| `SketchInferenceScopeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L460) |
| `SketchInferenceScopeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L8) |
| `SketchInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L17) |
| `SketchMoveDimensionChange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L39) |
| `SketchMoveGeometricChange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L49) |
| `SketchOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L59) |
| `SketchOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L72) |
| `SketchRectangleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L86) |
| `SketchRectangleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L95) |
| `SketchReferenceKeyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L103) |
| `SketchSettingsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L110) |
| `SketchTextResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L117) |
| `SlotRepick` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L125) |
| `SnapConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L133) |
| `SolveSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L142) |
| `SolveSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L153) |
| `SplineHandleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L164) |
| `StandardStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L173) |
| `StandardStyleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L184) |
| `StatusTextResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L191) |
| `StringFromValueArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L198) |
| `StringResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L206) |
| `StrokeSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L213) |
| `StyleChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L223) |
| `StyleLibrariesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L231) |
| `StyleLibraryInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L238) |
| `SubmitCommandLineArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L247) |
| `SubstituteComponentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L254) |
| `SuppressOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L264) |
| `SymmetryGetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L272) |
| `SymmetryRealizeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L279) |
| `SymmetryRealizeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L291) |
| `SymmetrySetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L300) |
| `SymmetryState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L312) |
| `TableRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L324) |
| `TaskPanelAppliedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L332) |
| `TaskPanelClosedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L341) |
| `TaskPanelSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L351) |
| `TextStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L374) |
| `ThemeChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L383) |
| `ThemeSummary` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L392) |
| `ThemeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L401) |
| `ThreadInfoResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L410) |
| `ThreadTableQueryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L429) |
| `ThreadTableQueryResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L439) |
| `TitleBlockField` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L449) |
| `TitleBlockFieldsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_025.rs#L458) |
| `TitleBlockFieldsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L8) |
| `ToleranceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L16) |
| `TopologyRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L27) |
| `TransactionBeginArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L36) |
| `TransactionEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L43) |
| `TransactionHistory` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L53) |
| `TransactionHistoryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L63) |
| `TransactionHistoryEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L70) |
| `TransactionJumpToArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L78) |
| `Transform3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L86) |
| `Transform3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L99) |
| `TransformOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L107) |
| `TransformSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L115) |
| `TransformSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L128) |
| `TreeNode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L135) |
| `TriadDragEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L145) |
| `TriadSegmentEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L158) |
| `TriadSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L168) |
| `UndoState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L181) |
| `UnfoldResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L191) |
| `UnitStringArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L198) |
| `UnitsTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L205) |
| `UnitsTypeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L212) |
| `UnregisterClientApplicationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L219) |
| `UpdateAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L226) |
| `UpdateClientGraphicsScalarsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L243) |
| `UpdateDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L254) |
| `UpdateDocumentResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L261) |
| `UpdateInteractionGraphicsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L269) |
| `UpdateMiniToolbarArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L277) |
| `UpdateModalDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L285) |
| `UpdateProgressArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L292) |
| `UpdateProgressResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L301) |
| `UpdateStatusResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L309) |
| `UpdateTaskPanelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L316) |
| `ValidateBodyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L323) |
| `ValidateBodyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L331) |
| `ValueResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L339) |
| `ViewCurvesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L346) |
| `ViewCurvesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L353) |
| `ViewFrameInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L360) |
| `ViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L370) |
| `ViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L382) |
| `ViewTabInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L389) |
| `ViewportLegendSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L399) |
| `ViewportPickedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L421) |
| `WebDialogChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L440) |
| `WebDialogSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_026.rs#L450) |
| `WireInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L8) |
| `WirePolyline` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L21) |
| `WireframeDisplayModeOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L29) |
| `WorkAxisInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L38) |
| `WorkPlaneInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L57) |
| `WorkPlaneRefSlot` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L87) |
| `WorkPlaneScalar` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L96) |
| `WorkPointInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L106) |
| `WorkSurfaceDetailResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L125) |
| `WorkSurfaceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L132) |
| `WorkSurfaceRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L147) |
| `WorkspaceLayoutSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_027.rs#L154) |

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
| `PatternBoundary` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L310) |
| `PatternCircular` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L320) |
| `PatternPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L340) |
| `PatternRectangular` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L353) |
| `PatternSketchDriven` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L375) |
| `RebuildSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L388) |
| `ReplaceFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L407) |
| `Rest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L421) |
| `Revolve` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L8) |
| `Rib` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L42) |
| `RuleFillet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L68) |
| `RuledSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L81) |
| `Sculpt` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L103) |
| `SculptSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L118) |
| `SheetMetalBend` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L126) |
| `SheetMetalContourFlange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L142) |
| `SheetMetalContourRoll` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L162) |
| `SheetMetalCorner` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L177) |
| `SheetMetalCornerSeam` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L199) |
| `SheetMetalCosmeticBend` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L222) |
| `SheetMetalCut` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L237) |
| `SheetMetalFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L253) |
| `SheetMetalFlange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L268) |
| `SheetMetalFold` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L300) |
| `SheetMetalHem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L317) |
| `SheetMetalLip` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L339) |
| `SheetMetalLoftedFlange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L356) |
| `SheetMetalPunch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L378) |
| `SheetMetalRefold` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L398) |
| `SheetMetalRip` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L410) |
| `SheetMetalUnfold` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L433) |
| `Shell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L445) |
| `ShellFaceThickness` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L8) |
| `Simplify` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L17) |
| `SnapFit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L30) |
| `Split` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L46) |
| `SplitSolid` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L58) |
| `Stitch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L79) |
| `SurfaceFillet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L93) |
| `SurfaceOffset` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L114) |
| `SurfacingEntityRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L126) |
| `Sweep` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L137) |
| `SweepTwistStation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L172) |
| `Thicken` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L180) |
| `Thread` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L199) |
| `ToleranceFrame` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L222) |
| `Trim` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L232) |
| `Unwrap` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_004.rs#L255) |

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
| `Application` | `apply_update` | `METHOD_APPLICATION_APPLY_UPDATE` |
| `Application` | `check_updates` | `METHOD_APPLICATION_CHECK_UPDATES` |
| `Application` | `download_update` | `METHOD_APPLICATION_DOWNLOAD_UPDATE` |
| `Application` | `hud_options` | `METHOD_APPLICATION_GET_HUD_OPTIONS` |
| `Application` | `set_hud_options` | `METHOD_APPLICATION_SET_HUD_OPTIONS` |
| `Application` | `set_update_channel` | `METHOD_APPLICATION_SET_UPDATE_CHANNEL` |
| `Application` | `update_status` | `METHOD_APPLICATION_UPDATE_STATUS` |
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
| `AssemblyConstraints` | `set_value` | `METHOD_ASSEMBLY_CONSTRAINTS_SET_VALUE` |
| `AssemblyConstraints` | `snap` | `METHOD_ASSEMBLY_CONSTRAINTS_SNAP` |
| `AssemblyConstraints` | `solve` | `METHOD_ASSEMBLY_CONSTRAINTS_SOLVE` |
| `Assembly` | `copy` | `METHOD_ASSEMBLY_COPY` |
| `Assembly` | `copy_components` | `METHOD_ASSEMBLY_COPY` |
| `Assembly` | `derive_break_link` | `METHOD_ASSEMBLY_DERIVE_BREAK_LINK` |
| `Assembly` | `derive_create` | `METHOD_ASSEMBLY_DERIVE_CREATE` |
| `Assembly` | `derive_status` | `METHOD_ASSEMBLY_DERIVE_STATUS` |
| `Assembly` | `derive_update` | `METHOD_ASSEMBLY_DERIVE_UPDATE` |
| `AssemblyDrive` | `preview` | `METHOD_ASSEMBLY_DRIVE_PREVIEW` |
| `Assembly` | `edit_in_place` | `METHOD_ASSEMBLY_EDIT_IN_PLACE` |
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
| `Assembly` | `in_place_state` | `METHOD_ASSEMBLY_IN_PLACE_STATE` |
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
| `Assembly` | `return_to_parent` | `METHOD_ASSEMBLY_RETURN_TO_PARENT` |
| `Assembly` | `return_to_top` | `METHOD_ASSEMBLY_RETURN_TO_TOP` |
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
| `Drawing` | `copy_sheet` | `METHOD_DRAWING_COPY_SHEET` |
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
| `Drawing` | `edit_sheet` | `METHOD_DRAWING_EDIT_SHEET` |
| `Drawing` | `export_dxf` | `METHOD_DRAWING_EXPORT_DXF` |
| `Drawing` | `list_sheets` | `METHOD_DRAWING_LIST_SHEETS` |
| `Drawing` | `paste_sheet` | `METHOD_DRAWING_PASTE_SHEET` |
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
| `DrawingViews` | `delete_break` | `METHOD_DRAWING_VIEWS_DELETE_BREAK` |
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
| `Interaction` | `begin_pick` | `METHOD_INTERACTION_BEGIN_PICK` |
| `Interaction` | `cancel_pick` | `METHOD_INTERACTION_CANCEL_PICK` |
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
| `TransientBRep` | `split_faces` | `METHOD_BREP_SPLIT_FACES` |
| `TransientBRep` | `stitch` | `METHOD_BREP_STITCH` |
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
| `View` | `clipping_planes` | `METHOD_VIEW_GET_CLIPPING_PLANES` |
| `View` | `display_mode` | `METHOD_VIEW_GET_DISPLAY_MODE` |
| `View` | `list_display_modes` | `METHOD_VIEW_LIST_DISPLAY_MODES` |
| `View` | `press_key` | `METHOD_VIEWPORT_KEY` |
| `View` | `scroll` | `METHOD_VIEWPORT_SCROLL` |
| `View` | `set_camera` | `METHOD_VIEW_SET_CAMERA` |
| `View` | `set_clipping_planes` | `METHOD_VIEW_SET_CLIPPING_PLANES` |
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
