# Lens

Import once:

```dart
import 'package:lenscraft/lenscraft.dart';
```

## Morph

Declare only the stages and their content. The lens owns shape morphing, screen travel, flash, stretch, landing, and drag handling.

```dart
lens.morph(
  name: 'card',
  initStage: 'plus',
  child: pageBackground,
  stages: () => {
    'plus': morphStage(
      dimension: lensSize.size(size.pixels(60)),
      placement: lensPlace.bottomCenter(24),
      radius: 100,
      content: (_, _) => const Icon(Icons.add),
      onTap: (stage) => stage.goTo('details'),
    ),
    'details': morphStage(
      dimension: lensDimension.size(size.percent(85), size.pixels(190)),
      placement: lensPlace.bottomCenter(24, 16),
      direction: lensMorphDirection.top,
      duration: morphDuration(940, 220, 720),
      controls: lens.controls(
        border: lens.border(2, Colors.white),
        motion: lens.motion(spring: 50),
      ),
      content: (_, stage) => TextButton(
        onPressed: () => stage.goTo('message'),
        child: const Text('Continue'),
      ),
    ),
    'message': morphStage(
      dimension: lensDimension.size(size.percent(85), size.pixels(90)),
      placement: lensPlace.topCenter(24, 16),
      content: (_, _) => const Center(child: Text('Done')),
    ),
  },
)
```

`lensSize.size(oneDimension)` uses the same dimension for width and height. `lensDimension.size(width, height)` mixes units. Available units are `size.pixels(value)`, `size.percent(value)`, `size.rem(value)`, `size.em(value)`, and `size.fitContent(extra: value)`. Percent uses the available safe area. `rem` uses the theme body font size and `em` uses the nearest default text style font size; both follow accessibility text scaling. Fit content measures the stage widget. You can also use the existing `lensSize.square`, `lensSize.content`, and `lensDimension` helpers.

`lensPlace` has `center`, `topCenter`, `bottomCenter`, `leftCenter`, `rightCenter`, `tl`, `tr`, `bl`, and `br`. The first number is the gap from the named edge; the second is the gap on the other axis. For example, `lensPlace.tl(20, 30)` means 20 from the top and 30 from the left. `lensMorphDirection` has `center`, `top`, `right`, `bottom`, `left`, and four corner directions.

`morphDuration(totalMilliseconds, travelMilliseconds, settleMilliseconds)` takes numbers; the last two are optional. For a moving stage, travel and settle add up to the total. When omitted, the lens splits the total between them. For a stationary stage, the total controls the shape transition. Other optional stage values include `radius`, `tint`, `blurRadius`, `wobble`, `bounceDistance`, `impactExtent`, `onTap`, and `onOutsideTap`.

Dragging is on by default. The stretch factor defaults to 50 and responds to drag and travel speed. Set `dragging: false` on `lens.morph` to disable dragging, or `stretchFactor: 0` on a stage to disable stretch. `lens.budSource` also accepts `dragging` and `stretchFactor`. Other stretch values increase or reduce its strength.

## Bud

The source and buds share one glass surface. A bud can itself be a morph group.

```dart
lens.bud(
  name: 'menu',
  placement: lensPlace.topCenter(24),
  alignment: lensBudAlignment.center,
  child: pageBackground,
  source: lens.budSource(
    dimension: lensSize.size(size.pixels(60)),
    content: const Icon(Icons.add),
    onTap: (buds) => buds.open('note'),
  ),
  buds: () => {
    'note': lens.budStage(
      dimension: lensDimension.size(size.pixels(150), size.pixels(54)),
      direction: lensBudDirection.right,
      content: const Text('A note'),
    ),
  },
)
```

`lensBudAlignment.center` centers the whole visible source-and-bud cluster horizontally as a bud opens. It keeps the group's vertical placement, so a source at the top stays at the top. `lensBudAlignment.screenCenter` centers on both axes. `lensBudAlignment.fixed` leaves the source anchored.

For nested morphing, pass `lens.morphGroup(initStage: ..., stages: () => {...})` as the source of `lens.bud`, or wrap it with `lens.morphBud(group: ...)` as a bud. A morph group uses the same `morphStage` definitions. Inside a source morph stage, `stage.open(bud['note'])` opens its bud. Inside a bud morph stage, `stage.goTo('expanded')` morphs that bud. The SDK distribution also includes an interactive example app.

For a morphing bud source, `placement` sets its starting screen position. Each stage's `direction` independently sets its growth pivot: `center` expands around the source center, while `right` grows from its left edge. The bud wrapper does not add an implicit corner anchor.

## Open from any function

```dart
lens.open(morph['details']);
lens.open(bud['note']);
lens.open(morph.stage('details', inLens: 'card'));
```

Give a lens a unique `name` to use `lens.open` outside its callbacks. If multiple mounted lenses contain the same stage name, set `inLens`. `morph.plus` is a shortcut for `morph['plus']`.

Within stage content, `stage.open(morph['details'])` or `stage.open(bud['note'])` chooses the current group when it contains that target. A source stage can also open a stage in one of its bud groups; the bud opens and morphs together, even when the parent has no global name. `stage.whenSettled.open(bud['note'])` waits for the current shape motion and travel before opening. `stage.open(...)` opens immediately. Both work from a function called by the stage content.

## Controls

`lens.controls(...)` accepts `border`, `borderInset`, `borderSoftness`, `borderBlur`, `refraction`, `fresnel`, `glare`, `blur`, `shadow`, `innerShadow`, `shape`, `motion`, `tint`, `backgroundType`, `step`, and `showShape1`. Unspecified values retain defaults. `lens.border(thickness, color)` applies thickness to every side; `lens.border(thickness, color, (top, right, bottom, left))` sets each side separately.

### Numeric ranges

`LensControlRanges.numeric` is the single source of defaults, suggested editor limits, valid domains, and units for numeric optical, shape, border, and motion controls. Keys follow `LiquidGlassControls.toJson()`; shadow position uses `shadowPosition.x` and `shadowPosition.y` for its nested coordinates. An editor can use `editorMin` and `editorMax` for sliders; these **do not clamp** values authored by developers. Use `controls.validate()` to list invalid fields, or `controls.validated()` to throw an `ArgumentError` for an invalid preset. Lens rendering also validates supplied control endpoints, so invalid numbers fail clearly before reaching the shader.

```dart
final range = LensControlRanges.numeric['mergeRate']!;
// defaultValue: 0.05, editorMin: 0, editorMax: 0.08.
// The wider valid domain is 0â€“1.
final glass = lens.controls(motion: lens.motion(mergeRate: 0.02));
glass.validated();
```

The slider ranges are for common visual settings. Width, height, fit-content sizing, placement gaps, and bounce room depend on the available safe area. `step` is a shader diagnostic, and `backgroundType` is retained for Studio compatibility; both have `editorEnabled: false`. Color channels and alpha use Flutter's `0â€“1` range. Boolean and direction controls have discrete choices rather than numeric ranges.

Morph stages accept wobble `0â€“1`, radius `0â€“100%`, nonnegative bounce distance and impact extent, positive travel duration, and nonnegative settle duration. `morphDuration(total, travel, settle)` requires positive total and travel values, nonnegative settle, and `travel + settle == total` when both are supplied. The suggested editor span for total motion is 160â€“1,600 ms; it is not a hard limit. A moving stage's default travel and settle durations are 220 ms and 720 ms; the 460 ms stage duration is used for shape transitions without travel.

Buds accept wobble `0â€“1`, radius `0â€“100%`, distance `0â€“10` logical pixels, or nonnegative overlap. Distance and overlap are mutually exclusive. A bud's source region is a nonempty normalized rectangle inside `0â€“1`, and a source supports at most eight buds. Bud opening and closing durations must be positive. `lens.bud` accepts merge rate `0â€“1`; the suggested editor span is `0â€“0.08` because the shader scales it by canvas height. The current default is `0.05`.
