# Non-rigid motion correction <a id="non-rigid"></a>

Rigid correction moves the **whole frame** by one shift. That fixes most
motion, but brain tissue also **bends**: one part of the field of view can move
differently from another, for example with breathing, heartbeat or pressure
from the lens. Non-rigid correction fixes that by giving **each part of the
frame its own shift**.

It is **off by default**. Turn it on in your parameter file
(`CaliAli_demo_parameters.m`, see
[Recommended Parameter Workflow](Parameters.md#parameter-workflow)):

```matlab
params.do_non_rigid = true;    % off by default
params.non_rigid_levels = 1;   % 1 = one 3×3 grid; 2 adds a 4×4 grid, 3 adds a 5×5 grid, and so on
```

!!! tip "Do you need it?"
    Look at the motion-corrected video in
    [view_Ca_video()](Functions_doc/view_Ca_video.md#view_Ca_video). If the
    whole image is still, rigid correction is enough. Turn non-rigid correction
    on only if **some parts** of the image still move while others stay fixed.

---

## How it works

Non-rigid correction runs **after** rigid correction, so the whole-frame
motion is already gone. What is left is the bending.

1. **Split the frame into patches.** The frame is divided into a grid, for
   example 3×3 patches.
2. **Find a shift for each patch.** In each frame, each patch is compared with
   a reference image made from the session's frames, and gets the shift that
   matches it best. To have
   enough image to compare, a patch also reads a margin around its own edges
   (dashed box in the figure below).
3. **Blend the shifts.** For each frame, the patch shifts are joined into a
   smooth shift map, so there are no steps at the patch borders, and the frame
   is moved by that map.

Two details make this reliable:

- **The patches are compared on fine texture.** Before matching, slow changes
  in brightness are removed from the image (`non_rigid_highpass_sigma`, 6
  pixels). Fine texture gives a sharp match even where there are no blood
  vessels in a patch.
- **A patch cannot move far from the whole frame.** At each level, the shift of
  a patch may differ from the shift of the whole frame by at most about 1/40 of
  the patch size, and at least 1 pixel (1 pixel on the test recording below).
  Bending in the brain is small, so a larger difference is almost always a
  wrong match.

## The pyramid: levels <a id="levels"></a>

Small patches can follow small, local bends, but each one holds less image, so
its shift is less certain. Large patches give certain shifts, but can only
follow broad bends.

CaliAli gets both by working **from coarse to fine**. Each **level** uses a
finer grid and corrects only **what the level before it left**. This set of
grids, from coarse to fine, is called a **pyramid**:

```mermaid
flowchart LR
    A["After rigid<br/>correction"] --> B["Level 1<br/>3×3 patches<br/>broad bends"]
    B --> C["Level 2<br/>4×4 patches<br/>smaller bends"]
    C --> D["Level 3<br/>5×5 patches<br/>finer bends"]
    D --> E["Corrected<br/>video"]
```

`non_rigid_levels` sets how many levels run: `1` runs only the 3×3 grid, `2`
runs 3×3 then 4×4, and so on. Before each level, the reference image is made
again from the video as corrected so far. Each level also crops the edges a little
(see [Choosing non_rigid_levels](#choose)), so the frame gets smaller from one
level to the next.

The patch size is the frame size divided by the number of patches. If that
leaves a last row or column under 16 pixels, it is joined to the one next to
it, so a small frame can get one patch fewer than asked for. This happens only
on small frames, such as the test recording below.

<figure markdown="span">
  ![The grid of each level drawn on one session](files/nr_grids.png)
  <figcaption><b>The grid at each level, on one simulated session.</b> Sizes are height × width; the frame gets smaller after each level. Blue: the patch borders. Solid orange: one patch. Dashed orange: the larger area that patch uses to find its shift. At level 3, the last row would be only 13 pixels high, so it is joined to the row above (4×5 patches). The image is the session's mean image after slow brightness changes are removed, as the patches see it.</figcaption>
</figure>

### Why not use a fine grid at once?

On its own, a finer grid is no better than 3×3 (panel b of the figure below).
A fine patch has to find the **whole** bend with little image to go on. In the
pyramid, the coarse levels remove most of the bend first, so the fine level has
only a small remainder left to find. A 6×6 grid alone left 0.75 pixels of
motion; 4 levels that end with the same 6×6 grid left 0.62 pixels.

---

## How well it works <a id="results"></a>

We tested it on a simulated recording of three sessions whose tissue bends
during each session. For each setting, we measured how much **local motion**
was still in the corrected video: for each frame, how far each part of the
image is still displaced from the session's mean image, leaving out any
displacement that stays the same in every frame. The result is the average
over frames and positions, in pixels.

<figure markdown="span">
  ![Local motion left after rigid correction only, after 1 to 4 levels, and after one grid on its own](files/nr_levels.png)
  <figcaption><b>Local motion left in the corrected video</b> (lower is better). Bars: the mean of 3 sessions; dots: each session. <b>a</b>: rigid correction only, then 1 to 4 levels. <b>b</b>: one grid used on its own, without the coarser levels. 3×3 on its own is the same as 1 level. On these small frames, the 5×5 level ran as 4×5 and the 6×6 grid as 5×6 (see above).</figcaption>
</figure>

| `non_rigid_levels` | Grids | Local motion left (pixels) | Reduction compared with rigid only | Frame size, height × width (pixels, mean of 3 sessions) |
|---|---|---|---|---|
| rigid only | none | 1.00 | | 78 × 121 |
| **1** (default when turned on) | 3×3 | 0.78 | 22 % | 75 × 117 |
| 2 | 3×3, 4×4 | 0.68 | 31 % | 72 × 115 |
| 3 | 3×3, 4×4, 5×5 | 0.64 | 36 % | 70 × 112 |
| 4 | 3×3 to 6×6 | 0.62 | 38 % | 68 × 110 |

This measurement also counts some noise, so it does not reach 0 even for a
perfectly corrected video. The real reduction of the bending is therefore
somewhat larger than these percentages. Use them to compare the settings.

---

## Choosing `non_rigid_levels` <a id="choose"></a>

- **Start with 1.** It gives more than half of what 4 levels give.
- **If parts of the image still move, try 2, then 3.** Each level adds about
  half of what the level before it added.
- **Going above 3 gains little.** Level 4 removed only 0.02 pixels more on the
  test recording.

Each level has a cost:

- **A smaller field of view.** Moving each part of the frame leaves gaps at the
  edges, and they are cropped. Each level crops about 1 to 2 pixels from each
  side (see the frame sizes in the table).
- **More time.** Each level is one more pass over the whole video.

!!! warning "Check the result"
    Compare the result with the rigid-only video in
    [view_Ca_video()](Functions_doc/view_Ca_video.md#view_Ca_video). Keep
    non-rigid correction only if the local motion is visibly smaller and the
    image is not warped.

??? note "Other settings"
    | Parameter | Default | What it does |
    |---|---|---|
    | `do_non_rigid` | `false` | Turns non-rigid correction on. |
    | `non_rigid_levels` | `1` | Number of levels: 1 = 3×3; each extra level adds a finer grid (4×4, 5×5, …). |
    | `non_rigid_highpass_sigma` | `6` | Size, in pixels, of the slow brightness changes removed before patches are matched. Keep the default. |

    The patch size, the margin each patch compares and how far a patch may move
    are set from the frame size at each level. They cannot be set by hand.

!!! note "Changed in 1.5.0"
    Non-rigid correction now uses NoRMCorre, a widely used motion-correction
    method for calcium imaging. Older scripts that set
    `non_rigid_pyramid`, `non_rigid_options` or `non_rigid_batch_size` still
    run, but those settings are ignored.
