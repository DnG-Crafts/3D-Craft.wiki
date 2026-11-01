# Getting Ready to Print

## Set your printer bed

In [Settings](Settings), choose a preset for your printer or type the bed's width and length. The workplane takes that size.

## Lay parts out

- **Lay Flat** puts each selected part down on its biggest flat face.
- **Auto-Arrange on Bed** puts the selected parts in rows on the workplane, or every shape if nothing is selected. You set the gap between parts, and can allow quarter turns to fit them better.

## Check the part

**Overhang Map** (in the ribbon's Visibility group, or the View menu) colors the faces that are likely to need support.

**Section View** cuts the view open along X, Y, or Z to look inside. It only changes the view, not the design.

## Print Estimate

**Tools > Print Estimate** works out figures for the selection, or for the whole design if nothing is selected.

![The Print Estimate dialog](images/print-estimate.png)

You set the **material**, **infill**, **solid skin**, and **filament price per kg**. It shows:

- Size and solid volume
- Weight, filament length, and plastic cost
- Center of gravity
- Whether the part would stand up by itself or tip over

**Save Parts List** writes a CSV spreadsheet of each part's size, weight, and cost.

These figures are estimates, so trust your slicer's numbers over them. Separate shapes that overlap are counted twice unless they're grouped first.

## Send it to your slicer

**Print in Slicer** sends the selection, or the whole design if nothing is selected, straight to your slicer as a 3MF. Use **File > Choose Slicer** to pick which program it opens.

## Export a file

**File > Export** saves everything in the design or just the selected shapes, as STL, 3MF, OBJ, GLB, or SVG. See [Files and History](Files-and-History).
