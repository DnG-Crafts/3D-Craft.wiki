# Parameters and Variants

Parameters let you drive a design from named values, so that changing one number updates every shape that uses it. Open them with **Params** on the right.

## Adding a parameter

Click **Add Parameter**, then give it a name and a value. A value can be a number or an expression that uses other parameters:

| Name | Value |
| --- | --- |
| `width` | `40` |
| `wall` | `2` |
| `inner` | `width - wall * 2` |

The panel shows the result beside each one, or **error** if it can't be worked out. Hover over the word to see why. Lengths are in the design's units, and they convert when you switch units.

## Writing expressions

| | |
| --- | --- |
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `^`, and parentheses |
| Constants | `pi` |
| One number | `sqrt`, `abs`, `sin`, `cos`, `tan`, `round`, `floor`, `ceil` |
| Several numbers | `min`, `max`, `pow(a, b)`, `clamp(value, low, high)` |

Angles for `sin`, `cos`, and `tan` are in degrees.

## Driving a shape

Select one shape, and the panel lists what can be driven: **Width**, **Length**, **Height**, **X**, **Y**, **Z**, and the shape's own properties. Type a parameter name or expression into a row, such as `width * 2`. Rows you leave alone say "not driven".

## Variants

A variant is a saved set of values. Type a name and click **Save Variant** to keep the current values, then pick one from the **Variant** list to switch the whole design to it. It's a handy way to keep small, medium, and large versions of one part.

## What parameters can't drive

A fillet, shell, or sculpt turns a shape into a plain mesh, which no longer has these properties. Do your parameter-driven sizing first. See [Limitations](Limitations).
