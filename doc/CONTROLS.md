# Control defaults and ranges

Generated from LensControlRanges.numeric. Editor limits are recommendations;
the valid domain is checked before authored endpoints reach rendering. All
values must be finite. A null per-side border width inherits borderThickness.
Angles use degrees; pixel units are Flutter logical pixels.

| Control | Default | Editor min | Editor max | Valid domain | Unit |
| --- | ---: | ---: | ---: | --- | --- |
| `refThickness` | 27.15 | 0 | 64 | 0 … unbounded | px |
| `refDistance` | 0.079 | 0 | 0.16 | 0 … unbounded | Studio scalar |
| `refFactor` | 1.41 | 1 | 2.5 | 1 … unbounded | Studio scalar |
| `refDispersion` | 4.92 | 0 | 20 | 0 … unbounded | Studio scalar |
| `refFresnelRange` | 25.42 | 1 | 100 | >0 … unbounded | Studio scalar |
| `refFresnelHardness` | 17.5 | 0 | 32 | 0 … unbounded | Studio scalar |
| `refFresnelFactor` | 20 | 0 | 40 | 0 … unbounded | Studio scalar |
| `glareRange` | 23.33 | 1 | 100 | >0 … unbounded | Studio scalar |
| `glareHardness` | 13.33 | 0 | 32 | 0 … unbounded | Studio scalar |
| `glareFactor` | 75.5 | 0 | 100 | 0 … unbounded | Studio scalar |
| `glareConvergence` | 49.17 | 0 | 100 | 0 … unbounded | Studio scalar |
| `glareOppositeFactor` | 80 | 0 | 100 | 0 … unbounded | Studio scalar |
| `glareAngle` | -45 | -90 | 90 | unbounded … unbounded | degrees |
| `blurRadius` | 1 | 0 | 32 | 0 … 100 | px |
| `blurSpread` | 0 | 0 | 32 | 0 … 100 | px |
| `shadowExpand` | 25 | 0 | 80 | 0 … unbounded | px |
| `shadowFactor` | 15 | 0 | 100 | 0 … unbounded | Studio scalar |
| `shadowPosition.x` | 0 | -64 | 64 | unbounded … unbounded | px |
| `shadowPosition.y` | -10 | -64 | 64 | unbounded … unbounded | px |
| `innerShadowStrength` | 0.055 | 0 | 0.35 | 0 … 1 | Studio scalar |
| `innerShadowDepth` | 12 | 0 | 48 | 0 … unbounded | px |
| `innerShadowAngle` | 45 | -180 | 180 | unbounded … unbounded | degrees |
| `shapeWidth` | 200 | 1 | 10000 | >0 … unbounded | px |
| `shapeHeight` | 200 | 1 | 10000 | >0 … unbounded | px |
| `shapeRadius` | 100 | 0 | 100 | 0 … 100 | % |
| `shapeRoundness` | 3.13 | 1 | 8 | 1 … 20 | Studio scalar |
| `mergeRate` | 0.05 | 0 | 0.08 | 0 … 1 | Studio scalar |
| `springSizeFactor` | 50 | 0 | 100 | 0 … unbounded | Studio scalar |
| `borderThickness` | 0 | 0 | 12 | 0 … unbounded | px |
| `borderTopThickness` | 0 | 0 | 12 | 0 … unbounded | px |
| `borderRightThickness` | 0 | 0 | 12 | 0 … unbounded | px |
| `borderBottomThickness` | 0 | 0 | 12 | 0 … unbounded | px |
| `borderLeftThickness` | 0 | 0 | 12 | 0 … unbounded | px |
| `borderInset` | 0 | 0 | 12 | 0 … unbounded | px |
| `borderSoftness` | 0.75 | 0 | 8 | 0 … unbounded | px |
| `borderBlur` | 0 | 0 | 16 | 0 … unbounded | px |
| `step` | 9 | 0 | 9 | 0 … 9 | Studio scalar |
| `bgType` | 1 | 1 | 1 | unbounded … unbounded | Studio scalar |

Blur radius + spread must be at most 100. Tint/glare/Fresnel/border colors use
Flutter Color channels and alpha. Booleans: blurEdge=true, showShape1=false,
all four border side switches=true. Tint defaults to transparent 0x00DB1212;
optical color overrides are transparent, borderColor is opaque white.
Morph direction defaults to center. step is diagnostic; bgType is compatibility
metadata. Both are marked editorEnabled=false.

Morph wobble: default 0.72 in morphStage, domain 0–1. The advanced GlassStage
constructor retains its original wobble default 0. Radius override: null or
0–100%. Bounce distance: default 30 px, nonnegative. Impact: default 38 px,
nonnegative. Dynamic limits depend on target shape, speed and safe-area room.
Stage duration 460 ms, travel 220 ms, settle 720 ms; wobble adds settling time.
Bud open/close: 900/600 ms and positive; wobble 0.4 with domain 0–1. Bud distance
is null or 0–10 px; overlap is null or nonnegative, mutually exclusive. Defaults
use 16% overlap of the smaller cross-axis size. Up to eight buds are supported.
Source regions must have positive size within normalized 0–1 bounds.

Dimensions are positive; percentages are >0 to 100, explicit min defaults to 1,
max to infinity. Placement gaps are finite and nonnegative; offsets are finite.
Fit content extra can be negative; resolution respects explicit min/max.
There is no universal screen-independent maximum for dimensions or gaps.
