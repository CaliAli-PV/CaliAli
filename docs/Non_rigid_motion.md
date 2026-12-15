# Non-rigid motion correction <a id="non-rigid"></a>

Rigid correction moves the whole frame by one shift. Non-rigid correction also
fixes tissue that **bends**, by giving each part of the frame its own shift.
It is off by default:

```matlab
params.do_non_rigid = true;
params.non_rigid_levels = 1;   % 1, 2 or 3; see below
```

Use it only if, after rigid correction, **some parts** of the image still move
while others stay fixed.

---

## How it works

The frame is split into a grid of **patches**. Each patch gets its own shift,
and the shifts are blended into a smooth map. This is done in **levels**, from
coarse to fine: each level uses a finer grid and corrects only what the level
before it left.

![The grid at each level](files/nr_grids.png)

`non_rigid_levels` sets how many levels run: 1 = 3×3; 2 = 3×3, then 4×4;
3 = 3×3, 4×4, then 5×5.

## How many levels? <a id="choose"></a>

<figure markdown="span">
  ![Local motion left for each setting](files/nr_levels.png)
  <figcaption>Local motion left on a simulated recording (lower is better). <b>a</b>: each level helps, about half as much as the one before. <b>b</b>: a fine grid used on its own is no better than 3×3; it helps only after the coarser levels.</figcaption>
</figure>

- **Start with 1.**
- **If parts of the image still move, try 2, then 3.** Above 3 gains little.
- Each level crops 1 to 2 pixels from each side and adds one more pass over the
  video.

!!! warning "Check the result"
    Compare with the rigid-only video in
    [view_Ca_video()](Functions_doc/view_Ca_video.md#view_Ca_video). Keep
    non-rigid correction only if the local motion is smaller and the image is
    not warped.
