# Blue Shift visual reference

[Type](#type) · [Color](#color) · [Composition](#composition) · [Controls](#controls) · [Common mistakes](#common-mistakes) · [Design decisions](../GUIDELINES.md#designing-a-new-page)

Start with the fourth arch. Find it again in plan, then compare the gaps. This drawing study illustrates the [established principles](../GUIDELINES.md#design-principles). Its measurements, page layout and drawing conventions are examples only.

![A condensed Blue Shift title and offset italic line introduce seven arches on Ink. A leader identifies the fourth arch in blue.](overview.png)

[Phone view of the opening](mobile.png) · [Phone view of the comparison](mobile-figures.png)

## Type

Read the display word from a distance, then move closer for the measurement. Anton provides the strongest silhouette. Source Serif 4 changes the pace within a long heading. Inter carries the explanation and the label. Let the available width determine where the title wraps.

![Anton display, a naturally wrapped Source Serif 4 heading with drawn italic, then Inter prose and a tracked technical label.](type.png)

## Color

For ordinary text, Accent passes on Paper at 4.82:1 and falls short on Panel at 4.46:1. The Portfolio uses Accent Strong on Panel at 4.80:1. This exception stays local. [Check the complete contrast table](../GUIDELINES.md#contrast-in-context).

![The seven color primitives above live text samples on Paper, Panel and Ink. The intentional failure is marked Fail.](color.png)

## Composition

On the dark field, one large view establishes the form. On the reading surface, two smaller views answer a specific question. The untouched space after the first row makes the difference measurable. On a [narrow screen](mobile-figures.png), preserve the left edge and scale when stacking the pair.

![Two plans share an origin, scale and caption. Seven 12 mm bands sit on 40 mm centers in A and 60 mm centers in B.](figures.png)

## Controls

The field name describes a value. A link moves the reader. A disclosure reveals the calculation in place. The outline identifies keyboard focus. In the opening above, the current link gains blue emphasis while its letters stay in place. Toggle the summary with Enter or Space. Its vertical stroke disappears while the horizontal one stays centered. These are separate states.

![An expanded disclosure with a visible focus outline, a text link and two Portfolio case study actions on contrasting surfaces.](controls.png)

## Common mistakes

A heading and an instruction need different emphasis. A comparison needs one scale. Enlarging the shorter row to fill its frame hides the difference and suggests a change in band width.

![Two paired examples compare title hierarchy with uniform emphasis and aligned plans with a misleading independent zoom.](review.png)

Use a thin seam to join related views. A card around each view would interrupt the shared baseline. A static label needs no hover, focus or click behavior. See [Interaction grammar](../GUIDELINES.md#interaction-grammar) for the role of each cue and [Web motion](../GUIDELINES.md#web-motion) for the Portfolio timings.

## Local preview and maintenance

Open [index.html](index.html) in a browser from the local checkout. Resize the page and use Tab, Enter and Space. The drawings are inline SVG. The case study buttons open the published Portfolio. The page requests four unmodified WOFF2 files from the [reviewed Portfolio revision](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/tree/a40554f2e112ef8c0e425b9f298a638d7e1663bf/Dist/Assets/Fonts). See [font sources and OFL notices](../GUIDELINES.md#typography). Without network access the browser may substitute fonts. Use the PNG captures here for the original letterforms.

Edit the HTML once. Capture the rendered sections after the fonts load, with browser zoom at 100% and a device scale factor of 1.5. Keep the same filenames and check the resulting images at reading size. The dimensions below reproduce these specimens only.

| Viewport in CSS pixels | Section and output |
| --- | --- |
| 1100 × 940 | Capture `#opening` as `overview.png`. Capture `#type`, `#color`, `#figures`, `#controls` and `#review` by section name. Open the disclosure with the keyboard and leave focus on its summary for the controls view. Wait for the marker and text to settle. Check that the current link keeps its position on both opening captures. |
| 390 × 840 | Capture `#opening` as `mobile.png` and `#figures` as `mobile-figures.png`. |

The PNGs preserve the exact type for Markdown readers without requiring web fonts or scripts. Keep the design rules in the [guidelines](../GUIDELINES.md) and the values in [tokens.json](../tokens.json).
