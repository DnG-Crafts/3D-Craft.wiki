# Modify Tools

Modify tools all work the same way:

1. Select a shape and pick a tool from the ribbon or the **Modify** menu.
2. Its settings open in the side panel, and the shape shows the result as you change them.
3. Orbit and zoom whenever you like.
4. Click **Apply** to keep the result, or **Cancel** to leave the shape as it was.

The result is a plain mesh in one color. You can undo it, but you can't go back and change its size or properties afterward. If several shapes are selected, they're merged first.

![The Fillet tool's side panel and live preview](images/fillet.png)

## Fillet

Rounds edges. Click edges on the shape to pick them, or use a button to pick several at once: **All sharp edges**, **Top edges**, **Bottom edges**, **Vertical edges**, or **Horizontal edges**. **Clear** starts again.

| Setting | What it does |
| --- | --- |
| **Radius** | How round the edges are. The slider stops at the largest size that fits the edges you've picked. |
| **Sharp-edge threshold** | How sharp a corner must be to count as an edge |
| **A click also picks edges that continue smoothly** | Picks a whole rim with one click. Hold Shift to pick a single edge. |

## Chamfer

Bevels edges with a flat cut. It works just like Fillet, with a **Size** in place of the radius.

## Face: push or pull

Click a flat face, then drag it in or out to resize the part. An inset turns the move into a boss or pocket.

| Setting | What it does |
| --- | --- |
| **Direction** | Out adds material, and In cuts a pocket |
| **Depth** | How far the face moves |
| **Inset from the face's edge** | Leaves a border around the face, making a boss or pocket |
| **Corner radius** | Rounds the corners of the inset |

## Hollow

Hollows a part to an even wall. The walls grow inward, and the outside stays as it is.

| Setting | What it does |
| --- | --- |
| **Wall thickness** | How thick the walls are |
| **Open sides** | Any of top, bottom, front, back, left, and right. Several sides can be combined. |

## See also

- [Sculpting and Mesh Editing](Sculpting-and-Mesh-Editing) has the other two tools that use this panel.
- [Reshaping Tools](Reshaping-Tools) cuts parts up and makes new ones from them.
