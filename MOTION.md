# Blue Shift motion design

[Overview](README.md) · [Visual guidelines](GUIDELINES.md) · [Choose a treatment](#choose-a-treatment) · [Wave timing](#wave-timing) · [Orbiting Assembly](#orbiting-assembly) · [Regression checklist](#regression-checklist)

Follow one balcony from a facade to a plan. Can the viewer find it again, see which setting changed and recognize the result on the building? The first viewing at normal speed should answer all three questions.

## Motion principles

**Established.** Give each movement a purpose. It should establish a spatial relationship, direct attention, explain a change of state, distinguish a chapter or representation, or identify Blue Shift. Use flat shapes, clear layers and a steady reading position. A distinctive curve can carry the identity while the viewer studies the work.

Keep one visual priority at a time. Let the camera settle before a label enters or a control changes. When two views explain the same object, a single linked cue can lead the eye across both. Avoid the constant scanning, neon outlines and stacked effects of a science-fiction HUD, the spectacle of a game trailer and the stock sequences of a corporate presentation.

## Choose a treatment

**Established.** Decide what viewers need to recognize at the edit.

| Viewer question | Treatment | How to use it |
| --- | --- | --- |
| What am I looking at now? | [Wave](#wave) | Name the chapter, subject or view. Add a short explanation only where it helps. |
| Why has the picture changed? | [Flat color transition](#flat-color-transitions) | Mark a chapter or medium change, such as a diagram giving way to footage. |
| Where is the same part in this view? | [Match](#match) | Carry a recognizable shape and its surroundings across the change of view. |
| What changed between these two states? | [Direct cut](#direct-cut) | Hold the framing steady so the difference is immediately visible. |

Wave labels a view and Match connects views. Either can accompany a cut or a flat color transition. For example, match a balcony outline to its footprint, reveal the plan with a curved field, then introduce Wave once the eye has found the balcony. For a second edit in the same view, keep the label steady and cut directly between states.

### Wave

Anchor this dynamic lower third at the lower left by default. Place a translucent blue crest behind a dark Ink field and trace the curve with a fine Sky contour. Let both fields fade naturally to the right. Keep the layers distinguishable and size the coverage to the copy. The crest may drift slowly while the text stays completely still.

1. Raise and fade in the background first. Give the lettering its own delayed movement and fade.
2. Hold the lettering at its final position, scale and opacity for the full reading interval.
3. Reverse the entrance. The lettering leaves first and the background follows along its original path.

Adjust the anchor, width or local movement to clear controls, subtitles, safe margins and important geometry. Preserve the silhouette, layering, rightward fade and reversible sequence. A plain rectangle, static strip, pill or stock caption template loses that identity.

### Flat color transitions

Use a shape with visible area and a distinct edge. Start with the [Blue Shift palette](GUIDELINES.md#color-system). Blue and white fields can slide across one another or reveal the next view through a mask. A curved edge can echo Wave. Choose a direction that follows the spatial relationship between shots. Keep the foreground and background legible through any feathering or opacity change.

The field’s area, curvature, direction, timing and layer order carry the transition. Avoid neon sweeps, bloom, energy beams, particle trails, lens flares, decorative scans and multiple lines crossing the subject.

### Match

Before changing views, hold long enough to locate the subject. Match its silhouette, frame position, scale and orientation where possible. Keep a nearby landmark visible on both sides of the edit. If the relationship is still easy to miss, show it once with a brief cue. Hold the destination view for inspection.

Use this principle across camera shots, diagrams, plans, 3D previews and in-engine footage. When a flat field reveals a new representation, let its edge uncover the matched feature where viewers expect to find it.

### Direct cut

Cut directly for a locked-camera before and after, a continuous operation whose location is clear, or a comparison that needs an immediate reading. This also works within a chapter when its identity is already clear. Align the timing and keep comparison labels visible. Identify differences in framing or conditions that could affect the comparison. Retain a chapter transition where it still explains a change.

## Attention and cause

**Established.** Show the current state, identify the object, show the input or operation, reveal the result and allow time to inspect it. Fit camera movement, transitions and musical beats around that sequence. Avoid starting a camera move, caption, interface action, highlight and animated dimension together.

Use framing, a pause or contrast first. If a change is easy to miss, briefly dim its surroundings while preserving the subject's true color and material. Avoid repeated flashes, glowing outlines and idle pulses.

| Signal | What viewers should understand |
| --- | --- |
| Persistent selection | The application identifies the active object for as long as it remains selected. |
| Editorial emphasis | A temporary cue helps locate a detail. Let it recede after the viewer finds it. |
| Operation feedback | The software shows what it actually did. Preserve the response and its timing. |
| Warning or error | A real condition needs attention. Keep its label, severity and affected control visible. |

Never fabricate a feature, response or validation state in post-production. Preserve the [tool's own status colors](GUIDELINES.md#tool-colors).

## Type and technical annotations

**Established.** Use [Anton](GUIDELINES.md#typography) for a short, emphatic title, Source Serif 4 for editorial phrasing and its drawn italic for emphasis. Use Inter for technical captions, dimensions, parameters and interface annotations. Prefer upright Inter for ordinary technical Wave captions. Preserve the proportions of each face. Fit the copy by adjusting size, spacing or line breaks. Keep text free of drift, scaling and letter-by-letter animation while it is being read.

Anchor dimension endpoints to the actual geometry. Place the line and its value outside the measured space where possible so the structure remains visible. Use extension lines, leaders and clear direction marks. A dashed line can mark the original position and a short arrow can show the direction of change. Keep each value beside its unit and preserve precision and signs.

Check the composite on the brightest, darkest and busiest frames, then at phone size. Keep the text on the legible part of the field, clear of the fade. Check [contrast](GUIDELINES.md#contrast-in-context) against the actual background throughout the hold.

## Selected references

**Application-specific.** Project Confluence’s [Building System T1 Showcase](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/confluence/#showcase) is the first video application of Blue Shift. [Match + Wave](#wave-timing) connects two views of the same edit. [Orbiting Assembly](#orbiting-assembly) changes the camera’s pace as the building takes shape. The timings below describe these examples. Adapt them to the reading time and scale of each new sequence.

### Wave timing

In **Match + Wave**, the facade and plan share a balcony outline and neighboring bays. Match keeps the subject traceable while Wave names the change. The following values reproduce the lower third's timing and travel at **1920 × 1080, 60 fps**. The machine-readable values are in [tokens.json](tokens.json) under `applicationSpecific.buildingSystemT1.matchWave`. Portfolio [browser timings](GUIDELINES.md#components-and-interaction) apply only to the website.

| Action | Frames at 60 fps | Elapsed time |
| --- | ---: | ---: |
| Background rise and fade in | 36 | 0.60 s |
| Delay before lettering starts | 12 | 0.20 s |
| Lettering travel and fade in | 34 | ≈ 0.57 s |
| Complete entrance | 46 | ≈ 0.77 s |
| Complete exit | 46 | ≈ 0.77 s |

Count from zero. For a cue with inclusive first and last frames, use the distance to the nearer endpoint. Clamp each input before applying the quintic smootherstep curve **6t⁵ − 15t⁴ + 10t³**.

```text
d = min(frame - first, last - frame)
ease(t) = 6*t^5 - 15*t^4 + 10*t^3
background = ease(clamp(d / 36, 0, 1))
lettering  = ease(clamp((d - 12) / 34, 0, 1))
```

Use each progress value for its own opacity and travel. The background rises **86 px**. The lettering starts **18 px** left and **16 px** below its resting point. Multiply each starting offset by one minus its progress. Limit crest drift to **9 px** and keep it independent of the lettering.

The background settles at frame offset 36 and the lettering at 46. On exit the lettering starts to recede 46 frames before the end, the background follows 10 frames later and only the background remains for the final 12 frames. Reserve the interval between the two 46-frame movements for reading. Lengthen the cue or shorten the copy if that interval is too short.

At a new frame rate, preserve elapsed time. Multiply each original boundary by the target fps divided by 60 and round once at the end. Recompute intervals from those boundaries to avoid accumulating rounding errors. At 30 fps the lettering starts at offset 6, the background settles at 18 and the entrance ends at 23. At other resolutions, scale offsets with the composition and check visual weight and safe margins again.

### Orbiting Assembly

The **22.5 s, 1080p60** assembly study starts with an orbit following the units as they settle around the ground floor. As the first residential floor appears, ease toward a three-quarter view. Accelerate assembly on the upper floors while slowing the camera. Finish on a steady view of the whole building.

Each part travels a short distance into place. Temporary blue emphasis marks the assembly order, then clears to restore the normal appearance. Keep caption timing independent of the accelerating assembly. The study uses upright Inter at **62 px**, weight **510**, with about **3.2–4.1 s** of reading time per caption after the lettering settles.

## Experiments

**Proposed.** Use these ranges only for trials with real material. Choose production values after review.

| Treatment | Trial range |
| --- | --- |
| Ink overlay around the subject | 25%–35% opacity |
| Introduce focus | 0.25–0.4 s |
| Transfer focus | 0.35–0.55 s |
| Indicate a dimension change | 0.6–1 s |

Specific dimension animations, specialized animated diagrams, new transitions and caption variants, sound effects and music synchronization need separate review. A condensed title with one italic qualifier remains a title-card experiment. For a technical breakdown, try opening on the result, isolating the control and returning to the same view. Offer a legible still where a diagram needs longer inspection.

Each production decides its music, use of sound effects, running time and balance of technical explanation and art.

## Preserve the design

**Established.** Preserve the defining shapes, timing and visual hierarchy of each transition when reducing glow or secondary emphasis. Remove redundant decoration and stagger competing movements so the change of chapter remains clear.

Wave keeps its crest, layered fields and reversible sequence. Flat color transitions keep their area, curved or straight edges and direction of travel. Adjust scale and timing to suit the medium while preserving the order in which viewers see the subject, read the label and recognize the next view.

### Regression checklist

- [ ] Does Wave retain its crest, Ink field, fine Sky contour, rightward fade and independent entrance and exit?
- [ ] Do chapter transitions still have area, direction and depth order? Check for accidental cuts or a glowing line in place of a field.
- [ ] Can viewers follow the same object across each change of view?
- [ ] Does each highlight reveal something easy to miss without obscuring real software states?
- [ ] Is the text undistorted, unobstructed and still for long enough to read at phone size?
- [ ] Can viewers inspect the actual change without competing motion?
- [ ] On a first pass at normal speed, muted and without pausing, can viewers explain the main operation and its result?
