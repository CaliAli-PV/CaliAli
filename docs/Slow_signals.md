# Slow signals <a id="slow"></a>

CaliAli is made to extract **calcium transients**: the fast rise and slow decay
that follow a burst of spikes. Activity that changes slowly, such as a baseline
that rises and falls over tens of seconds, is removed on purpose.

If slow activity is what you want to study, run
[extract_slow_traces()](Functions_doc/extract_slow_traces.md#extract_slow_traces)
after the extraction:

```matlab
slow = extract_slow_traces(neuron);   % neuron: the output of CaliAli_cnmfe
plot(slow.dff(1, :))                  % first neuron, as dF/F0
```

It works only for neurons that **also show calcium transients**; see
[below](#needs-transients).

<figure markdown="span">
  ![One simulated neuron: the extraction removes its slow cycle, extract_slow_traces keeps it](files/slow_problem.png)
  <figcaption><b>One simulated neuron with a slow cycle.</b> Top: what the neuron did. Middle: the extraction keeps the transients but removes the cycle. Bottom: <code>extract_slow_traces</code> keeps both. Coloured lines: the slow part of each trace. Dashed: the true cycle.</figcaption>
</figure>

---

## Why the extraction removes slow activity

CaliAli finds neurons with **constrained matrix factorization**: it splits the
video into the shape of each neuron and its activity over time, plus a
background. To tell neurons apart from noise and background, it uses
constraints. One of them is the **calcium dynamics**: a neuron's activity must
look like calcium transients.

Slow activity does not fit these constraints. It looks like background, so the
model puts it there. CaliAli also detrends the video before the extraction,
which helps it find neurons. Both remove slow activity.

## How extract_slow_traces gets it back

It works in two steps:

1. **Extract the transients as usual.** This gives an accurate **shape** for
   each neuron.
2. **Read the activity again with a relaxed model.** The shapes are now known,
   so the activity can be read with fewer constraints: **no background model,
   no calcium dynamics, and no detrending of the video.** For each frame, it
   simply measures how bright each neuron's shape is, and subtracts the slow
   changes of the tissue around it (see [Background](#ring)).

```mermaid
flowchart LR
    A["Video"] --> B["1. Extraction as usual<br/>(constraints, detrending)"]
    B --> C["Neuron shapes"]
    B --> D["Transients<br/>neuron.C"]
    C --> E["2. Relaxed model<br/>(no background, no calcium dynamics,<br/>no detrending)"]
    A --> E
    E --> F["Slow activity<br/>slow.traces"]
```

<a id="needs-transients"></a>
!!! danger "The neurons must also show fast transients"
    Step 1 finds neurons by their calcium transients. A neuron that only has
    slow activity, with no transients, is not found, so step 2 cannot read it.
    If your neurons show only slow activity, `extract_slow_traces` is not the
    right tool.

!!! tip "The neuron shapes must be accurate"
    Step 2 trusts the shapes from step 1. A shape that is wrong, or that covers
    two neurons, gives a wrong slow trace. Check the extraction first, delete or
    merge bad neurons, then run `extract_slow_traces`. It uses the neurons as
    they are in `neuron` when you call it.

---

## What you get

| Field | What it is |
|---|---|
| `slow.traces` | Neurons × frames. Each neuron's activity, slow changes included. |
| `slow.dff` | The same, as dF/F0: the change relative to the baseline. |
| `slow.F0` | The baseline of each neuron in each session. |
| `slow.match` | A quality check: see [Checking the result](#check). |

Row `k` is the same neuron as `neuron.C(k, :)`. Nothing in `neuron` is changed.

---

## Checking the result <a id="check"></a>

- **Look at `slow.match`.** It compares the fast part of these traces with the
  extraction's traces. Both come from the same neurons, so it should be high
  (0.83 in the test below). Below 0.3, CaliAli warns you.
- **Look at a few traces** next to the video.

!!! warning "Each session has its own baseline"
    The baseline `F0` is measured in each session separately. Slow changes
    **within** a session are kept. A change **between** sessions, such as a
    neuron that is brighter on day 3 than on day 1, is not: light, focus and
    indicator level also change between sessions, and cannot be told apart
    from it.

??? note "The videos were moved"
    `extract_slow_traces` reads the motion-corrected videos from where the
    alignment read them. If you moved them, give it the new paths:
    ```matlab
    opt = neuron.CaliAli_options;
    opt.inter_session_alignment.input_files = { ... };   % the new paths
    slow = extract_slow_traces(neuron, 'CaliAli_options', opt);
    ```

<a id="ring"></a>
??? note "Background: the ring around each neuron"
    In one-photon imaging, some light under a neuron comes from the tissue
    around it. If that light changes slowly, the change shows up in the
    neuron's slow trace. So, by default, `extract_slow_traces` subtracts the
    changes of a ring around each neuron; other neurons are left out of the
    ring. To read the neuron shapes alone, without the ring:

    ```matlab
    slow = extract_slow_traces(neuron, 'background', 'none');
    ```

    ![The neuron shapes, and the ring around one neuron](files/slow_ring.png)

    | Option | Default | What it does |
    |---|---|---|
    | `'ring_factor'` | `0.7` | How much of the ring's changes is subtracted. |
    | `'ring_radius'` | `[gSig, 5*gSig]` | Inner and outer distance of the ring from the neuron, in pixels. |

---

## How well it works

We tested it on a simulated recording of three sessions, where each neuron had
a slow cycle of 20 to 60 s on top of its transients.

<figure markdown="span">
  ![Share of the cycle kept, and match with the true cycle, over all neurons](files/slow_summary.png)
  <figcaption><b>46 neurons.</b> Each dot is one neuron; the line and number are the median. Left: how much of the slow cycle is kept (100% = all of it). Right: how well its shape matches the true cycle (1 = perfect).</figcaption>
</figure>

For most neurons, `extract_slow_traces` kept most of the slow cycle (82% for
the median neuron), while the extraction's own traces kept almost none (1%).

??? example "Four example neurons"
    ![Slow part of four neurons](files/slow_neurons.png)
    The best neuron (top left), then the neurons at the upper quartile, the
    median and the lower quartile. Dashed: the true cycle. Purple:
    `extract_slow_traces`. Orange: the extraction's trace.

!!! warning "Strong vignetting makes it worse"
    This simulated recording has no camera effects. The one that matters most is
    **vignetting**, the dimming toward the edges of the field. It is fixed to
    the lens, so after motion correction it moves across the neurons with every
    movement, and changes their brightness slowly. On a simulation with strong
    vignetting, `extract_slow_traces` kept about a third of the slow cycle.
    Most recordings have milder vignetting. On your own data, check
    `slow.match` and look at the traces.

??? question "Why not change the extraction settings instead?"
    You can keep some slow activity in the extraction itself, but it finds
    neurons worse:

    - A longer `detrend` (5 × `detrend` seconds longer than the slowest event),
      with `postprocess_traces = false`: about half of the slow cycle is kept.
    - `detrend = 0` with `neuron_enhance = false`: up to 84% is kept, but far
      fewer neurons are found correctly.

    `extract_slow_traces` keeps more, and keeps the neurons of a normal
    extraction.
