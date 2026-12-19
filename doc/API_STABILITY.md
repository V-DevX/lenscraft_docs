# Public API contract for 0.1

Import `package:lenscraft/lenscraft.dart`. The supported beginner surface is
`lens.morph`, `lens.bud`, `lens.morphGroup`, their stage/source factories, the
geometry helpers, `lens.controls` style builders and named `lens.open` actions.
`LensAccessibility` configures the motion policy for a subtree.

Existing public legacy configuration and controller class names remain exported
for advanced integrations. They keep their constructors and useful methods;
the migration does not require renaming application classes. The shader
uniform layout, raw Studio control units and normal-motion defaults are kept.
Invalid duration/geometry values can now produce an ArgumentError in release
builds instead of failing later during layout or animation.

`lib/src` is not a supported application import. Test-only implementation
imports are used by this package's rendering and physics regressions. Internal
helpers may change without constituting a public API promise.

Before 1.0, use patch releases for compatible fixes and minor version increments
for breaking public changes. A release review must compare the public entry
exports, factory signatures, defaults, valid domains, controller ownership and
callback timing against the previous version. Record intentional changes in
CHANGELOG.md with migration examples. Do not promise stability for unsupported
renderers or platforms that have only static-analysis evidence.
