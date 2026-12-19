# Accessibility

Lenses follow the platform's disabled-animation preference and iOS reduced
motion setting. Reduced motion immediately resolves shape changes and travel,
suppresses morph flashes and settling hops, and sets rendered stretching to
zero. Bud opening, closing and nested morphs use the same preference. Application
actions, final placement and content remain usable. Normal motion retains the
existing optical, travel, wobble and spring calculations and defaults.

An application can override the policy for a subtree:

```dart
LensAccessibility(
  reduceMotion: true,
  child: lens.morph(initStage: 'plus', stages: () => stages),
)
```

Use null to follow the system; false explicitly chooses normal lens motion.
Changing the preference during a transition completes its current destination
and resolves its settlement future. Controllers do not need replacement.

A lens or bud with an onTap action participates in focus traversal and exposes
a semantic button/tap action. Tab reaches it, and Enter or Space activates it.
Custom controls inside lens content retain their own actions and focus targets.
Icon-only content must include an application-appropriate label, for example
`Icon(Icons.add, semanticLabel: 'Open details')`. Visible text also supplies a
readable label; the SDK does not invent application-specific descriptions.

Test large text, screen-reader announcements, keyboard traversal and pointer
interaction in the consuming application's actual layout. The package tests
exercise keyboard activation, reduced motion, a policy change during travel,
and a morph group hosted inside an attached bud. These do not certify every
screen reader or operating system.

Keyboard focus uses a Theme.focusColor overlay clipped to the lens silhouette.
Pointer/idle rendering does not display that overlay.
