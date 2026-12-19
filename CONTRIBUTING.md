# Contributing

The master repository is private. Public documentation and support are at
https://github.com/V-DevX/lenscraft_docs and its issue tracker.
Arrange access and written contribution terms directly with the owners before
sharing code. Do not assume an open-source contribution license.

Run `flutter pub get`, `dart format .`, `flutter analyze`, `flutter test`,
`dart doc`, and `flutter pub publish --dry-run` from the package root. Run
example analysis/tests/builds from example/. Add focused regressions for
changes to geometry, lifecycle, shader uniforms and animation continuity.
Never reorder shader uniforms without updating GlassPainter and tests.
Preserve third-party notices. Document visual changes and SDK constraints.
Never commit credentials, build output or personal SDK paths.
