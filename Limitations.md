# Limitations

## Meshes, not exact CAD

Shapes are triangle meshes, so curves are made of small flat pieces, and there's no STEP export.

## Direct modeling is final

A fillet, shell, or sculpt turns a shape into a plain mesh. You can undo it, but you can't change its size or parameters afterward. Do parameter-driven sizing first.

## Check sizes before relying on them

Printer bed sizes, real-size objects, electronics shapes, and Gridfinity parts should be checked against the real thing. Threads, pegs, hinges, and molds are worth a test print, because their fit depends on your printer and material.

## Estimates are estimates

Your slicer's figures for weight and supports are the ones to trust. The Overhang Map and Print Estimate are a guide.

## Windows

3D Craft is developed and tested on Windows. Some features, such as saved preferences and opening a slicer, currently rely on it.

## Importing 3MF

Importing a 3MF brings in the geometry but not the colors.

## History limits

History holds 200 steps, and a file keeps up to about 200 MB of it. See [Files and History](Files-and-History#history-is-saved-with-the-design).
