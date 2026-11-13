# Solids, Holes, and Groups

Most parts in 3D Craft are built by adding solids and cutting holes.

## Solids and holes

Any shape can be either one. Select it, then click **Solid** or **Hole** in the Shape panel, or press **S** or **H**. A hole does nothing until it's grouped with a solid.

Where a hole touches a solid or reaches into it, that part of the solid is shaded dark. That shows whether a hole will cut before you group them: a hole that sits just short of a solid leaves it unshaded.

The Library also has a ready-made Box Hole, Cylinder Hole, and Sphere Hole at the start of Basic Shapes.

## Groups

Select two or more shapes and choose a group type.

| Group | Shortcut | What it does |
| --- | --- | --- |
| **Union** | Ctrl+G | Solids merge into one, and holes cut them. |
| **Bundle** | Ctrl+B | The shapes stay separate and move together. |
| **Intersect** | Ctrl+I | Only the space all the solids share remains, and holes cut it. |

**Ctrl+Shift+G** ungroups them again.

A combined group takes one color. Turn on **Multicolor** in the group's colors to keep each shape's own.

## Editing inside a group

Groups stay editable. **Double-click** a group to go inside it and change its shapes, and the rest of the design fades while you work. Click **Done**, double-click empty space, or press Esc to come back out.

If a group can't be worked out, the Shape panel says why, and its shapes keep showing so that you can fix them.

## Separating pieces

**Separate Loose Pieces** turns a mesh with parts that don't touch into one shape per part. Importing an STL with several bodies is a common reason to use it.
