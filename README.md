# lenscraft

Shader-driven liquid glass for Flutter: refraction, blur, tint, Fresnel edges,
glare, borders and shadows, with stage morphing, attached buds, smooth merging,
screen travel, spring stretching and responsive sizing. Version **0.1.0**.

The API wraps the existing rendering implementation without introducing native
plugin code or external runtime dependencies beyond Flutter.

## Installation

After the first version is published:

```yaml
dependencies:
  lenscraft: ^0.1.0
```

Until then, use the separately supplied SDK through a local path dependency. This repository contains documentation and integration examples. Requires Flutter >=3.44.8 and Dart
>=3.12.2 <4.0.0, matching the verified toolchain. Lower versions are unverified.

## Complete quick start

```dart
import 'package:flutter/material.dart';
import 'package:lenscraft/lenscraft.dart';

void main() => runApp(const MaterialApp(home: GlassPage()));

class GlassPage extends StatelessWidget {
  const GlassPage({super.key});

  @override
  Widget build(BuildContext context) => Scaffold(
    body: lens.morph(
      name: 'card',
      initStage: 'plus',
      child: const DecoratedBox(
        decoration: BoxDecoration(gradient: LinearGradient(
          colors: [Colors.pink, Colors.lightBlue, Colors.teal],
        )),
      ),
      stages: () => {
        'plus': morphStage(
          dimension: lensSize.square(60),
          placement: lensPlace.bottomCenter(28),
          content: const Icon(Icons.add),
          onTap: (stage) => stage.goTo('details'),
        ),
        'details': morphStage(
          dimension: lensDimension.size(size.percent(85), size.pixels(160)),
          placement: lensPlace.bottomCenter(28, 16),
          direction: lensDirection.top,
          radius: 24,
          content: const Center(child: Text('Tap to return')),
          onTap: (stage) => stage.goTo('plus'),
        ),
      },
    ),
  );
}
```

## Components and examples

| Use case | API |
| --- | --- |
| Change shape, content or screen position | `lens.morph`, `morphStage` |
| Open attached shapes from a source | `lens.bud`, `lens.budSource`, `lens.budStage` |
| Put morph stages inside a source or bud | `lens.morphGroup`, `lens.morphSource`, `lens.morphBud` |
| Open a mounted stage from another function | `lens.open(morph.stage('details', inLens: 'card'))` |
| Open a mounted bud from another function | `lens.open(bud.named('note', inLens: 'menu'))` |
| Keep completed lenses and spawn the next | `LiquidGlassLens.repeating` |
| Supply raw controllers, anchors or a shared scene | `LiquidGlassLens`, `LiquidGlassBackdropSource` |

See the detailed usage guide ([doc/usage.md](doc/usage.md)) for morph, bud and nested snippets.
See [usage examples](doc/usage.md) for morphing, budding and nesting.
The SDK distribution includes a separate interactive Flutter example app.

## Configuration

`lens.controls` groups `refraction`, `fresnel`, `glare`, `blur`, `shadow`,
`innerShadow`, `border`, `shape`, `motion`, and `tint`. For example:

```dart
final material = lens.controls(
  border: lens.border(1, Colors.white54, (1, 2, 1, 2)),
  blur: lens.blur(radius: 8),
  motion: lens.motion(spring: 50, mergeRate: 0.02),
);
material.validated();
```

Read all defaults, domains and editor ranges ([doc/CONTROLS.md](doc/CONTROLS.md)).
`LensControlRanges.numeric` provides the same metadata programmatically.
Editor limits guide sliders; they do not silently clamp advanced values.

Dimensions support pixels, percentages, rem, em and measured content. Percent
uses available safe area; rem/em follow text scaling. Placement has all nine
anchors with explicit gaps. Morph direction controls the growth pivot
independently from placement. Corner radius is a percentage, not pixels.
Bud/source optics share one material; bud shape geometry can differ.

## Controllers and animation

Prefer the stage/bud callback handles. `LensStageController.goTo` changes a
stage; `LensBudController.open/close/toggle/closeAll` controls named buds.
`stage.open(...)` acts immediately; `stage.whenSettled.open(...)` defers until
the current morph and travel settle. Unique mounted names are required for
global actions. Stage controller handles are plain objects and have no dispose
method. Dispose externally created ChangeNotifier controllers and ValueNotifiers.

`morphDuration(total, travel, settle)` uses integer milliseconds. Supplied
travel/settle sum to total. Moving stages default to 220 ms travel plus 720 ms
landing; stationary shape duration defaults to 460 ms, with wobble settle time
added by the existing animation system. Buds open in 900 ms and close in 600 ms.
Dragging defaults to true and stretch factor to 50; setting stretch factor to
zero disables stretching. See API and lifecycle notes ([doc/API.md](doc/API.md)).

## Platforms and limitations

This is Flutter rendering code with no unconditional dart:io import in lib/.
Android, iOS, Windows, macOS, Linux and GPU-backed Web renderers are architectural
targets, not equally verified devices. See the verification matrix ([doc/VERIFICATION.md](doc/VERIFICATION.md))
for actual compile and runtime evidence. The HTML renderer is unsupported.
Backend/device visual equivalence needs device testing; no universal visual
equivalence claim is made. The package shader is bundled automatically under
`packages/lenscraft/shaders/liquid_glass.frag`.

## Performance and troubleshooting

Keep backgrounds bounded and avoid rebuilding complex scene content for each
animation tick. Use a shared backdrop controller for sibling lenses. Call its
refresh method after custom painting when automatic notifications are insufficient.
The program is cached; individual shaders, images, tickers and listeners have
per-instance lifecycles. Blur above radius 3 uses captured blurred images and
can cost more than inline blur. Capture requests are coalesced and throttled.
No frame-rate or benchmark guarantee is made.

If glass is absent, check painted bounds, the GPU renderer, and shader-loading
diagnostics. If a global action fails, check mounted names and inLens. If a bud
clips, check safe area, keepInBounds and available dimensions. See
troubleshooting ([skills/lenscraft/troubleshooting.md](skills/lenscraft/troubleshooting.md)).

## Reference, migration and licensing

Browse the [public API guide](doc/API.md), [AI integration skill](skills/lenscraft/SKILL.md), and [release history](CHANGELOG.md).
Public documentation and support are provided through
https://github.com/V-DevX/lenscraft_docs and its issue tracker.
See CONTRIBUTING.md for the private source contribution process.

The Free Source-Available License (`LICENSE`) was approved by Antony Vasanth
and Muthu Selvan for 0.1.0. It permits personal and commercial application use
and restricts standalone redistribution. It has not been legally reviewed;
retained third-party MIT permissions remain in effect. See THIRD_PARTY_NOTICES.md.

Documentation and support: https://github.com/V-DevX/lenscraft_docs
Issues: https://github.com/V-DevX/lenscraft_docs/issues

Accessibility: lenses follow system reduced-motion preferences automatically.
Use `LensAccessibility(reduceMotion: true, child: ...)` to override a subtree.
Tap actions support keyboard focus and Enter/Space. Label icon-only content
using Flutter's semanticLabel. See [accessibility](doc/ACCESSIBILITY.md).

The SDK requires only Flutter at runtime. Report reproducible integration problems through [GitHub Issues](https://github.com/V-DevX/lenscraft_docs/issues).
