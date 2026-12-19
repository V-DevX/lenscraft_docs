# Public API and lifecycle

Import only `package:lenscraft/lenscraft.dart`. The entry point exports the
factory API, immutable configurations, useful existing advanced controllers,
shared backdrop and legacy widget class. Implementation painters, capture
schedulers and animation drivers are intentionally not exported. `lib/src`
imports are reserved for the package's own tests.

| Surface | Members and semantics |
| --- | --- |
| `lens` | morph, bud, morphGroup, budSource, budStage, morphSource, morphBud, controls; optical style builders; open, stage and budTarget |
| `morphStage` | dimension/content required; placement, direction, duration, controls, stretchFactor, radius, tint, blurRadius, wobble, bounceDistance, impactExtent, curve, travelCurve, onTap, onOutsideTap |
| `lens.morph` | name/initStage/stages, child, controller, dragging, respectSafeArea, backdropColor, backdropSource, onStageChanged |
| `lens.bud` | source/buds, name, child, placement, alignment, controller, mergeRate, respectSafeArea, keepInBounds, backdropColor |
| `lens.budStage` | dimension/content, direction, distance or overlap, sourceRegion, radius/roundness/tint/controls/stretchFactor, openDuration, closeDuration, wobble, initiallyOpen, onTap |
| `lensSize`, `lensDimension`, `size` | square/equal axes, mixed axes, pixels, percent, rem, em, fitContent; explicit min/max via dimension factories |
| `lensPlace` | center(horizontal, vertical), topCenter(top, horizontal), bottomCenter(bottom, horizontal), leftCenter(left, vertical), rightCenter(right, vertical), tl(top,left), tr(top,right), bl(bottom,left), br(bottom,right) |
| `lensDirection`, `lensMorphDirection` | center, top, right, bottom, left, tl, tr, bl, br |
| `lensBudDirection` | right, left, up, down, tl, tr, bl, br |
| `lensBudAlignment` | fixed, center/centerHorizontal (X only), screenCenter (both axes) |
| `LensTarget`, `morph`, `bud` | named lens, stage and bud selectors with optional inLens qualification |
| `LensStageController` | stageId, backdropSource, goTo, open, whenSettled; one group per handle; pre-attachment requests queue |
| `LensBudController` | isOpen, open, close, toggle, closeAll; dispose when externally owned |
| `LiquidGlassMorphController` | stages/initialStage, target/duration/curve/wobble/stageId/currentStage, setStage, morphToStage, morphTo, whenSettled; creator disposes |
| `LiquidGlassBudController` | isOpen, open, close, toggle; creator disposes |
| `LiquidGlassBackdropSource` | controller and child; wrap the scene behind a lens |
| `LiquidGlassBackdropController` | boundaryKey, refresh; creator disposes |
| `LiquidGlassControls` | all numeric optical/shape/motion/border values, colors, booleans, copyWith, lerp, fromJson/toJson, validate/validated |
| `LensControlRange`, `LensControlRanges` | defaults, editor ranges, domains, units, accepts; read numeric map |
| `SpringStretchController` | advanced position/speed/drag state, updateConfiguration/updateSize and pointer/drag operations; creator disposes |

`onStageChanged` reports the requested stage; it does not mean movement has
finished. Use whenSettled for completion. `onOutsideTap` is optional and only
used when supplied. Lens content and all buttons remain application-owned.
Externally created ChangeNotifiers, backdrop controllers, and controls/position
ValueNotifiers must be disposed by their creator after dependent widgets unmount.
Low-level bounds/anchors use local widget coordinates. Only one position
listenable or corner anchor can be supplied. The single bud/spec controller
pair and the multi-bud list are mutually exclusive.

The generated DartDoc includes full signatures for every exported class,
constructor, property and method, including advanced legacy aliases. Run
`dart doc` locally. The HTML output is intentionally excluded from publication
because pub.dev generates it from the source documentation.

For reduced motion and keyboard semantics, see doc/ACCESSIBILITY.md in the package.
