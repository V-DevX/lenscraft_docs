# Configuration

Use size.pixels/percent/rem/em/fitContent, lensSize.size for equal axes, and
lensDimension.size for mixed axes. Percent is >0 to 100. rem/em follow text
scaling. Fit-content needs measurable content, not unbounded Expanded children.
lensPlace offers center, edge centers and tl/tr/bl/br. Gaps are nonnegative.
Morph direction selects growth pivot independently from final placement.
Spring factor defaults to 50, dragging to true; only zero disables stretch.
Use lens.controls and the border/refraction/fresnel/glare/blur/shadow/shape/
motion builders. LensControlRanges.numeric publishes defaults and editor
limits separately from valid domains. See ../../doc/CONTROLS.md.
Bud distance is 0–10 pixels; overlap is nonnegative. Do not supply both.
