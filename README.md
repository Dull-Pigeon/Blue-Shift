# Blue Shift

Blue Shift is Lin Wenqi's personal design system for technical art presentations and development tools. This repository is the sole source of the guidelines and design tokens.

[Visual reference](Reference/README.md) · [Design a new page](GUIDELINES.md#designing-a-new-page) · [Guidelines](GUIDELINES.md) · [Motion](MOTION.md) · [Tokens](tokens.json)

[![Blue Shift. An offset italic line leads into a drawing of seven arches. The fourth arch is picked out in blue.](Reference/overview.png)](Reference/README.md)

The Technical Art Portfolio introduced the contrast between an emphatic condensed title and an offset italic serif phrase. The same composition gives the author a small signature and the work a large, uninterrupted field. Cool paper, mist-blue sections, deep navy and thin rules carry that hierarchy into long articles. In Project Confluence’s Building Configurator, the same colors help distinguish the drawing, the controls and the current selection.

The reference typefaces are **Anton** for display, **Source Serif 4** for editorial headings and italics, and **Inter** for reading and controls. The Portfolio serves its own WOFF2 files. See [Typography](GUIDELINES.md#typography) for the font sources, licenses, fallback order and web-specific adjustments.

## Start here

Follow the fourth arch through the [visual reference](Reference/README.md) to see the type hierarchy, color pairings and the difference between a fair comparison and a misleading one. For the responsive version, open [Reference/index.html](Reference/index.html) locally. The screenshots preserve the type offline.

| Question | Reference |
| --- | --- |
| What should lead, how should it read, and what can change? | The [guidelines](GUIDELINES.md) cover visual decisions, measured contrast, examples and adaptations. |
| How should a control respond? | [Interaction grammar](GUIDELINES.md#interaction-grammar) distinguishes a destination from a selected view. [Web motion](GUIDELINES.md#web-motion) records the Portfolio timings. |
| How should a viewer follow a change? | The [motion guidelines](MOTION.md) cover Wave lower thirds, flat color transitions, Match, direct cuts and review at playback speed. |
| Which values can I reuse? | The [token file](tokens.json) records the palette, semantic roles and application-specific parameters in plain JSON. |
| What does the website actually render? | [Shared templates](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Scripts/render.mjs), [base styles](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/styles.css), [Blue Shift styles](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/home.css), [Kinetica](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/kinetica.css), [Confluence](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/confluence.css), [Notes](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/notes.css) and [About](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/about.css) define the cascade. |

## Scope

**Applied today** — The Technical Art Portfolio shares one web implementation across the homepage, the [Kinetica](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/kinetica/) and [Confluence](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/confluence/) case studies, Development Notes, authorship statement and 404 page. The Project Confluence Building Configurator adapts the identity to a dense editing workspace.

**Motion design** — Project Confluence’s [Building System T1 Showcase](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/confluence/#showcase) demonstrates two applications of Blue Shift motion design. [Match + Wave](MOTION.md#wave-timing) helps viewers trace a balcony from the facade to the plan. In [Orbiting Assembly](MOTION.md#orbiting-assembly), the camera follows individual units into place before revealing the whole building.

**Proposed extensions** — Technical diagram systems, presentation slides, technical documentation and additional development tools still need review in their intended medium. The [web proposals](GUIDELINES.md#proposed-web-treatments) and [motion experiments](MOTION.md#experiments) have separate review criteria.

The identity governs the presentation around the work. The game world's art direction, architecture, environmental palette and fictional brands belong to their respective projects. A warm render or a multicolored graph can sit intact on a Blue Shift page.

The Portfolio owns its templates, styles, fonts, media and build. The Building Configurator owns its editor layout, controls, plan view and selection feedback. Both applications work offline with their own resources.

## Adopt it

1. Identify the main task and the evidence it needs. Use the [page decisions](GUIDELINES.md#designing-a-new-page) to choose a hierarchy before borrowing a layout.
2. Read the relevant section of the guidelines. **Established** principles apply across projects. **Application-specific** examples describe an implementation in context. **Proposed** treatments are experiments to test in the target medium.
3. For tooling, read a local copy of [tokens.json](tokens.json) or retrieve the [raw JSON](https://raw.githubusercontent.com/Dull-Pigeon/Blue-Shift/main/tokens.json) during setup. Keep runtime styles local. Parse the tokens with a standard JSON reader. Resolve each `established.color.roles` value by key in `established.color.primitives`. For example, `textPrimary` resolves to `ink`, then `#11253F`. Start with `established.typefaces` for the family names. The Portfolio's `typography.families` and `typography.webFonts` map the same roles to CSS stacks and local files. Resolve the recorded font paths from the [Portfolio Dist directory](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/tree/main/Dist). Preserve CSS units and responsive expressions when implementing for the web.
4. Map the roles to local styles. Choose the relevant example under `applicationSpecific` for the Portfolio, Building Configurator or Building System T1. Keep browser animation separate from [video timing](MOTION.md#wave-timing). The Portfolio and Configurator maintain their own styles independently of the JSON reference.
5. Review real content at the intended size. Check the widest label, a long title, the smallest annotation and the busiest image. Test the fallback typeface, contrast, keyboard use and reduced motion where applicable.

## Maintain it

Update the guidelines and tokens together when an approved identity decision changes. Record the role, scope, evidence and any exceptions. Promote a local adjustment only after reviewing its use across projects. Keep project-specific mappings with the project and link back here for the full specification. Use Git history to trace revisions.

Follow the [maintenance rules](AGENTS.md) when editing this repository. Check the rendered result in the destination project for missing fonts, conflicting styles and unintended changes to the visual hierarchy.

## Origin and licensing

Blue Shift began in the [Technical Art Portfolio](https://github.com/Dull-Pigeon/Technical-Art-Portfolio). The first four commits here preserve the design files from the [initial specification](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/tree/8ee6c1634901dac3d83f471d66508280a3bd7928/Design/BlueShift) through the [last revision before migration](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/tree/419257e902e0c5c936a79622a0a4db70936632b9/Design/BlueShift). Relative links in those snapshots refer to the original Portfolio tree.

The [font licenses](GUIDELINES.md#typography) apply to their respective families. This repository grants no additional rights to the design system, linked projects or media.
