# Milestone 4: Bresenham's Line Drawing Algorithm

## Why not slope + round?

The naive approach — compute `y = y0 + slope * (x - x0)` at each x step —
breaks on steep lines. For a line from `(0,0)` to `(1,100)`, stepping x by 1
only draws 1 pixel instead of 100. You'd need to switch to stepping y for
steep lines, creating special cases for every direction.

Bresenham solves all directions with one loop, no floats, no special cases.

## Key variables

```c
int dx  = abs(x1 - x0);     // total x extent
int dy  = abs(y1 - y0);     // total y extent
int sx  = (x0 < x1) ? 1 : -1;  // step direction in x (+1 or -1)
int sy  = (y0 < y1) ? 1 : -1;  // step direction in y (+1 or -1)
int err = dx - dy;              // error accumulator
```

`sx` and `sy` handle all 8 directions without special cases — they're the
direction to move, not the magnitude.

`err = dx - dy` signals the line's orientation:
- Large positive → mostly horizontal → mostly step x
- Large negative → mostly vertical → mostly step y

## The loop

```c
while (1) {
    draw_pixel(x0, y0, color);
    if (x0 == x1 && y0 == y1) break;
    int e2 = 2 * err;
    if (e2 > -dy) { err -= dy; x0 += sx; }  // step x
    if (e2 <  dx) { err += dx; y0 += sy; }  // step y
}
```

The two `if` statements are independent — both can fire in the same iteration.
This happens when `e2` is between `-dy` and `dx`: diagonal lines where x and
y both need to advance. That's the case where the algorithm naturally handles
45-degree lines without any special logic.

## The mental model

`err` tracks the accumulated "debt" between the ideal continuous line and the
pixel grid. When it tips one way, a step in that axis is owed. The doubling
(`e2 = 2 * err`) is an integer trick to avoid dividing by 2 in the threshold
comparisons.

## BMP row-order fix (discovered during this milestone)

The starter code wrote `framebuffer.height` as a positive value in the BMP
info header, causing the image to appear upside-down (rectangle in bottom-left
instead of top-left). Fix: negate height in `info_header[8..11]`:

```c
int h = -framebuffer.height;
info_header[8]  = (unsigned char)(h);
info_header[9]  = (unsigned char)(h >> 8);
info_header[10] = (unsigned char)(h >> 16);
info_header[11] = (unsigned char)(h >> 24);
```

Standard BMP is bottom-up; negative height tells viewers to read top-down.
