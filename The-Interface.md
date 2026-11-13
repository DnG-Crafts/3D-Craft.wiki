# The Interface

![The 3D Craft main window](images/main-window.png)

From the top of the window down, you'll find the menu bar, the ribbon, and the property bar. The tool strip runs down the left of the view, and the side panels and their rail are on the right. The status bar runs along the bottom.

## Menu bar

| Menu | What's in it |
| --- | --- |
| **File** | New, Open, Open Recent, Save, Save As, Import, Trace a Picture, Export, Print in Slicer, Choose Slicer, Settings, Exit |
| **Edit** | Undo, Redo, Copy, Paste, Paste in Place, Duplicate, Delete, Select All |
| **Arrange** | Groups, Ungroup, Align, Mirror, Drop to Workplane, Center on Workplane, Lay Flat, Array, Auto-Arrange on Bed, Distribute, Make Same Size, Lock, Hide, Show All |
| **Modify** | Fillet, Chamfer, Face: Push or Pull, Hollow, Sculpt, Edit Mesh |
| **Tools** | Makers, Split for Printing, Cut in Two, Deform, Outline Maker, Mold Maker, Separate Loose Pieces, Print Estimate, Find Anything, Workplane, Ruler, Note, Measure, Cruise, Shape Workplane |
| **View** | Theme, Smart Guides, Section View, Overhang Map, zoom commands, Home View, Orthographic, panels |

## Ribbon

The ribbon holds the most-used commands in named groups. Hover over an icon to see what it does and its shortcut.

| Group | Tools |
| --- | --- |
| **File** | New, Open, Save, Import, Trace a Picture, Export |
| **History** | Undo, Redo |
| **Clipboard** | Copy, Paste, Duplicate, Delete |
| **Visibility** | Lock, Hide, Show All, Section View |
| **Combine** | Bundle, Union, and Intersect groups, Ungroup |
| **Pattern** | Mirror, Pattern |
| **Split & Shape** | Split for Printing, Cut in Two, Deform, Separate Loose Pieces, Outline Maker, Mold Maker |
| **Edges & Walls** | Chamfer, Fillet, Hollow, Face |
| **Mesh** | Sculpt, Edit Mesh |
| **Arrange** | Align, Drop to Workplane, Lay Flat, Center on Workplane, Auto-Arrange, Distribute, Make Same Size |
| **Make** | Makers: threads, gears, boxes, hinges, and the rest |
| **Print** | Print in Slicer, Overhang Map, Print Estimate |

Buttons with a small arrow in their corner open a list to choose from.

## Right-click menu

Right-click in the view for a menu that suits what's under the pointer. Right-clicking a shape selects it first, unless it's already part of the selection.

- **On a shape:** copy, duplicate, and delete; make it a solid or a hole; group or ungroup; open a sketch or scribble to draw in, or go inside a group; and submenus to arrange it, modify it, or split and shape it. Then lock, hide, zoom to it, set the workplane on it, export it, send it to the slicer, or estimate its print.
- **On a reference image:** the same, without the modeling tools, and with **Pin in Place**.
- **On something locked:** unlock it, copy it, hide it, or zoom to it.
- **On empty space:** paste, select all, show all, undo and redo, fit the view, auto-arrange, and the print estimate.

## Property bar

The bar under the ribbon shows and sets the selection's exact position, size, and rotation.

- **X, Y, Z:** where the selection is
- **W, L, H:** its width, length, and height
- **The dots:** which point of the selection X, Y, and Z refer to. That point stays put when you type a new size.
- **Rotate and About X, Y, Z:** turn the selection by the angle shown
- **Keep proportions:** typing one size changes the others to match
- **Snap:** the step that dragging and the arrow keys move by

## Tool strip

The strip beside the view holds Select, then the helpers described in [Moving and Arranging](Moving-and-Arranging): Workplane, Shape Workplane, Ruler, Notes, Measure, and Cruise. Below those are the view commands: Fit the Whole Design, Zoom to Selection, Zoom In, Zoom Out, Home View, and the switch between perspective and orthographic.

## Side panels

The rail at the far right switches the panels.

| Button | Panel |
| --- | --- |
| **Shape** | The selected shape's color, whether it's a solid or a hole, and its properties. Modify tools show their settings here too. |
| **History** | Every step of the design. Click one to jump to it. See [Files and History](Files-and-History). |
| **Params** | Named values that drive shapes. See [Parameters and Variants](Parameters-and-Variants). |
| **Library** | The shapes you can add. See [Shapes and the Library](Shapes-and-the-Library). |
| **Settings** | See [Settings](Settings). |

## Status bar

The bar along the bottom shows where the pointer is on the workplane, what just happened, and the selection's size. The **mm** and **in** buttons switch the design's units at any time.
