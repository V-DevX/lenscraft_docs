---
name: lenscraft
description: Integrate lenscraft liquid glass into Flutter apps using morph stages, attached buds, cross nesting, responsive dimensions, optical controls and named actions.
---

Import `package:lenscraft/lenscraft.dart` and use the `lens` factories. Give the
lens a bounded layout and a painted child/backdrop to refract. Do not import
lib/src or duplicate shader assets in the app pubspec.

Choose lens.morph for shape/content stages, lens.bud for attached shapes, and
lens.morphGroup with lens.morphSource/morphBud for nested stage groups.
Stage content is supplied by the app. Use stage.goTo for local morphing,
stage.open for immediate nested actions, and stage.whenSettled.open for a
dependent action. lens.open needs a mounted named lens; qualify ambiguous
stage names with morph.stage(name, inLens: groupName).

Read [components.md](components.md) for selection, [controllers.md](controllers.md)
for lifecycle, [configuration.md](configuration.md) for sizing/ranges,
[examples.md](examples.md) for maintained snippets, and
[troubleshooting.md](troubleshooting.md) for failures and platform limits.
Do not publish, upload or change licensing as part of an integration task.

For reduced motion and keyboard semantics, read [ACCESSIBILITY.md](../../doc/ACCESSIBILITY.md).
