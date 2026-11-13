# Getting Started

This page takes you from a blank design to a part you can print: a plate with a hole through it.

## Run the app

3D Craft is built from source. You need [Rust](https://rustup.rs/) with support for the 2024 edition. From the project folder, run:

```bash
cargo run --release -p craft3d-app
```

The program is built to `target/release/3dcraft.exe`.

## Make a part

1. **Add a box.** In the **Library** panel on the right, drag **Box** onto the workplane, or click it.
2. **Make it a plate.** With the box selected, type a width, length, and height into the **W**, **L**, and **H** boxes above the view.
3. **Add a hole.** Drag **Cylinder Hole** from the Library onto the plate. Holes are shown with grey stripes.
4. **Select both.** Press Ctrl+A, or hold Shift and click each shape.
5. **Cut the hole.** Press Ctrl+G to make a union group. The solid stays, and the hole cuts through it.
6. **Save.** Press Ctrl+S. The design is saved as a `.3dcraft` file, with its whole undo history.
7. **Print.** Choose **File > Print in Slicer** to send it to your slicer, or **File > Export** to save an STL or 3MF.

The first time you use Print in Slicer, you may need to pick your slicer with **File > Choose Slicer**.

## Moving around the view

| Action | Control |
| --- | --- |
| Orbit | Right-drag |
| Pan | Middle-drag, or Shift + right-drag |
| Zoom | Scroll |
| Fit the view | F |

The cube in the top left corner of the view jumps to a standard view when you click one of its faces. You can orbit below the workplane too, and it turns see-through so that you can see the underside of your design.

## Finding things

Press **Ctrl+K** and type a few letters to find any command or shape. Other words work too, so "cog" finds the gear shapes and "slice" finds Cut in Two.

![Find Anything, searching for gear](images/find-anything.png)

## Where to go next

- [The Interface](The-Interface) explains the rest of the window.
- [Makers](Makers) builds threads, gears, and boxes from a few numbers.
- [Modify Tools](Modify-Tools) rounds edges and hollows parts.
