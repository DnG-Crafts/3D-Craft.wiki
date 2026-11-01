# Sculpting and Mesh Editing

Both tools live in the **Mesh** group of the ribbon, and use the same Apply and Cancel flow as the other [Modify Tools](Modify-Tools). Each has its own **Undo** and **Redo** in the panel for changes made inside the tool.

## Sculpt

Drag on the shape to push and pull its surface. **Ctrl** goes the other way, and **Shift** smooths.

![The Sculpt tool on a vase](images/sculpt.png)

| Brush | What it does |
| --- | --- |
| **Draw** | Raises or lowers the surface |
| **Inflate** | Swells the surface outward |
| **Smooth** | Evens out bumps |
| **Flatten** | Levels the surface |
| **Pinch** | Draws the surface together |
| **Grab** | Drags part of the surface along with the pointer |

| Setting | What it does |
| --- | --- |
| **Size** | How wide the brush is |
| **Strength** | How strongly it works |
| **Go the other way** | Reverses the brush without holding Ctrl |
| **Mirror across X** | Does the same on the other side |
| **Add detail under the brush** | Adds faces where you work, so that small shapes hold their detail |

The panel shows how many faces the shape has, and warns you if it has gaps that would stop it printing or grouping well.

## Edit Mesh

Works directly on the triangles of a shape. Choose what to select with **Vertex**, **Edge**, **Triangle**, or **Face**, where a face is a flat area made of many triangles. Click to select, and hold Shift to add. Drag to move what's selected.

| Command | What it does |
| --- | --- |
| **All / None** | Selects everything or nothing |
| **Move** | Moves the selection by an exact distance |
| **Move Outward** | Moves the selection along its surface direction |
| **Extrude Faces** | Pulls selected faces out, and builds walls behind them |
| **Delete Faces** | Removes selected faces |
| **Fill Holes** | Closes gaps in the surface |
| **Merge** | Joins selected points |
| **Subdivide** | Splits the selected faces into smaller ones, or all of them if none are selected |
| **Smooth** | Evens out what's selected, or all of it |
| **Flip** | Turns faces inside out, which fixes faces that point the wrong way |
| **Simplify** | Reduces the number of faces, keeping the share you choose |
