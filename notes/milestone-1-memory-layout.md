# Milestone 1: Memory Layout of a 2D Image

## Starting mental model

An image looks like a 2D grid — like a spreadsheet. That's a useful way to
*reason* about pixels, but it's not how memory works.

## The key insight

RAM has no shape. It's a single long sequence of numbered addresses. A 2D
array like `uint32_t pixels[600][800]` gets flattened into a line by the
compiler. C uses **row-major order**: row 0 is stored first, then row 1, etc.

```
[row 0, px 0] [row 0, px 1] ... [row 0, px 799] [row 1, px 0] ...
```

## Deriving the index formula

To find pixel `(x=3, y=1)` in a 800-wide image:
- Row 0 occupies indices 0–799 (800 pixels)
- Row 1 starts at index 800
- Pixel 3 into row 1 is at index 800 + 3 = **803**

Generalized: for any pixel `(x, y)` in an image of width `W`:

```
index = y * W + x
```

- `y * W` — skip y complete rows
- `+ x` — move x positions into the current row

## Why the struct field, not the macro

```c
framebuffer.pixels[y * framebuffer.width + x] = color;
```

Using `framebuffer.width` instead of the `WIDTH` macro means `draw_pixel`
works for any framebuffer size. The function has no hardcoded assumptions
about dimensions.

## Why a flat array at all

- Memory is linear — there's no such thing as a 2D hardware arrangement
- A flat `uint32_t *pixels` can be written to a file in a single `fwrite`
- No per-row pointer indirection (unlike `uint32_t **pixels`)
- Matches how hardware framebuffers actually work
