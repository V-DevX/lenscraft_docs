# Platform verification

The example Android release APK and Windows release application compiled
successfully with Flutter 3.44.8 / Dart 3.12.2. The latest example suite passes
three tests, including repeated Bud/Nested tab changes and nested morphing.
The package owner reports successful testing on a physical Android phone.
That report does not establish visual equivalence on every Android device.

Earlier package verification passed 104 automated package tests, independent
installation/shader checks and Windows profile integration tests. The example
also compiled for Web release and Android debug. Publication validation must
be repeated for the final release snapshot after the latest example updates.

iOS, macOS and Linux compilation/runtime checks remain unverified locally.
Hosted CI has been prepared but has not been run by this task. Screen-reader
coverage and performance on other devices require additional verification.
No universal frame-rate or visual-equivalence guarantee is made.
