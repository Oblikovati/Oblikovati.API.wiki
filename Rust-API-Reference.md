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
| `AlignmentType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L87) |
| `AngleConstraintSolutionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L110) |
| `AnisotropicElastic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L130) |
| `AssemblyConstraintType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L173) |
| `AssemblyJointOriginDefinitionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L180) |
| `AssemblyJointOriginMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L185) |
| `AssemblyJointType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L190) |
| `AssetSource` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L207) |
| `AttachmentKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L216) |
| `BOMStructure` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L247) |
| `BOMViewKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L258) |
| `BSplineCurve2dDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L263) |
| `BSplineCurveDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L275) |
| `BSplineSurfaceDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L287) |
| `BackFaceCullingEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L303) |
| `BackgroundTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L314) |
| `BaseViewOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L335) |
| `BendPartType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L355) |
| `BendTransition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L362) |
| `BooleanType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L382) |
| `BorderLabelMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L391) |
| `Box` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L408) |
| `Box2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L416) |
| `BreakOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L426) |
| `BrepBodyDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L433) |
| `BrepCurveDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_000.rs#L444) |
| `BrepDefinitionIssue` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L8) |
| `BrepEdgeDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L16) |
| `BrepEdgeUseDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L26) |
| `BrepFaceDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L35) |
| `BrepLoopDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L46) |
| `BrepLumpDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L53) |
| `BrepShellDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L61) |
| `BrepSurfaceDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L68) |
| `BrepVertexDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L86) |
| `BrepWireDef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L95) |
| `ButtonStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L106) |
| `CachedGraphicsStatusEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L123) |
| `ChamferConcaveStrategy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L152) |
| `ChamferType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L166) |
| `ClientGraphicsTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L245) |
| `Color` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L253) |
| `Color3` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L264) |
| `ColorBindingEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L273) |
| `ColorSourceTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L278) |
| `ConstraintInferenceKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L309) |
| `ConstraintInferencePriority` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L314) |
| `ConstraintStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L334) |
| `Containment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L360) |
| `ControlKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L385) |
| `CoordinateSystemType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L409) |
| `CornerReliefPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L427) |
| `CornerReliefShape` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L432) |
| `CornerSeamDefinitionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L442) |
| `CornerSeamType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_001.rs#L462) |
| `CropBreakMarkLineType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L12) |
| `Curve2dType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L31) |
| `CurveGeometryForm` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L41) |
| `CurveType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L46) |
| `CustomPropertyPrecision` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L57) |
| `CustomPropertyType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L65) |
| `DSDOFImposedMotionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L81) |
| `DSJointType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L101) |
| `DXFVersion` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L114) |
| `DeriveStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L137) |
| `Dimension3DConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L218) |
| `DimensionConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L223) |
| `DimensionDisplayType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L240) |
| `DimensionTolerance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L252) |
| `DimensionToleranceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L263) |
| `DimensionUnit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L268) |
| `DirectEditOperationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L279) |
| `DisplayModeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L308) |
| `DisplayModeSourceTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L313) |
| `DisplayQualityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L318) |
| `DisplaySeparateColorsTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L323) |
| `DisplayTransformBehaviorEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L328) |
| `DockingState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L343) |
| `DocumentInterestRecord` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L362) |
| `DocumentInterestType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L378) |
| `DocumentSubTypeID` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L387) |
| `DocumentType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L392) |
| `DraftingStandard` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L408) |
| `DrawingAnnotationKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L413) |
| `DrawingCurveKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L420) |
| `DrawingDimensionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L425) |
| `DrawingEdgeType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L432) |
| `DrawingSketchEntityKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L449) |
| `DrawingViewAlignment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_002.rs#L454) |
| `DrawingViewStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L18) |
| `DrawingViewType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L23) |
| `DriveVariable` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L34) |
| `EdgeCollectionKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L51) |
| `Electrical` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L58) |
| `Environment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L92) |
| `ExchangeFormat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L112) |
| `FeatureApproximationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L124) |
| `FileLocationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L132) |
| `FilletConcaveStrategy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L152) |
| `FilletCornerType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L166) |
| `FilletCrossSection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L171) |
| `FilletType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L185) |
| `FlatPatternEdgeType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L208) |
| `FlatPatternFaceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L213) |
| `Geometric3DConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L425) |
| `GeometricCharacteristic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L430) |
| `GeometricConstraintKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L435) |
| `GeometricEdgeRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L440) |
| `GeometryMoveableStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L450) |
| `GraphicsColorBinding` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_003.rs#L461) |
| `GraphicsLane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L20) |
| `GraphicsLineType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L46) |
| `GraphicsNormalBinding` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L54) |
| `GraphicsPointStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L80) |
| `GraphicsPrimitiveKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L88) |
| `GraphicsSelectabilityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L93) |
| `GraphicsVisibilityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L115) |
| `GridCell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L120) |
| `GridTrack` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L130) |
| `GridTrackKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L146) |
| `GroundShadowEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L166) |
| `HatchPattern` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L182) |
| `HeadsUpDisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L187) |
| `HealthStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L207) |
| `HelicalShapeDefinitionKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L226) |
| `HelixEndKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L235) |
| `HoleNoteQuantity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L273) |
| `InspectionDimension` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L363) |
| `InspectionShape` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L372) |
| `IsotropyClass` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L406) |
| `KeyChord` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_004.rs#L448) |
| `LightDefinitionTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L18) |
| `LightTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L35) |
| `LightingStyleTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L40) |
| `LineDefinitionSpaceEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L52) |
| `LoftAreaStop` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L93) |
| `LoftCondition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L101) |
| `LoftType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L127) |
| `LoftedFlangeOutputType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L141) |
| `Magnetic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L149) |
| `MagneticClass` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L167) |
| `MassPropertiesAccuracy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L172) |
| `MateConstraintSolutionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L186) |
| `MaterialRemoval` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L203) |
| `Matrix` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L79) |
| `Matrix2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L90) |
| `MeasureType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L231) |
| `Mechanical` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L236) |
| `MeshResolution` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L253) |
| `MessageSeverity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L258) |
| `MiniToolbarControlKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L282) |
| `ModelDiameterFromThread` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L309) |
| `ModelStatePropertyKey` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L321) |
| `ModelStateTableColumnKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L329) |
| `ModelValueType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L349) |
| `MoveOperationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L364) |
| `NewFileMetadata` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L390) |
| `NormalBindingEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_005.rs#L455) |
| `ObjectKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L8) |
| `ObjectRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L28) |
| `OccurrenceDOFState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L36) |
| `OccurrencePatternSuppression` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L41) |
| `OffsetCornerClosureType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L46) |
| `OpenPBRBase` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L59) |
| `OpenPBRCoat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L73) |
| `OpenPBREmission` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L91) |
| `OpenPBRFuzz` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L101) |
| `OpenPBRGeometry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L113) |
| `OpenPBRSpecular` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L131) |
| `OpenPBRSubsurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L147) |
| `OpenPBRThinFilm` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L163) |
| `OpenPBRTransmission` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L175) |
| `OrbitTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L195) |
| `OrientedBox` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L212) |
| `OverConstrainedDimensionBehavior` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L241) |
| `PanelControlKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L268) |
| `ParamAnomaly` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L310) |
| `ParameterDisplayFormat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L320) |
| `ParameterGroupKey` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L325) |
| `ParameterKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L330) |
| `PartAnnotationScale` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L345) |
| `PartAnnotationScaleMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L363) |
| `PartDesignViewCamera` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L368) |
| `PatternBoundaryInclusion` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L411) |
| `PatternComputeType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L416) |
| `PatternOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L421) |
| `PatternPositioningMethod` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L426) |
| `PatternSpacingType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_006.rs#L431) |
| `PhysicalProperties` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L8) |
| `Point` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L34) |
| `Point2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L35) |
| `PointCloudDisplayMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L29) |
| `PointInferenceKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L43) |
| `PointRenderStyleEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L61) |
| `ProjectCurveToSurfaceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L181) |
| `ProjectionDirection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L202) |
| `ProjectionTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L207) |
| `PromptRestriction` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L217) |
| `PunchRepresentationType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L234) |
| `RayTracingQualityEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L265) |
| `ReferenceStatus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L281) |
| `ReliefShape` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L296) |
| `RepresentationKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L316) |
| `Rgba` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L350) |
| `RibbonKey` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L360) |
| `RipType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L368) |
| `ScreenQuadrant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L388) |
| `SectionPlane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L406) |
| `SectionViewType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L415) |
| `ShadowDirectionEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L441) |
| `SheetOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L451) |
| `SheetSize` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_007.rs#L458) |
| `ShrinkwrapEnvelopeStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L26) |
| `ShrinkwrapRemoveStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L31) |
| `Sketch3DEntityKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L80) |
| `SketchEntityFormat` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L147) |
| `SketchEntityKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L162) |
| `SketchFormatModes` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L205) |
| `SketchInferenceScope` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L260) |
| `SketchInferenceTypes` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L265) |
| `SketchLineType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L291) |
| `SketchMoveDimensionPolicy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L305) |
| `SketchMoveGeometricPolicy` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L319) |
| `SketchPatternKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L330) |
| `SketchPointInferenceKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L338) |
| `SketchRelaxTypes` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L375) |
| `SketchSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L383) |
| `SketchTextLineSpacing` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L414) |
| `SketchTextRun` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L422) |
| `SketchTextStyle` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_008.rs#L437) |
| `SolutionNature` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L11) |
| `SplineFitMethod` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L40) |
| `SplitType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L53) |
| `StartupActionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L66) |
| `StartupSketchPlane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L89) |
| `StyleLocationEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L108) |
| `SurfaceContinuity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L122) |
| `SurfaceGeometryForm` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L142) |
| `SurfaceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L150) |
| `SweepDefinitionType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L155) |
| `SweepProfileOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L160) |
| `SweepProfileScaling` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L165) |
| `SweepType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L170) |
| `TextHorizontalAlign` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L215) |
| `TextLineSpacingMode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L226) |
| `TextVerticalAlign` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L242) |
| `ThemeKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L253) |
| `ThemeToken` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L261) |
| `Thermal` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L266) |
| `ThumbnailSaveOption` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L310) |
| `TitleBlockLocation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L315) |
| `Tolerance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_009.rs#L439) |
| `ToleranceType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L24) |
| `TransactionPoint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L40) |
| `TransparencyTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L65) |
| `TriadMoveType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L75) |
| `TriadSegment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L94) |
| `UnfoldMethodType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L139) |
| `UnitVector` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L64) |
| `UnitVector2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L65) |
| `UnitsType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L156) |
| `ValueType` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L193) |
| `Variant` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/variant.rs#L22) |
| `Vector` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L36) |
| `Vector2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/geometry.rs#L37) |
| `ViewJustification` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L209) |
| `ViewLayout` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L214) |
| `ViewOperationTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L219) |
| `ViewOrientationTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L224) |
| `ViewTileTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L231) |
| `ViewTypeEnum` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L236) |
| `WindowState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L249) |
| `WorkAxisKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L277) |
| `WorkPlaneKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L309) |
| `WorkPointKind` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/types/bindings_010.rs#L362) |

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
| `SketchBlockDefinition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L69) |
| `SketchBlockDefinitionColor` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L79) |
| `SketchBlockExploder` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L85) |
| `SketchInferenceScope` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L91) |
| `Sphere` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L99) |
| `StyleManager` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L105) |
| `Surface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L117) |
| `SurfaceDifferential` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L135) |
| `SurfaceEvaluator` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L157) |
| `SurfaceExtents` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L166) |
| `SurfaceGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L178) |
| `SurfaceIso` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L184) |
| `SurfaceProjection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L196) |
| `SweepGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L204) |
| `TangentConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L210) |
| `TextGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L216) |
| `Theme` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L226) |
| `Torus` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L236) |
| `TransientBRep` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L244) |
| `TransientBody` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L307) |
| `TransientCurves2d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L319) |
| `TransientCurves3d` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L373) |
| `TransientGeometry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_004.rs#L455) |
| `TransientObjects` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L7) |
| `TransientSurfaces` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L22) |
| `TransitionalConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L81) |
| `TranslateTranslateConstraint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L84) |
| `TriangleFanGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L90) |
| `TriangleGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L93) |
| `TriangleStripGraphics` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L99) |
| `WindowDisplaySettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L102) |
| `Wire` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L112) |
| `WireframeDisplayOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L121) |
| `Wires` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/contract/bindings_005.rs#L131) |

## wire

| Type or trait | Source |
| --- | --- |
| `ActivateDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L8) |
| `ActivateEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L15) |
| `ActivateOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L22) |
| `ActivateViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L29) |
| `ActivateViewTabArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L37) |
| `AddAngleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L44) |
| `AddAngularDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L55) |
| `AddArcLengthDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L67) |
| `AddAssemblyChamferArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L77) |
| `AddAssemblyExtrudeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L85) |
| `AddAssemblyFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L95) |
| `AddAssemblyFilletArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L104) |
| `AddAssemblyHoleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L113) |
| `AddAssemblyMoveFaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L123) |
| `AddAssemblyRevolveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L131) |
| `AddAssemblySweepArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L143) |
| `AddAttachmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L153) |
| `AddAuxiliaryViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L163) |
| `AddBalloonArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L174) |
| `AddBaseViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L186) |
| `AddBendNoteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L198) |
| `AddBreakViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L207) |
| `AddBreakoutViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L221) |
| `AddCenterMarksArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L234) |
| `AddCenterlineArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L241) |
| `AddCenterlinesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L249) |
| `AddChamferNoteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L257) |
| `AddCoGMarkerArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L267) |
| `AddConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L275) |
| `AddConstraintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L289) |
| `AddCustomArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L298) |
| `AddCustomTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L308) |
| `AddDSJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L319) |
| `AddDatumFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L328) |
| `AddDefaultBorderArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L338) |
| `AddDetailViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L349) |
| `AddDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L363) |
| `AddDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L383) |
| `AddDimensionSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L394) |
| `AddDocumentInterestArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L403) |
| `AddDraftViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L411) |
| `AddDrawingNoteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L422) |
| `AddDrawingSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L434) |
| `AddDrawingSketchEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L441) |
| `AddEntityIDResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L451) |
| `AddErrorMessageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_000.rs#L458) |
| `AddFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L8) |
| `AddFeatureControlFrameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L16) |
| `AddFillRegionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L28) |
| `AddFlushArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L37) |
| `AddHatchRegionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L46) |
| `AddHoleNotesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L59) |
| `AddHoleTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L71) |
| `AddInInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L81) |
| `AddInManifest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L97) |
| `AddInRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L109) |
| `AddInsertArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L116) |
| `AddJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L126) |
| `AddLightArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L137) |
| `AddLinearDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L144) |
| `AddMateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L158) |
| `AddOrdinateDimensionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L168) |
| `AddOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L181) |
| `AddPartsListArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L194) |
| `AddPointCloudCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L203) |
| `AddProjectedViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L212) |
| `AddProxyCutFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L223) |
| `AddRadialDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L231) |
| `AddRevisionCloudArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L243) |
| `AddRevisionTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L255) |
| `AddRevisionTagArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L265) |
| `AddRotateRotateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L275) |
| `AddRotateTranslateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L284) |
| `AddSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L293) |
| `AddSectionViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L301) |
| `AddSheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L319) |
| `AddSheetUsingFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L330) |
| `AddSketch3DConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L338) |
| `AddSketch3DConstraintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L349) |
| `AddSketch3DDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L358) |
| `AddSketch3DDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L369) |
| `AddSketch3DEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L380) |
| `AddSketch3DEntityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L421) |
| `AddSketch3DSurfaceCurveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L430) |
| `AddSketch3DSurfaceCurveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_001.rs#L456) |
| `AddSketchBlockArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L8) |
| `AddSketchBlockResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L19) |
| `AddSketchEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L26) |
| `AddSketchEntityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L64) |
| `AddSketchImageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L76) |
| `AddSketchImageResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L89) |
| `AddSketchPatternArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L96) |
| `AddSketchPatternResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L114) |
| `AddSliceViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L121) |
| `AddSurfaceTextureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L135) |
| `AddSymmetryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L146) |
| `AddTangentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L155) |
| `AddTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L164) |
| `AddTransitionalArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L185) |
| `AddTranslateTranslateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L193) |
| `AddViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L202) |
| `AddViewCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L211) |
| `AddVirtualArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L228) |
| `AlignViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L238) |
| `AllConstraintGlyphsVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L248) |
| `AnalyzeInterferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L256) |
| `AnnotationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L263) |
| `AppearanceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L270) |
| `ApplicationApiVersionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L288) |
| `AppliedConstraintInference` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L297) |
| `AppliedPointInference` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L306) |
| `AssemblyConstraintInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L315) |
| `AssemblyEdgeRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L331) |
| `AssemblyFaceRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L339) |
| `AssemblyFeatureHealth` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L347) |
| `AssemblyFeatureInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L356) |
| `AssemblyFeatureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L372) |
| `AssemblyFeaturesChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L379) |
| `AssemblyFeaturesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L388) |
| `AssemblyHealthResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L397) |
| `AssemblyJointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L409) |
| `AssemblyJointsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L416) |
| `AssemblyOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L423) |
| `AssemblyOptionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L439) |
| `AssetRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L446) |
| `AssignAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_002.rs#L453) |
| `AssignMaterialArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L8) |
| `AttachPointCloudArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L16) |
| `AttachmentInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L24) |
| `AttributeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L38) |
| `AttributeMatch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L48) |
| `AttributeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L56) |
| `AutoDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L64) |
| `BOMExportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L72) |
| `BOMExportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L80) |
| `BOMRowInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L87) |
| `BOMViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L100) |
| `BOMViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L107) |
| `BalloonTipClickedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L115) |
| `BatchPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L124) |
| `BatchSaveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L132) |
| `BatchSaveItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L140) |
| `BatchSaveItemResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L148) |
| `BatchSaveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L159) |
| `BeginMessageSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L167) |
| `BeginMessageSectionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L174) |
| `BeginProgressArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L181) |
| `BeginProgressResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L189) |
| `BendAllowanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L196) |
| `BendAllowanceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L204) |
| `BendInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L212) |
| `BendOrderInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L224) |
| `BendOrderResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L234) |
| `BendsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L241) |
| `BindTransientKeyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L249) |
| `BindTransientKeyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L257) |
| `BindingInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L266) |
| `BodyIndexArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L284) |
| `BodyInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L291) |
| `BodyInfoResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L309) |
| `BodyListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L316) |
| `BodyPhysicalPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L323) |
| `BodyRangeBoxArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L332) |
| `BodyRangeBoxResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L341) |
| `BodyRenameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L353) |
| `BodySetVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L361) |
| `BodyShellsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L369) |
| `BodyTopology` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L376) |
| `BodyWiresResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L385) |
| `BrepBodyRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L392) |
| `BrepBodyStats` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L400) |
| `BrepBooleanArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L413) |
| `BrepCopyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L422) |
| `BrepCreateFromDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L429) |
| `BrepCreateFromDefinitionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L436) |
| `BrepDeleteFacesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L445) |
| `BrepHandleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L454) |
| `BrepHandleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_003.rs#L461) |
| `BrepIdenticalBodiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L8) |
| `BrepIdenticalBodiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L20) |
| `BrepImprintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L27) |
| `BrepImprintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L37) |
| `BrepListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L49) |
| `BrepOffsetFacesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L56) |
| `BrepRuledSurfaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L67) |
| `BrepSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L75) |
| `BrepSilhouetteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L84) |
| `BrepTransformArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L95) |
| `BrepWireRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L103) |
| `BrepWiresResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L111) |
| `BrowserMenuItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L119) |
| `BrowserNodeEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L128) |
| `BrowserNodeSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L141) |
| `BrowserPaneSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L156) |
| `CalculateFacetsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L165) |
| `CalculateStrokesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L175) |
| `CallAddInAutomationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L183) |
| `CallAddInAutomationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L192) |
| `CameraChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L199) |
| `CameraView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L207) |
| `CaptureNamedViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L219) |
| `CapturePartDesignViewCameraArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L227) |
| `CaptureRepArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L235) |
| `CaptureViewportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L242) |
| `CaptureViewportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L249) |
| `CaptureWindowArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L258) |
| `CaptureWindowResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L265) |
| `CenterMarksResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L274) |
| `CenterlineInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L281) |
| `CenterlinesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L290) |
| `CircularPatternFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L297) |
| `ClickViewportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L309) |
| `ClickViewportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L325) |
| `ClientApplicationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L334) |
| `ClientGraphicsInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L342) |
| `ClientOperationEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L353) |
| `CloseAllDocumentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L364) |
| `CloseDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L371) |
| `CloseDocumentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L379) |
| `CloseTaskPanelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L387) |
| `CloseViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L394) |
| `CloseViewTabArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L402) |
| `CloseWebDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L410) |
| `ColorMapperInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L417) |
| `ColorMappersResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L425) |
| `ColorSchemeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L432) |
| `ColorSchemesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L447) |
| `ColorStyleView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_004.rs#L454) |
| `ColorStylesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L8) |
| `CommandInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L15) |
| `CommandLineResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L37) |
| `CommandStartedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L47) |
| `CommitSketchMoveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L56) |
| `CommitSketchMoveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L65) |
| `CompatibleUnitsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L72) |
| `Constraint3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L79) |
| `ConstraintEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L88) |
| `ConstraintGeomRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L98) |
| `ConstraintGlyphVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L106) |
| `ConstraintGlyphsVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L115) |
| `ConstraintGlyphsVisibilityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L122) |
| `ConstraintInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L131) |
| `ConstraintLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L143) |
| `ConstraintResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L155) |
| `ConstraintStatusResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L162) |
| `ConstraintsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L173) |
| `ContactMemberArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L180) |
| `ContactSetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L188) |
| `ContactSetRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L197) |
| `ContactSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L204) |
| `ContactSetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L211) |
| `ContactSolverEnableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L218) |
| `ContactSolverInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L225) |
| `ContactSolverResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L233) |
| `ContextMenuItemSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L240) |
| `ConvertUnitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L248) |
| `ConvertUnitsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L257) |
| `ConvexityEdgesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L264) |
| `ConvexityEdgesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L272) |
| `CopyComponentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L279) |
| `CopyPartDesignViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L286) |
| `CopySketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L294) |
| `CopySketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L304) |
| `CreaseFreeformEdgesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L312) |
| `CreateAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L321) |
| `CreateBlockDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L329) |
| `CreateCommandArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L338) |
| `CreateContactSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L361) |
| `CreateDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L368) |
| `CreateHighlightSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L377) |
| `CreateModelStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L385) |
| `CreatePatternArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L395) |
| `CreatePatternResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L415) |
| `CreatePrimitiveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L423) |
| `CreateSketch3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L441) |
| `CreateSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L448) |
| `CreateSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_005.rs#L455) |
| `CreateSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L8) |
| `CreateWorkAxisArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L16) |
| `CreateWorkAxisResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L28) |
| `CreateWorkPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L40) |
| `CreateWorkPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L60) |
| `CreateWorkPointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L70) |
| `CreateWorkPointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L86) |
| `CustomPropertyFormatInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L98) |
| `DSDOFInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L110) |
| `DSJointInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L119) |
| `DSJointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L131) |
| `DSJointsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L138) |
| `DatabaseUnitsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L145) |
| `DefineSheetFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L153) |
| `DeleteAnnotationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L169) |
| `DeleteAssemblyConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L176) |
| `DeleteAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L183) |
| `DeleteAttributeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L193) |
| `DeleteBlockDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L200) |
| `DeleteBrowserPaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L207) |
| `DeleteCenterlineArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L214) |
| `DeleteClientGraphicsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L221) |
| `DeleteConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L228) |
| `DeleteDSJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L236) |
| `DeleteDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L243) |
| `DeleteDockableWindowArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L250) |
| `DeleteFeatureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L257) |
| `DeleteJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L265) |
| `DeleteOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L271) |
| `DeletePatternArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L278) |
| `DeletePatternResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L285) |
| `DeletePointCloudCropResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L292) |
| `DeletePointCloudResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L300) |
| `DeleteSketch3DConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L308) |
| `DeleteSketchDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L316) |
| `DeleteSketchDimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L324) |
| `DeleteViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L331) |
| `DeleteWorkFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L338) |
| `DeleteWorkFeatureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L346) |
| `DeriveBreakLinkArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L353) |
| `DeriveCreateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L360) |
| `DeriveStatusArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L367) |
| `DeriveStatusResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L374) |
| `DerivedParameterReference` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L385) |
| `DerivedParameterTableAddArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L394) |
| `DerivedParameterTableDeleteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L402) |
| `DerivedParameterTableInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L409) |
| `DerivedParameterTableSetLinkedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L426) |
| `DeselectArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L434) |
| `DesignViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L441) |
| `DesignViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L452) |
| `DesignViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_006.rs#L459) |
| `Dimension3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L8) |
| `DimensionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L20) |
| `DimensionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L38) |
| `DimensionSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L45) |
| `DimensionStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L52) |
| `DisplayHelpArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L65) |
| `DisplayModeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L73) |
| `DisplayModeOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L82) |
| `DisplayModeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L100) |
| `DisplayOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L108) |
| `DisplaySettingsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L121) |
| `DockableWindowChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L142) |
| `DockableWindowSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L152) |
| `DocumentFileReferenceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L163) |
| `DocumentInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L174) |
| `DocumentSubTypeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L190) |
| `DocumentUnitsInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L199) |
| `DragContext` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L214) |
| `DrawingAnnotationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L226) |
| `DrawingCurveSegment` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L244) |
| `DrawingDimensionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L260) |
| `DrawingSketchInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L290) |
| `DrawingSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L299) |
| `DrawingViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L306) |
| `DriveDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L353) |
| `DriveFrame` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L367) |
| `DriveJointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L376) |
| `DrivePlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L384) |
| `DriveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L392) |
| `DriveSettingsDTO` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L401) |
| `DriveSketch3DDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L415) |
| `DrivingParametersResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L426) |
| `DuplicateAssetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L433) |
| `EdgesOfTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L441) |
| `EdgesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L448) |
| `EditAssemblyFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_007.rs#L455) |
| `EditCommittedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L8) |
| `EditFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L19) |
| `EditHelixArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L28) |
| `EditSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L45) |
| `EditSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L53) |
| `EditTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L61) |
| `EndMessageSectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L80) |
| `EndOfFeaturesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L87) |
| `EndOfPartResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L95) |
| `EndProgressArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L103) |
| `EnumerateEntities3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L110) |
| `EnumerateEntitiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L117) |
| `EnumeratorPage` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L124) |
| `EnvironmentChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L132) |
| `EnvironmentInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L141) |
| `EnvironmentPresetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L150) |
| `EnvironmentPresetListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L158) |
| `EnvironmentView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L165) |
| `ExecuteCommandArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L308) |
| `ExplodeSketchBlockArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L315) |
| `ExplodeSketchBlockResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L323) |
| `ExportDXFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L330) |
| `ExportDXFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L338) |
| `ExportDrawingDXFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L345) |
| `ExportDrawingDXFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L353) |
| `ExportRequest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L361) |
| `ExportResponse` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L370) |
| `ExpressionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L378) |
| `ExpressionListInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L385) |
| `ExpressionValidResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L394) |
| `ExpressionWithTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L402) |
| `FaceEvaluateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L418) |
| `FaceEvaluateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L428) |
| `FaceFacetsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L440) |
| `FaceShellInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_008.rs#L449) |
| `FacesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L8) |
| `FacetSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L15) |
| `FacetTolerancesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L28) |
| `FeatureDetail` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L35) |
| `FeatureDetailResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L45) |
| `FeatureError` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L52) |
| `FeatureHealth` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L62) |
| `FeatureInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L71) |
| `FeatureKindInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L82) |
| `FeatureLifecycleEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L97) |
| `FeatureRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L109) |
| `FeatureRepick` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L116) |
| `FeatureScalar` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L127) |
| `FeatureSlot` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L138) |
| `FileDialogChosenEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L149) |
| `FileDialogHookPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L160) |
| `FileDirtyEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L172) |
| `FileInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L182) |
| `FileMetadataEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L198) |
| `FileReferenceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L206) |
| `FileResolutionEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L224) |
| `FindByAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L234) |
| `FindByAttributeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L242) |
| `FindUsingRayArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L249) |
| `FindUsingRayResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L261) |
| `FitPointCloudPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L268) |
| `FitPointCloudPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L275) |
| `FlatBendLineInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L284) |
| `FlatEdgeInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L293) |
| `FlatFaceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L303) |
| `FlatPatternInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L311) |
| `FlatPatternOrientationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L323) |
| `FlatPatternSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L338) |
| `FlatPunchInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L345) |
| `FlipWorkPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L360) |
| `FlipWorkPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L367) |
| `FontFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L374) |
| `GeneralOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L386) |
| `GetAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L393) |
| `GetCameraArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L403) |
| `GetDisplaySettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L411) |
| `GetFileArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L418) |
| `GetMarkingMenuArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L425) |
| `GetOptionGroupArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L432) |
| `GetPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L439) |
| `GetSketchSettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L448) |
| `GetStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_009.rs#L455) |
| `GetTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L8) |
| `GraphicsColorMapper` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L16) |
| `GraphicsNode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L24) |
| `GraphicsPrimitive` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L38) |
| `GroundOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L79) |
| `GroundPlaneView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L87) |
| `HasDocumentInterestArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L101) |
| `HasDocumentInterestResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L109) |
| `HeadsUpDisplayOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L116) |
| `HelixDefinitionView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L128) |
| `HelixEndCondition` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L144) |
| `HelixShapeRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L153) |
| `HelpPathResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L163) |
| `HighlightSetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L171) |
| `HighlightSetItemsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L180) |
| `HighlightSetRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L188) |
| `ImportDWGArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L195) |
| `ImportDWGResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L203) |
| `ImportDXFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L212) |
| `ImportDXFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L220) |
| `ImportPDFArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L229) |
| `ImportPDFResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L237) |
| `ImportRequest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L246) |
| `ImportResponse` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L255) |
| `ImportStyleLibraryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L264) |
| `IncludeSketch2DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L271) |
| `IncludeSketch3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L280) |
| `IncludeSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L288) |
| `InferenceOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L296) |
| `InteractionState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L305) |
| `InterferenceResultInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L315) |
| `InterferenceResultsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L325) |
| `IsPointInsideArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L333) |
| `IsPointInsideResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L344) |
| `JointEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L351) |
| `JointInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L361) |
| `JointLimits` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L390) |
| `KeyedObjectRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L404) |
| `KeyedObjectRefList` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L411) |
| `KeymapExport` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L415) |
| `LODInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L423) |
| `LODResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L431) |
| `LODsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L438) |
| `LanguageInfoResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L445) |
| `LayoutResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_010.rs#L452) |
| `LightInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L8) |
| `LightListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L25) |
| `LightingStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L32) |
| `LightingStyleListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L40) |
| `LightingStyleView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L47) |
| `LineStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L63) |
| `ListAddInsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L71) |
| `ListAppearancesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L78) |
| `ListAttachmentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L85) |
| `ListAttachmentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L92) |
| `ListAttributeSetsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L99) |
| `ListAttributeSetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L106) |
| `ListAttributesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L113) |
| `ListAttributesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L123) |
| `ListBindingsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L130) |
| `ListBlockDefinitionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L137) |
| `ListBlockInstancesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L144) |
| `ListBrowserPanesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L151) |
| `ListClientApplicationsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L158) |
| `ListClientGraphicsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L165) |
| `ListCommandsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L172) |
| `ListConstraints3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L179) |
| `ListConstraintsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L186) |
| `ListDerivedParameterTablesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L193) |
| `ListDimensions3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L200) |
| `ListDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L207) |
| `ListDisplayModesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L214) |
| `ListDockableWindowsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L221) |
| `ListDocumentFileReferencesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L228) |
| `ListDocumentFileReferencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L235) |
| `ListDocumentInterestsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L242) |
| `ListDocumentInterestsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L249) |
| `ListDocumentSubTypesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L256) |
| `ListDocumentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L263) |
| `ListDrawingAnnotationsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L270) |
| `ListDrawingDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L277) |
| `ListDrawingSketchesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L284) |
| `ListDrawingViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L291) |
| `ListEnvironmentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L298) |
| `ListErrorsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L305) |
| `ListFeatureKindsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L315) |
| `ListFileReferencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L322) |
| `ListFontsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L329) |
| `ListHighlightSetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L336) |
| `ListMaterialsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L343) |
| `ListMiniToolbarsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L350) |
| `ListOptionGroupsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L357) |
| `ListParameterGroupsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L364) |
| `ListParametersResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L371) |
| `ListPaths3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L378) |
| `ListPointCloudCropsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L385) |
| `ListPointCloudCropsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L392) |
| `ListPointCloudsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L399) |
| `ListProfiles3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L406) |
| `ListProfilesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L413) |
| `ListPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L420) |
| `ListPropertiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L427) |
| `ListRetrievableDimensionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L434) |
| `ListRibbonResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L441) |
| `ListSheetsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L449) |
| `ListSketches3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_011.rs#L457) |
| `ListSketchesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L8) |
| `ListStandardsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L15) |
| `ListThemesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L23) |
| `ListViewFramesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L30) |
| `ListViewTabsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L37) |
| `ListViewsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L44) |
| `ListViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L52) |
| `ListWebViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L61) |
| `ListWorkAxesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L68) |
| `ListWorkAxesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L76) |
| `ListWorkPlanesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L83) |
| `ListWorkPlanesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L91) |
| `ListWorkPointsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L98) |
| `ListWorkPointsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L106) |
| `ListWorkSurfacesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L113) |
| `LoadEnvironmentImageArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L120) |
| `LoadFullDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L127) |
| `LocateUsingPointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L134) |
| `LocateUsingPointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L146) |
| `LocatedEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L154) |
| `LogRecord` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L167) |
| `LogsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L185) |
| `LogsTailArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L194) |
| `ManipulatorDragEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L203) |
| `ManipulatorHandleSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L216) |
| `MapEntityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L225) |
| `MapEntityResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L233) |
| `MarkingMenuItem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L242) |
| `MarkingMenuView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L250) |
| `MassPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L259) |
| `MassPropertiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L269) |
| `MaterialInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L292) |
| `MeasureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L312) |
| `MeasureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L323) |
| `MeshColorsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L332) |
| `MessageEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L340) |
| `MessageSectionView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_012.rs#L348) |
| `MiniToolbarChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L317) |
| `MiniToolbarCommittedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L331) |
| `MiniToolbarControlSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L341) |
| `MiniToolbarSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L358) |
| `MinimumDistanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L375) |
| `MinimumDistanceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L384) |
| `MirrorComponentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L391) |
| `MirrorFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L400) |
| `MirrorIntoPartArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L409) |
| `ModelChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L418) |
| `ModelHealthArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L427) |
| `ModelHealthResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L434) |
| `ModelStateInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L443) |
| `ModelStateNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_015.rs#L457) |
| `ModelStateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L8) |
| `ModelStateTableColumnRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L15) |
| `ModelStateTableCreatedRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L25) |
| `ModelStateTableDiagnostic` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L33) |
| `ModelStateTableEvaluation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L43) |
| `ModelStateTableFeatureChoice` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L53) |
| `ModelStateTableParameter` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L62) |
| `ModelStateTableParameterCell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L71) |
| `ModelStateTableParameterChoice` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L79) |
| `ModelStateTableProperty` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L90) |
| `ModelStateTablePropertyCell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L99) |
| `ModelStateTablePropertyChoice` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L107) |
| `ModelStateTableResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L115) |
| `ModelStateTableRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L123) |
| `ModelStateTableRowRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L132) |
| `ModelStateTableSuppression` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L140) |
| `ModelStateTableSuppressionCell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L149) |
| `ModelStateTableVerification` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L157) |
| `ModelStateTableView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L165) |
| `ModelStatesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L182) |
| `ModelTreeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L189) |
| `MoveFreeformVerticesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L200) |
| `MoveSketchDimensionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L209) |
| `NameValueEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L218) |
| `NameValueMap` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L225) |
| `NamedViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L229) |
| `NamedViewRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L237) |
| `NamedViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L245) |
| `NearestPointArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L252) |
| `NearestPointResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L260) |
| `NewOccurrencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L269) |
| `NormalDebugResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L276) |
| `OKResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L283) |
| `ObjectRefList` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L289) |
| `ObjectRenamedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L293) |
| `ObjectVisibilityView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L306) |
| `OccurrenceDOFInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L316) |
| `OccurrenceEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L330) |
| `OccurrenceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L343) |
| `OccurrenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L370) |
| `OccurrencesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L377) |
| `OffsetPlanarWireArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L384) |
| `OffsetPlanarWireResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L396) |
| `OffsetSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L404) |
| `OffsetSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L416) |
| `OpenDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L425) |
| `OptionGroupView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L446) |
| `OrientationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_016.rs#L458) |
| `OrientationsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L8) |
| `PanelControlSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L15) |
| `PanelReferenceRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L57) |
| `PanelReferencesChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L65) |
| `PanelValueChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L77) |
| `ParameterChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L88) |
| `ParameterConvertArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L98) |
| `ParameterDetail` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L106) |
| `ParameterExportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L131) |
| `ParameterExpressionListArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L138) |
| `ParameterGroupAddArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L148) |
| `ParameterGroupDeleteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L157) |
| `ParameterGroupDisplayNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L165) |
| `ParameterGroupInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L173) |
| `ParameterGroupMemberArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L183) |
| `ParameterImportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L191) |
| `ParameterImportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L198) |
| `ParameterInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L206) |
| `ParameterNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L217) |
| `ParameterNamesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L224) |
| `ParameterRenameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L231) |
| `ParameterSetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L239) |
| `ParameterSettingsInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L249) |
| `ParameterSettingsUpdateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L263) |
| `ParameterSweepArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L277) |
| `ParameterSweepResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L284) |
| `ParameterToleranceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L291) |
| `ParameterUpdateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L303) |
| `PartDesignViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L319) |
| `PartDesignViewRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L337) |
| `PartDesignViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L344) |
| `PartDesignViewsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L351) |
| `PartOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L358) |
| `Path3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L369) |
| `PatternElementInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L378) |
| `PatternInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L387) |
| `PatternListResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L398) |
| `PlaceByDefinitionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L405) |
| `PlaceByDefinitionBatchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L414) |
| `PlaceByDefinitionBatchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L422) |
| `PlaceOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L429) |
| `PlanSketchMoveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L438) |
| `PlanSketchMoveResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L449) |
| `PlateInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_017.rs#L458) |
| `PlatesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L8) |
| `PointCloudCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L15) |
| `PointCloudCropInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L23) |
| `PointCloudInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L34) |
| `PointCloudNameArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L49) |
| `PointCloudSpaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L56) |
| `PointCloudSpaceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L64) |
| `PositionalInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L72) |
| `PositionalResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L80) |
| `PositionalsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L87) |
| `PressKeyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L94) |
| `PressKeyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L104) |
| `ProblemEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L111) |
| `Profile3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L121) |
| `ProfileInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L131) |
| `ProgressCancelledEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L141) |
| `ProjectCutEdgesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L150) |
| `ProjectGeometryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L157) |
| `ProjectGeometryResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L166) |
| `ProjectSilhouetteArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L174) |
| `PromptAnsweredEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L184) |
| `PropertyChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L195) |
| `PropertyInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L209) |
| `PropertyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L219) |
| `PunchesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L226) |
| `RectangularPatternFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L233) |
| `RedefineWorkPlaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L246) |
| `RedefineWorkPlaneResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L261) |
| `ReferenceKeysResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L268) |
| `RegionPropertiesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L275) |
| `RegionPropertiesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L284) |
| `RegisterBalloonTipArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L298) |
| `RegisterClientApplicationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L308) |
| `RegisterClientApplicationResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L315) |
| `RegisterColorMapperArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L322) |
| `RegisterDocumentSubTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L330) |
| `RegisterEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L339) |
| `RegisterHelpContextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L347) |
| `RemoveAttachmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L355) |
| `RemoveDocumentInterestArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L363) |
| `RemoveManipulatorsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L372) |
| `RemoveMiniToolbarArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L379) |
| `RemoveOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L386) |
| `RemoveSheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L393) |
| `RemoveViewCropArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L400) |
| `RenameFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L407) |
| `RenamePartDesignViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L415) |
| `RenameViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L423) |
| `RenameWorkSurfaceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L432) |
| `ReorderFeatureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L440) |
| `RepRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L448) |
| `ReplaceFileReferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_018.rs#L455) |
| `ReplaceOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L8) |
| `RepositionPatternElementArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L16) |
| `RepresentationEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L25) |
| `RepresentationInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L34) |
| `RequiresUpdateResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L44) |
| `ResetBindingArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L51) |
| `ResolveSketchReferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L58) |
| `ResolveSketchReferenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L65) |
| `ResolveThreadArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L75) |
| `RetrievableDimensionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L86) |
| `RetrievableDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L96) |
| `RetrieveDimensionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L103) |
| `RetrievedDimensionsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L112) |
| `RevisionTableRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L119) |
| `RibbonControlInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L128) |
| `RibbonItemInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L144) |
| `RibbonPanelInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L154) |
| `RibbonSelectorInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L163) |
| `RibbonTabInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L171) |
| `RotateViewArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L179) |
| `SaveCopyAsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L187) |
| `SaveDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L196) |
| `SaveDocumentAsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L203) |
| `SaveDocumentResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L211) |
| `SaveOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L219) |
| `SaveWarning` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L228) |
| `ScalarEdit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L239) |
| `ScriptRunArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L247) |
| `ScriptRunResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L255) |
| `ScrollViewportArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L269) |
| `ScrollViewportResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L282) |
| `SearchCommandsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L289) |
| `SearchCommandsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L296) |
| `SelectArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L303) |
| `SelectionChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L311) |
| `SelectionResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L320) |
| `SetActiveSheetArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L329) |
| `SetAddInLoadBehaviorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L336) |
| `SetAliasArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L344) |
| `SetAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L352) |
| `SetAssemblyFeaturesSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L361) |
| `SetAssemblyOptionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L369) |
| `SetAssemblyParticipantPathsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L376) |
| `SetAssemblyParticipantsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L384) |
| `SetAttributeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L392) |
| `SetBOMStructureArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L403) |
| `SetBOMStructureResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L411) |
| `SetBendOrderArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L419) |
| `SetBlockDefinitionColorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L426) |
| `SetBlockInstanceColorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L434) |
| `SetBrowserPaneArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L443) |
| `SetCameraArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_019.rs#L450) |
| `SetChordArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L8) |
| `SetClientGraphicsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L16) |
| `SetClientGraphicsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L26) |
| `SetClientGraphicsVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L35) |
| `SetColorSchemeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L43) |
| `SetCommandStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L50) |
| `SetConstraintLimitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L60) |
| `SetContextMenuArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L68) |
| `SetDimensionInspectionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L77) |
| `SetDimensionTextStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L85) |
| `SetDimensionToleranceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L97) |
| `SetDisplayModeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L105) |
| `SetDisplaySettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L112) |
| `SetDockableWindowArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L120) |
| `SetDockableWindowReferencesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L127) |
| `SetDockableWindowValueArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L136) |
| `SetDockableWindowVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L145) |
| `SetDocumentUnitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L153) |
| `SetEndOfFeaturesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L166) |
| `SetEndOfPartArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L173) |
| `SetEnvironmentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L180) |
| `SetFeatureSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L190) |
| `SetFlexibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L198) |
| `SetFlexibleChildArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L207) |
| `SetFlexibleOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L216) |
| `SetFreeformLevelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L224) |
| `SetHighlightSetColorArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L232) |
| `SetImposedMotionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L240) |
| `SetJointFlipArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L250) |
| `SetJointLimitsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L258) |
| `SetJointOriginArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L266) |
| `SetJointStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L279) |
| `SetLayoutArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L291) |
| `SetLightArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L299) |
| `SetLightingStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L307) |
| `SetManipulatorsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L314) |
| `SetMarkingMenuArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L323) |
| `SetMeshColorsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L330) |
| `SetMiniToolbarArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L338) |
| `SetModelReferenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L345) |
| `SetModelReferenceResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L352) |
| `SetModelStateTableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L359) |
| `SetNodeSelectableArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L371) |
| `SetNodeTransformArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L380) |
| `SetNodeVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L389) |
| `SetNormalDebugArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L398) |
| `SetNoticeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L405) |
| `SetObjectVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L412) |
| `SetOccurrenceStateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L419) |
| `SetOrientationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L432) |
| `SetPartDesignViewBodyVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L441) |
| `SetPartDesignViewOptionsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_020.rs#L450) |
| `SetPatternElementSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L8) |
| `SetPatternSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L17) |
| `SetPointCloudCropActiveArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L25) |
| `SetPointCloudDensityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L34) |
| `SetPointCloudDisplayModeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L42) |
| `SetPointCloudScaleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L50) |
| `SetPointCloudTransformArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L58) |
| `SetPointCloudVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L66) |
| `SetPositionalOverrideArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L74) |
| `SetPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L84) |
| `SetSettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L94) |
| `SetSheetMetalStyleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L101) |
| `SetSheetRevisionArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L124) |
| `SetSketch3DPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L132) |
| `SetSketchCustomLineTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L141) |
| `SetSketchEntityFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L151) |
| `SetSketchPropertyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L159) |
| `SetSketchSettingsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L168) |
| `SetSplineHandleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L176) |
| `SetStandardArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L188) |
| `SetStatusTextArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L195) |
| `SetSuppressedArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L202) |
| `SetTextFontArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L211) |
| `SetTextFontResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L221) |
| `SetTitleBlockArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L229) |
| `SetViewDisplayArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L237) |
| `SetViewLabelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L245) |
| `SetVisibilityArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L258) |
| `SetVisibleOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L267) |
| `SetWorkFeatureVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L275) |
| `SetWorkSurfaceVisibleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L283) |
| `SettingsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L291) |
| `ShadedDisplayModeOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L298) |
| `ShadowSettings` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L308) |
| `SheetInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L319) |
| `SheetMetalStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L342) |
| `SheetMetalStyleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L368) |
| `SheetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L375) |
| `ShowBalloonTipArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L382) |
| `ShowBalloonTipResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L389) |
| `ShowFileDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L396) |
| `ShowPromptArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L409) |
| `ShowPromptResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L420) |
| `ShowTaskPanelArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L428) |
| `ShowTriadArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L435) |
| `ShowWebDialogArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L442) |
| `ShrinkwrapCreateArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L449) |
| `Sketch3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_021.rs#L461) |
| `Sketch3DEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L8) |
| `Sketch3DInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L25) |
| `SketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L43) |
| `SketchBlockDefinitionInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L50) |
| `SketchBlockInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L61) |
| `SketchCustomLineTypeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L75) |
| `SketchDependent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L85) |
| `SketchDependentsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L94) |
| `SketchEditEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L101) |
| `SketchEntityFormatArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L112) |
| `SketchEntityFormatView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L119) |
| `SketchEntityInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L128) |
| `SketchFormatModesView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L146) |
| `SketchInferenceScopeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L153) |
| `SketchInferenceScopeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L160) |
| `SketchInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L169) |
| `SketchMoveDimensionChange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L191) |
| `SketchMoveGeometricChange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L201) |
| `SketchOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L211) |
| `SketchOrientation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L224) |
| `SketchRectangleArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L238) |
| `SketchRectangleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L247) |
| `SketchReferenceKeyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L255) |
| `SketchSettingsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L262) |
| `SketchTextResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L269) |
| `SlotRepick` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L277) |
| `SnapConstraintArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L285) |
| `SolveSketch3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L294) |
| `SolveSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L305) |
| `SplineHandleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L316) |
| `StandardStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L325) |
| `StandardStyleResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L336) |
| `StatusTextResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L343) |
| `StringFromValueArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L350) |
| `StringResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L358) |
| `StrokeSetResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L365) |
| `StyleChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L375) |
| `StyleLibrariesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L383) |
| `StyleLibraryInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L390) |
| `SubmitCommandLineArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L399) |
| `SubstituteComponentsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L406) |
| `SuppressOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L416) |
| `TableRow` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L424) |
| `TaskPanelClosedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L432) |
| `TaskPanelSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L442) |
| `TextStyleInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_022.rs#L455) |
| `ThemeSummary` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L8) |
| `ThemeView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L17) |
| `ThreadInfoResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L26) |
| `ThreadTableQueryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L45) |
| `ThreadTableQueryResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L55) |
| `TitleBlockField` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L65) |
| `TitleBlockFieldsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L74) |
| `TitleBlockFieldsResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L81) |
| `ToleranceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L89) |
| `TopologyRef` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L100) |
| `TransactionBeginArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L109) |
| `TransactionEventPayload` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L116) |
| `TransactionHistory` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L126) |
| `TransactionHistoryArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L136) |
| `TransactionHistoryEntry` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L143) |
| `TransactionJumpToArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L151) |
| `Transform3DArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L159) |
| `Transform3DResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L172) |
| `TransformOccurrenceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L180) |
| `TransformSketchArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L188) |
| `TransformSketchResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L201) |
| `TreeNode` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L208) |
| `TriadDragEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L218) |
| `TriadSegmentEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L231) |
| `TriadSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L241) |
| `UndoState` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L254) |
| `UnfoldResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L264) |
| `UnitStringArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L271) |
| `UnitsTypeArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L278) |
| `UnitsTypeResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L285) |
| `UnregisterClientApplicationArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L292) |
| `UpdateAppearanceArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L299) |
| `UpdateDocumentArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L316) |
| `UpdateDocumentResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L323) |
| `UpdateInteractionGraphicsArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L331) |
| `UpdateMiniToolbarArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L339) |
| `UpdateProgressArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L347) |
| `UpdateProgressResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L356) |
| `ValidateBodyArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L364) |
| `ValidateBodyResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L372) |
| `ValueResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L380) |
| `ViewCurvesArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L387) |
| `ViewCurvesResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L394) |
| `ViewFrameInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L401) |
| `ViewInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L411) |
| `ViewResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L423) |
| `ViewTabInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L430) |
| `WebDialogChangedEvent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L440) |
| `WebDialogSpec` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_023.rs#L450) |
| `WireInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L8) |
| `WirePolyline` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L21) |
| `WireframeDisplayModeOptionsView` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L29) |
| `WorkAxisInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L38) |
| `WorkPlaneInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L57) |
| `WorkPlaneRefSlot` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L87) |
| `WorkPlaneScalar` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L96) |
| `WorkPointInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L106) |
| `WorkSurfaceDetailResult` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L125) |
| `WorkSurfaceInfo` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L132) |
| `WorkSurfaceRefArgs` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/bindings_024.rs#L147) |

## featureargs

| Type or trait | Source |
| --- | --- |
| `Arg` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L7) |
| `BendOptions` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L13) |
| `BendPart` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L29) |
| `Boss` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L47) |
| `BoundaryPatch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L61) |
| `BridgeSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L78) |
| `Chamfer` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L91) |
| `Coil` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L119) |
| `Combine` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L147) |
| `CoreCavity` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L165) |
| `CornerRoundEdgeSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L179) |
| `DatumLabel` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L187) |
| `DeleteFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L195) |
| `DirectEdit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L208) |
| `Draft` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L229) |
| `Emboss` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L248) |
| `Extend` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L271) |
| `Extrude` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L288) |
| `FaceOffset` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L323) |
| `FacePair` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L337) |
| `FairSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L345) |
| `FillSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L359) |
| `Fillet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L372) |
| `FilletEdgeSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L400) |
| `FilletRadiusPoint` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L411) |
| `FitSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L419) |
| `FlangeEdgeSet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L434) |
| `FlangeWidthExtent` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L442) |
| `FreeformBox` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_000.rs#L452) |
| `FreeformPlane` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L8) |
| `FreeformQuadBall` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L22) |
| `FullRoundFillet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L35) |
| `GeomEdgeSel` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L49) |
| `GeomFaceSel` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L57) |
| `Grill` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L65) |
| `Hole` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L79) |
| `HoleClearance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L141) |
| `Hull` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L153) |
| `Lip` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L313) |
| `Loft` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L328) |
| `LoftAreaStop` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L348) |
| `LoftEnd` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L356) |
| `LoftRail` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L366) |
| `LoftSection` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L375) |
| `Mesh` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L387) |
| `MidSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L400) |
| `Mirror` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L415) |
| `ModelTolerance` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L435) |
| `MoveBody` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_001.rs#L448) |
| `MoveBodyOp` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L8) |
| `MoveFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L22) |
| `NetworkSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L38) |
| `PatternBoundary` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L51) |
| `PatternCircular` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L61) |
| `PatternPlacement` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L81) |
| `PatternRectangular` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L94) |
| `PatternSketchDriven` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L116) |
| `ReplaceFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L129) |
| `Rest` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L143) |
| `Revolve` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L159) |
| `Rib` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L193) |
| `RuleFillet` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L219) |
| `RuledSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L232) |
| `Sculpt` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L250) |
| `SculptSurface` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L265) |
| `SheetMetalBend` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L273) |
| `SheetMetalContourFlange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L289) |
| `SheetMetalContourRoll` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L309) |
| `SheetMetalCorner` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L324) |
| `SheetMetalCornerSeam` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L346) |
| `SheetMetalCosmeticBend` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L369) |
| `SheetMetalCut` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L384) |
| `SheetMetalFace` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L400) |
| `SheetMetalFlange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L415) |
| `SheetMetalFold` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_002.rs#L447) |
| `SheetMetalHem` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L8) |
| `SheetMetalLip` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L30) |
| `SheetMetalLoftedFlange` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L47) |
| `SheetMetalPunch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L69) |
| `SheetMetalRefold` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L89) |
| `SheetMetalRip` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L101) |
| `SheetMetalUnfold` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L124) |
| `Shell` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L136) |
| `ShellFaceThickness` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L155) |
| `Simplify` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L164) |
| `SnapFit` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L177) |
| `Split` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L193) |
| `SplitSolid` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L205) |
| `Stitch` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L226) |
| `SurfaceOffset` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L239) |
| `Sweep` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L251) |
| `SweepTwistStation` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L280) |
| `Thicken` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L288) |
| `Thread` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L307) |
| `ToleranceFrame` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L330) |
| `Trim` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L340) |
| `Unwrap` | [Rust source](https://github.com/Oblikovati/Oblikovati.API/blob/develop/rust/src/wire/featureargs/bindings_003.rs#L358) |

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
