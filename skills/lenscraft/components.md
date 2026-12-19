# Components

`lens.morph(name:, initStage:, stages: () => {...})` owns stage shape, flash,
motion, stretching and settle. Each morphStage requires dimension and content.
`lens.bud(source:, buds: () => {...})` owns a source and up to eight buds.
Use lens.budSource and lens.budStage for ordinary shapes. Put a morphGroup
in the source, or use lens.morphBud(group:) for a bud that itself morphs.
The source and buds share optical material. alignment.center centers the
whole cluster horizontally at its current vertical placement; screenCenter
centers both axes. Use LiquidGlassLens only for direct/advanced controllers.
