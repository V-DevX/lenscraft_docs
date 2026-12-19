# Troubleshooting

No glass: check the renderer supports fragment shaders, the child has painted,
the lens has finite bounds, and the compiled package shader is bundled. A
failed shader load prints a diagnostic and leaves the child visible; it does
not substitute another glass effect. SVG/image decoding is not part of the SDK.
No named action: mount a uniquely named lens; qualify duplicate stage names.
No stretch: inspect springSizeFactor/stretchFactor and motion speed. A zero
factor disables it. Mouse hover and pointer dragging use distinct paths.
Bud clipping: use keepInBounds/respectSafeArea and dimensions that fit the host.
Web/native equivalence is not guaranteed by analysis; consult ../../doc/VERIFICATION.md.
Use the default GPU-backed Flutter renderer; the HTML renderer is not supported.
