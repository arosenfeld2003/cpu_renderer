# CPU Software Renderer — Learning Spec

This is your roadmap for building a minimal software renderer in C, one mental
model at a time. Each milestone has a learning objective, concepts explaining
the *why*, a `/learn` cue when a concept warrants deeper exploration, concrete
implementation tasks, and verification steps.

Work milestones in order. Understand before you code.

---

## Repository Layout (target)

```
cpu_renderer/
├── main.c          # All implementation
├── output.bmp      # Generated at runtime — do not commit
└── SPEC.md         # This file
```

Build and run:

```sh
gcc -Wall -Wextra -pedantic -std=c99 main.c -o renderer
./renderer
open output.bmp     # macOS; use xdg-open on Linux
```

---

## Coordinate System

```
(0,0)
  ┌────────────→ x  increases rightward
  │
  │
  ↓
  y  increases downward
```

Origin is top-left. Every function in this project uses this convention.

---

## Color Format

Colors are packed 32-bit integers: `0x00RRGGBB`

| Color  | Value        |
|--------|--------------|
| Black  | `0x00000000` |
| White  | `0x00FFFFFF` |
| Red    | `0x00FF0000` |
| Green  | `0x0000FF00` |
| Blue   | `0x000000FF` |
| Gray   | `0x00202020` |

The high byte is unused (no alpha in this project).

---

## Milestone 1 — Framebuffer Allocation and Black Screen

### Learning Objective

Understand what a framebuffer is and why a 2D image is stored as a 1D array.

### Concepts

**What is a framebuffer?**

A framebuffer is a contiguous block of memory holding the color of every pixel
in an image. For 800×600, that is 480,000 pixels. At 4 bytes each, the total
allocation is ~1.8 MB.

**Why a flat array, not `pixels[HEIGHT][WIDTH]`?**

Memory is linear — there are no rows or columns, only addresses. A flat
`uint32_t *pixels` allocation:
- Matches how hardware framebuffers work
- Can be written to a file in a single `fwrite` call
- Has no per-row pointer indirection

**The index formula:**

To address pixel `(x, y)` in a flat array of width `W`:

```
index = y * W + x
```

Intuition: skip `y` complete rows of `W` pixels, then move `x` into the
current row.

**The struct:**

```c
typedef struct {
    int width;
    int height;
    uint32_t *pixels;
} Framebuffer;
```

Passing dimensions alongside the pointer avoids hard-coded constants in
every function.

### /learn Cue

```
/learn memory layout of a 2D image as a flat C array; row-major order; why y*width+x gives the correct pixel index
```

### Implementation Tasks

The starter code (`main.c`) already implements this milestone. Study it:

1. Confirm `WIDTH 800` and `HEIGHT 600` are defined.
2. Read `main()` — it allocates `framebuffer.pixels` with `malloc` and checks
   for `NULL`.
3. Read `clear_screen(uint32_t color)` — it iterates every index from 0 to
   `width*height - 1` and assigns `color`.
4. The call `clear_screen(0x00000000)` sets all pixels black.

Your job here is not to write — it is to understand the index formula and
why `malloc` gets `WIDTH * HEIGHT * sizeof(uint32_t)` bytes.

### Verification

- Compile: `gcc -Wall -Wextra -pedantic -std=c99 main.c -o renderer`
- Run: `./renderer`
- `output.bmp` should be created (even without `draw_line` implemented, the
  other functions will run and write the file).

---

## Milestone 2 — Pixel Plotting

### Learning Objective

Understand `draw_pixel` as the sole gateway to the framebuffer and why bounds
checking belongs here, not in callers.

### Concepts

**Why bounds checking at the primitive level?**

Without checking, `draw_pixel(-1, 0, color)` computes index `-1 * WIDTH + 0 = -WIDTH`,
which is before the start of the allocation. Writing there is undefined behavior —
it can corrupt adjacent memory, crash the program, or silently produce wrong
pixels. Every higher-level primitive (`draw_rect`, `draw_line`) calls
`draw_pixel` rather than writing to `pixels` directly, so fixing bounds
checking in one place fixes it everywhere.

**The function:**

```c
void draw_pixel(int x, int y, uint32_t color)
{
    if (x < 0 || x >= framebuffer.width ||
        y < 0 || y >= framebuffer.height)
        return;  // silent no-op — callers don't need to pre-check
    framebuffer.pixels[y * framebuffer.width + x] = color;
}
```

This is the only line in the project that writes directly to `pixels` (other
than `clear_screen`, which initializes every pixel and never needs bounds
checks).

### /learn Cue

```
/learn undefined behavior in C from out-of-bounds array writes; why bounds checking belongs in the lowest-level primitive rather than in callers
```

### Implementation Tasks

The starter code already implements `draw_pixel`. Study it:

1. Trace what happens if `x = WIDTH` — which condition catches it?
2. Confirm the index formula matches Milestone 1 exactly.
3. Try deliberately passing an out-of-bounds value in a temporary `printf`
   test — the program must not crash.

To test random pixels temporarily, add to `main()`:

```c
for (int i = 0; i < 10000; i++) {
    draw_pixel(rand() % framebuffer.width,
               rand() % framebuffer.height,
               rand() & 0x00FFFFFF);
}
```

Remove this before your final commit.

### Verification

- Compile and run cleanly.
- Passing `x = -1` or `x = WIDTH` must not crash.

---

## Milestone 3 — Rectangle Rendering

### Learning Objective

Understand rasterization: converting a geometric description (corner + size)
into a set of discrete pixel writes.

### Concepts

**Rasterization:**

A filled rectangle with top-left `(x, y)`, width `w`, height `h` covers every
pixel `(px, py)` where:

```
x <= px < x + w
y <= py < y + h
```

This is a nested loop over a rectangular region — a direct translation of the
mathematical definition.

**Why call `draw_pixel` from `draw_rect`?**

`draw_rect` only knows about rectangle geometry. It does not know about the
bounds check or the index formula. Delegating to `draw_pixel` means:
- The bounds check handles any clipping automatically
- The implementation stays at one level of abstraction
- A bug in indexing is fixed in exactly one place

**Filled vs. outlined:**

A filled rectangle iterates all interior pixels. An outlined rectangle iterates
only the four edges (equivalently: four `draw_line` calls, once you have that).

### Implementation Tasks

The starter code already implements `draw_rect`. Study it:

```c
void draw_rect(int x, int y, int w, int h, uint32_t color)
{
    for (int py = y; py < y + h; py++)
        for (int px = x; px < x + w; px++)
            draw_pixel(px, py, color);
}
```

Trace the call `draw_rect(100, 100, 300, 200, 0x0000FF00)`:
- How many `draw_pixel` calls does it make? (300 × 200 = 60,000)
- What pixel gets drawn at the very first call? At the very last?
- What happens if `x + w` exceeds `framebuffer.width`? Who handles it?

### Verification

After Milestone 5 (BMP export), open `output.bmp` and confirm a green filled
rectangle at position (100, 100) with dimensions 300×200.

---

## Milestone 4 — Line Rendering with Bresenham's Algorithm

### Learning Objective

This is the core algorithmic milestone. Understand why naive floating-point
line drawing fails, and how Bresenham's algorithm solves it with integer
arithmetic only.

### Concepts

**The naive approach and why it breaks:**

Given slope `m = (y1 - y0) / (x1 - x0)`, iterate x and compute
`y = y0 + m * (x - x0)` at each step, rounding to nearest integer.

Problems:
1. For steep lines (`|dy| > |dx|`), consecutive x steps skip pixel rows —
   the line looks dotted.
2. Floating-point division introduces rounding inconsistencies.
3. It only works left-to-right; reversing requires special-casing.

**Bresenham's insight (1965):**

Track an integer *error term* that accumulates as you step along the major
axis (whichever of x or y changes faster). When the error exceeds a threshold,
step along the minor axis and correct the error. Result: perfectly rasterized
lines using only addition, subtraction, and comparisons — no floats, no
division.

**Key variables:**

| Variable | Meaning |
|----------|---------|
| `dx = abs(x1 - x0)` | Total extent in x |
| `dy = abs(y1 - y0)` | Total extent in y |
| `sx = (x0 < x1) ? 1 : -1` | Step direction in x |
| `sy = (y0 < y1) ? 1 : -1` | Step direction in y |
| `err = dx - dy` | Error accumulator |

At each step:
- Plot `(x0, y0)`
- Compute `e2 = 2 * err`
- If `e2 > -dy`: adjust x (step along x-axis, subtract `dy` from err)
- If `e2 < dx`: adjust y (step along y-axis, add `dx` to err)
- Stop when `(x0, y0) == (x1, y1)`

The sign variables `sx` and `sy` handle all eight octants (all directions)
without special cases.

### /learn Cue

```
/learn Bresenham's line drawing algorithm; why integer error accumulation avoids floating point; how sx and sy handle all eight octants without special cases
```

### Implementation Tasks

**This is the one function you must implement yourself.**

`draw_line` in `main.c` is currently an empty stub:

```c
void draw_line(int x0, int y0, int x1, int y1, uint32_t color)
{
    /* TODO: implement Bresenham — see SPEC.md Milestone 4 */
}
```

Using the variable definitions above, implement the algorithm:

1. Compute `dx`, `dy`, `sx`, `sy`, `err`.
2. Loop:
   - Call `draw_pixel(x0, y0, color)`
   - Break if `x0 == x1 && y0 == y1`
   - Compute `e2 = 2 * err`
   - Update x and err if the x condition is met
   - Update y and err if the y condition is met

Test these edge cases before generating the BMP — all must run without crashing:

```c
draw_line(50, 50, 200, 50, 0x00FF0000);   // horizontal
draw_line(50, 50, 50, 200, 0x00FF0000);   // vertical
draw_line(50, 50, 50, 50, 0x00FF0000);    // single point
draw_line(400, 300, 100, 100, 0x00FF0000); // right-to-left
```

### Verification

After BMP export, open `output.bmp`:
- The white diagonal line should be visually straight
- It should connect exactly from `(100, 100)` to `(400, 300)`
- No gaps or jagged steps that skip rows

---

## Milestone 5 — BMP Export

### Learning Objective

Write the framebuffer to a valid BMP file. Understand binary file structure,
little-endian byte order, and why BMP stores rows bottom-up by default.

### Concepts

**What is a binary file format?**

A BMP file is raw bytes with a precisely defined layout. A single wrong byte
causes image viewers to refuse the file or display garbage. Every field must
land at the exact byte offset the BMP specification requires.

**BMP file structure (54-byte header):**

```
Offset  Size  Field
------  ----  -----
 0      2     Signature: 'B', 'M'
 2      4     File size in bytes (little-endian)
 6      2     Reserved (0)
 8      2     Reserved (0)
10      4     Pixel data offset: 54

14      4     Info header size: 40
18      4     Image width (little-endian)
22      4     Image height — write NEGATIVE for top-down row order
26      2     Color planes: 1
28      2     Bits per pixel: 32
30      4     Compression: 0
34     20     Remaining fields: all zeros

54     ...    Pixel data (width × height × 4 bytes)
```

**Little-endian byte order:**

x86 stores multi-byte integers least-significant byte first. File size
1,921,078 (`0x001D5036`) is stored as bytes `0x36, 0x50, 0x1D, 0x00`.

The starter code writes each byte using bit shifts:

```c
file_header[2] = (unsigned char)(filesize);
file_header[3] = (unsigned char)(filesize >> 8);
file_header[4] = (unsigned char)(filesize >> 16);
file_header[5] = (unsigned char)(filesize >> 24);
```

**The negative-height trick:**

Standard BMP stores rows bottom-up (the file's first row is the image's
bottom row). To write top-down (framebuffer order), set the height field to
a *negative* value in the info header. If you write positive height, image
viewers will display your image upside-down.

**Why `fwrite` works in one call:**

Because `pixels` is a single contiguous allocation, all pixel data can be
written in one `fwrite`:

```c
fwrite(framebuffer.pixels, 4, framebuffer.width * framebuffer.height, f);
```

This is the payoff of the flat array decision from Milestone 1.

### /learn Cue

```
/learn BMP file format structure and headers; little-endian byte order in binary file I/O; why negative height in the info header gives top-down row order
```

### Implementation Tasks

The starter code already implements `write_bmp`. Study it against the byte
offset table above:

1. Verify the file header is 14 bytes: 2 (signature) + 4 (size) + 2 + 2 +
   4 (offset) = 14. Check.
2. Verify the info header is 40 bytes. Count the `info_header[40]` array.
3. Locate where `framebuffer.width` is written — which bytes (18–21)?
4. The starter code writes `framebuffer.height` as *positive*. If your output
   is upside-down, change this to write `-(framebuffer.height)` at bytes 22–25.
5. Confirm the pixel data offset in `file_header` is `54` (14 + 40).

### Verification

```sh
./renderer
ls -lh output.bmp        # should be ~1.8 MB
open output.bmp           # macOS Preview
```

Expected image:
- Dark gray background (800×600)
- Green filled rectangle at (100, 100), 300×200 pixels
- White diagonal line from (100, 100) to (400, 300)

If the image is upside-down: negate height in `info_header` bytes 8–11.
If the image is solid black or one color: check that `fwrite` of headers
totals exactly 54 bytes before pixel data.

---

## Final Goal Image

```
+--------------------------------------+
|                                      |
|      ███████████████                 |
|      █             █                 |
|      █      ╱      █                 |
|      █    ╱        █                 |
|      █  ╱          █                 |
|      ███████████████                 |
|                                      |
+--------------------------------------+
```

---

## Learning Checkpoint Summary

| Milestone | Key Concept | `/learn` Cue |
|-----------|-------------|--------------|
| 1 | Flat array layout, row-major indexing | `memory layout of a 2D image as a flat C array` |
| 2 | Bounds checking, UB in C | `undefined behavior from out-of-bounds array writes` |
| 3 | Rasterization as geometry→pixels | (revisit M1 concepts) |
| 4 | Bresenham's integer error algorithm | `Bresenham's line drawing algorithm` |
| 5 | BMP binary format, little-endian | `BMP file format structure and headers` |

---

## Allowed Libraries

```c
#include <stdint.h>   // uint32_t
#include <stdio.h>    // fopen, fwrite, fclose, fprintf, printf
#include <stdlib.h>   // malloc, free, rand, abs
#include <string.h>   // memset (if needed)
```

No OpenGL, Vulkan, SDL, or any graphics engine. Every pixel is placed by your code.
