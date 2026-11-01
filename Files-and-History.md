# Files and History

## File formats

| | Formats |
| --- | --- |
| Design files | `.3dcraft` |
| Import | STL, 3MF, OBJ, SVG |
| Export | STL, 3MF, OBJ, GLB, SVG |

### Importing

**File > Import** asks what units the file was made in (millimeters, centimeters, inches, or meters) and lets you scale it. An SVG can be filled in three ways: **Silhouette**, **Outer Line**, or **Inner Line**, with a line width for the last two.

Importing a 3MF brings in the geometry but not the colors.

### Exporting

**File > Export** saves everything in the design or only the selected shapes. Exporting to 3MF keeps colors.

### Design files

A `.3dcraft` file holds the shapes, groups, imported meshes, pictures, notes, ruler, workplane, parameters, variants, settings, and undo history. The design takes its name from the file, and stays untitled until you save it.

## History

The **History** panel lists every step of the design. Click any step to jump to it. Steps ahead of the one you're on are shown in italics, and can still be redone until you make a new change.

![The History panel](images/history.png)

### History is saved with the design

Saving keeps the undo history in the file. When you reopen the design, the list is the same, and undo and redo carry on from where you left off. That includes steps you'd undone but not redone.

Good to know:

- History holds the last **200 steps**.
- Each file keeps up to about **200 MB** of history. Past that, the oldest steps are dropped. They aren't announced when this happens.
- Moving or recoloring a big imported shape adds very little, because its mesh is stored once. Steps that change the mesh itself, such as sculpting, store a full copy, so a long sculpting session on a large mesh is what's most likely to reach the limit.
- A reopened file starts outside any group you were editing.
- If a file's history is damaged, the design still opens without it.

## Crash recovery

While you have unsaved changes, 3D Craft keeps a copy about once a minute. If it doesn't close properly, it offers that copy the next time it starts, with **Restore** and **Discard**. A restored design has its history too, and it counts as unsaved until you save it.

## Recent files

**File > Open Recent** lists the designs you've opened, with **Clear List** at the bottom.
