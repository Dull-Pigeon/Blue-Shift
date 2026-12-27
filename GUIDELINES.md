# Blue Shift design guidelines

[Overview](README.md) · [Motion](MOTION.md) · [Tokens](tokens.json) · [Color](#color-system) · [Type](#typography) · [Layout](#layout-and-spacing) · [Interaction](#components-and-interaction) · [Evidence](#images-and-technical-presentation) · [Cross-media use](#cross-media-application)

Blue Shift gives technical work two reading distances. Across a page, a condensed title, an italic counterpoint and a large image establish the subject. Up close, the reader can follow a label to a parameter, compare two results or inspect a connection in a graph. The composition has to work at both distances.

| Status | How to use it |
| --- | --- |
| **Established** | Apply the approved visual principle or shared color role across projects. |
| **Application-specific** | Use the recorded value or behavior to understand a particular surface. Check its fit before reusing it elsewhere. |
| **Proposed** | Test with real material in the intended medium. Approval is still pending. |

## Design principles

**Established**

- **Lead with the work.** Give the moving material, environment or technical question the strongest visual position. Keep the signature small. A project name, date or technology belongs where it helps identify the work.
- **Create tension through alignment.** Set a compact, heavy title against a more expansive italic line. Offset the second line to a deliberate edge, then align the explanation with the next image or column. Leave the resulting space open.
- **Change pace with the subject.** A dark field can hold a moving study. A mist field can open a landscape or mark a change of section. Return to a quiet reading surface for sustained explanation. Keep the alignment continuous across the change.
- **Keep the evidence legible.** Separate the claim, the image that supports it and any qualification needed to interpret it. Remove repeated metadata and production notes. Keep distinctions between a plan, a test and a completed result.
- **Give every mark a job.** A rule divides adjacent readings, a border contains evidence, a highlight identifies a change. Avoid decorative curves, arrows on every link, oversized signatures and repeated panels around ordinary prose.

### Implementation history and precedence

**Application-specific.** The [Portfolio redesign](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/commit/d8f70b055c03941875faa5ce62b90ca8d7d8a460) established the current web composition. A [later comparison revision](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/commit/bec75fbe681dc8010499791c6b3786f0df8aeb3d) tightened the presentation of paired evidence. Use the current rendering when a historical example differs.

The [Portfolio renderer](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Scripts/render.mjs) loads [base CSS](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/styles.css) first. It supplies the reset, body metrics, links, figures, controls and older root defaults. [Blue Shift CSS](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/home.css) defines the shared palette and type on `.portfolio-home`, `.kinetica-case`, `.confluence-case`, `.portfolio-journal` and `.portfolio-error`. These body values supersede inherited root values. [Kinetica](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/kinetica.css), [Confluence](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/confluence.css), [Notes](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/notes.css) and [About](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/about.css) styles follow where needed. Check selector specificity, inherited properties, the active media query and the nearest painted background.

The shared frame uses a 1520px maximum and Accent `#226BB8`. The [404 page](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/404.html) pairs Anton numerals with an offset Source Serif 4 italic message and a secondary return link on Paper. It uses the shared signature, navigation and footer. The footer reassigns two color variables locally and shows a single descriptor on wider screens.

## Color system

**Established.** The seven primitives below define the palette. The roles in [tokens.json](tokens.json) refer to these primitives by key. Select the role against the actual surface. A section can change surface while keeping the same text hierarchy.

| Primitive | sRGB | Portfolio variable | Role, pairing and limit |
| --- | --- | --- | --- |
| Paper | `#EDF2F5` | `--paper` | Main reading surface with Ink, Muted or Accent. Also the main light text on Ink. Its small difference from Panel cannot identify a control by itself. |
| Panel | `#E0EAF2` | `--panel` | Alternate field for a section, comparison or contextual header. Use Ink or Muted for small text. Avoid nesting indistinguishable pale surfaces. |
| Ink | `#11253F` | `--ink` | Primary type on light backgrounds and the inverse field behind media. Pair an Ink field with Paper, Panel or Sky. |
| Accent | `#226BB8` | `--accent` | Links, active navigation and selective emphasis on Paper. Check small text on Panel. Switch emphasis to Sky on Ink. |
| Sky | `#63B8E3` | `--sky` | Inverse highlights, labels and focus cues on Ink. Too faint for text or essential marks on the two light fields. |
| Muted | `#40576C` | `--muted` | Secondary prose, dates and captions on Paper or Panel. Low contrast on Ink. |
| Line | `#AFC2D0` | `--line` | Fine editorial rules and figure seams on light surfaces. Use a stronger cue for essential boundaries, focus or dimensions. |

### Contrast in context

Calculated from opaque sRGB colors using relative luminance and the ratio of lighter to darker luminance after adding 0.05 to each. Ratios below are rounded for display. Compare unrounded values with 4.5:1 for ordinary text, 3:1 for large text (18pt regular or 14pt bold and above), and 3:1 for visual cues required to identify controls, states or graphics. Decorative separators have a different purpose. [WCAG 2.2 text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) · [Non-text contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)

| Foreground | On Paper | On Panel | On Ink | Decision |
| --- | ---: | ---: | ---: | --- |
| Ink | 13.69:1 | 12.66:1 | — | Primary reading text on either light surface. |
| Muted | 6.66:1 | 6.16:1 | 2.06:1 | Secondary text on light surfaces only. |
| Accent | 4.82:1 | 4.46:1 | 2.84:1 | Ordinary text on Paper. Large text or essential marks on Panel. Avoid on Ink. |
| Sky | 1.96:1 | 1.81:1 | 6.98:1 | Use for emphasis on Ink. |
| Line | 1.63:1 | 1.50:1 | 8.42:1 | On light surfaces, keep it supplementary to grouping and labels. |
| Paper | — | 1.08:1 | 13.69:1 | Inverse reading text. |

**Portfolio only.** Accent on Panel measures 4.46:1, below the ordinary-text target. Use Accent Strong (`--accent-strong`, `#2166AF`, 4.80:1 on Panel) for the Confluence progress line, Kinetica material names, the Notes archive return link and the About authorship link. On Panel, the Kinetica contents bar also uses Accent Strong for the current chapter and for hover or keyboard focus on other chapters. This local value lives in `applicationSpecific.portfolio.color.accentStrong`. Keep the seven primitives unchanged.

Keep Accent on Paper and on large Panel headings such as About. The [AI authorship link](https://dull-pigeon.github.io/Technical-Art-Portfolio/about/authorship/) has no resting underline. On hover or `:focus-visible` its text changes to `#0C4862`. Keyboard focus also adds the Accent outline. Check overlaid text against the changing image behind it.

The [homepage actions](#portfolio-actions) use Ink on `#C5E5F6` for Kinetica (11.70:1) and Paper on Ink for Confluence (13.69:1). The footer uses `#B7E4FA` for links (11.39:1 on Ink), `#C5D5E5` for secondary text (10.31:1) and `#A7BBCD` for the central descriptor (7.82:1). Selection uses Ink on `#C4E5F1` (11.63:1). These are local treatments. The footer link and secondary values override `--accent` and `--muted` within the footer.

### Tool colors

**Application-specific.** The Project Confluence Building Configurator uses the same seven values. Map Ink by its text role and Panel by its blue section role. The tool calls these `--text` and `--blue-panel`. Its own `--panel` is a lighter working surface (`#F8FAFC`). Matching variable names alone would substitute the wrong color.

| Tool role | Treatment | Boundary |
| --- | --- | --- |
| Success, warning, error | Green `#086858`, amber `#8A4B08`, red `#B42E45` with a status label | Operational feedback. Check the actual tint beneath each message. |
| Current selection | A pale blue fill with a stronger edge, or an inverse mark for the active mode | Keep selection distinguishable from hover, focus and validity. |
| Functional categories | Use local keys and labels for the kinds of elements in a view | A category describes what an item is. A status describes what happened. Keep the two readings independent. |

The tool observations come from a read-only review of its stylesheet and documentation. The [published example](https://dull-pigeon.github.io/Technical-Art-Portfolio/notes/confluence-a-building-in-two-metre-bays/) shows the working view. No cross-project category palette has been established.

## Typography

**Established.** Set short focal statements in Anton Regular. Its native 400 face supplies the visual weight. Use Source Serif 4 for editorial hierarchy and its drawn italic for the signature, the masthead response and selected phrases. Use Inter for sustained explanation, captions and controls. Give technical values stable alignment. Let long titles wrap at the available width.

**Application-specific font resolution.** The Portfolio requests the following families, in order.

| Role | Fallback order | Typical use |
| --- | --- | --- |
| Display | `"Portfolio Condensed", Impact, Haettenschweiler, "Arial Narrow Bold", "Roboto Condensed", system-ui, sans-serif` | MAKING, Kinetica and the Confluence case title |
| Serif | `"Source Serif 4", Georgia, "Times New Roman", serif` | Section and article headings, italic accents, About text |
| Body | `Inter, "Segoe UI", "Helvetica Neue", Arial, sans-serif` | Paragraphs, navigation, dates, captions, controls |
| Technical label | `Inter, "Segoe UI", "Helvetica Neue", Arial, sans-serif` | Short metadata labels, material names, Credits and category labels |
| Monospace | `"Courier New", monospace` | Code, commands and other text that requires fixed-width characters |

`Portfolio Condensed` is the CSS alias for the self-hosted Anton file. The Portfolio disables synthesis on display titles. Source Serif 4 and Inter use separate upright and italic variable files covering 400–700. Use their native italic outlines without added skew. Font files load relative to the stylesheets with `font-display: swap`. The system families in the table provide fallbacks while files load or when a glyph is missing.

The files below are the Latin WOFF2 subsets supplied by Google Fonts. Keep each SIL Open Font License with its family. When adding text outside this coverage, inspect the rendered glyphs and supply any needed licensed subsets.

| Family and source | Hosted files | License |
| --- | --- | --- |
| [Anton](https://fonts.google.com/specimen/Anton) | [Regular](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/Assets/Fonts/anton-normal.woff2) | [Anton OFL](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/Assets/Fonts/anton-OFL.txt) |
| [Source Serif 4](https://fonts.google.com/specimen/Source+Serif+4) | [Upright](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/Assets/Fonts/sourceserif4-normal.woff2) · [Italic](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/Assets/Fonts/sourceserif4-italic.woff2) | [Source Serif 4 OFL](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/Assets/Fonts/sourceserif4-OFL.txt) |
| [Inter](https://fonts.google.com/specimen/Inter) | [Upright](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/Assets/Fonts/inter-normal.woff2) · [Italic](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/Assets/Fonts/inter-italic.woff2) · [U+2260 for the Kinetica inequality sign](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/Assets/Fonts/inter-not-equal.woff2) | [Inter OFL](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/Assets/Fonts/inter-OFL.txt) |

**Portfolio calibration.** Inter uses `size-adjust: 96%` on each face to keep the reading measure close to the earlier Segoe UI layout. Keep nominal sizes and line heights in the styles below. Do not apply this correction twice. Source Serif 4 uses weight 450 for headings and 400 for regular prose and the main italic accents. Check the actual faces, including the inequality sign, in a browser after replacing any files.

| Portfolio role | Size | Weight / line height | Tracking and use |
| --- | --- | --- | --- |
| Masthead lead | `clamp(3.5rem, 10.8vw, 10.2rem)` | 400 / 0.94 | Normal tracking, uppercase |
| Masthead response | `clamp(2.5rem, 5.5vw, 5.3rem)` | 400 / 1.15 | −0.05em, italic serif |
| Kinetica case title | `clamp(4rem, 11vw, 10.5rem)` | 400 / 0.98 | Normal tracking, uppercase. The italic subtitle uses −0.035em. |
| Home section heading | `clamp(2.15rem, 3.8vw, 3.6rem)` | 450 / 1.12 | −0.05em, serif. Archive title overrides size with `clamp(2.35rem, 4.7vw, 4.5rem)`. |
| Article title | `clamp(1.95rem, 3.55vw, 3.55rem)` | 450 / 1.1 | −0.045em, balanced wrapping |
| Article section | `clamp(1.55rem, 2.35vw, 2.2rem)` | 450 / 1.15 | −0.035em, balanced wrapping |
| Body and article prose | 16px base, 1.0625rem article | 400 / 1.65 and 1.72 respectively | Normal base tracking, −0.01em for article paragraphs. Article prose becomes 1rem at 650px and below. |
| Figure caption | 0.8125rem base, 0.875rem in Notes | 400 / 1.6 and 1.5 respectively | Sans serif. Keep the label close to the visual. |
| Date | 0.9rem | 400 / 1.65 by default | Keep tabular dates on one line with −0.03em tracking. |
| Short technical label | 12px | 600 / 1.65 by default | Use Inter with 1px tracking for Role, Engine, Tools, Project, material names, Credits and similar short labels. Preserve existing capitalization. |
| Process step number | 12px | 600 / existing line height | Use Inter with `tabular-nums` to align the digits. |

Category labels such as **Motion & collision**, **Impact solver** and **Shader Graph** follow the short technical label rule. In Kinetica, metadata terms, micro labels and step numbers share 1px tracking and tabular figures. Keep their respective line heights of 1.65, 1.8 and 1.25.

Homepage Notes titles use the body family, archive entry titles use serif, and the month label uses the body family at 600 with 0.07em tracking. Keep that distinction when matching the site. The Configurator uses a compact 13px/1.45 interface with tabular numbers and a Segoe UI, Arial, sans-serif stack. Its density suits repeated values and short controls.

## Layout and spacing

**Established.** Establish a shared outer edge, then decide which element may cross the interior columns. Let the image occupy the larger span. Align its explanation with an edge or baseline visible in the image area. Keep related values close, separate changes of subject more generously and give a new chapter enough space to read as a new chapter.

**Application-specific web layout**

| Surface | Wide layout | Change as space narrows |
| --- | --- | --- |
| Shared frame | Centered header, main and footer with a 1520px maximum **including** inline padding. Each side uses `clamp(20px, 4.5vw, 72px)`. Section colors extend beyond this frame. | Padding is 64.8px per side at 1440px and 20px at 375px. Let navigation wrap when needed. |
| Homepage | Twelve equal tracks with `clamp(12px, 1.6vw, 24px)` gaps. The lead begins on track 1, italic phrase on 3 and introduction on 9. | At 850px and below the introduction moves under the headline. At 650px and below the two headline sizes use the compact expressions in the tokens. |
| Kinetica homepage preview | The vertical title occupies two tracks and the moving image occupies ten. The description and action align below the image. | At 650px and below, stack the full-width cover, horizontal title, copy and action. |
| Confluence homepage preview | A right-aligned italic title spans the grid above nine tracks of imagery and three tracks of copy. Each copy track has a 4.25rem minimum. | Keep this split at 768px. Below 768px, stack the full-width cover, left-aligned title, copy and action. |
| Kinetica case | The opening and comparison layouts pair a narrow explanation with wide media, reversing the media side for the weapon comparison. Most chapters use `clamp(44px, 5.5vw, 84px)` block padding. Many paragraphs are capped at 69ch. | Media stacks at 900px and below. The contents bar wraps and stops sticking at 650px. |
| Confluence case | The Anton title and right-aligned Source Serif 4 italic subtitle in Accent share a baseline across two six-track spans. Below, the Building 01 sunset view occupies eight tracks and the introduction four. | At 1100px and below use seven tracks for the image and five for copy. At 900px and below stack the image above the copy. The title and subtitle keep their separate spans until they stack at 650px and below. |
| Development Notes | Month, date and entry form a reading path. Articles put contents beside the text. Previous and Next share equal columns with the target dates. | At 850px and below month groups stack and the contents rail disappears. At 650px and below dates stack with titles and neighboring articles stack in reading order. |

The homepage introduction uses a 35ch measure on wide screens. About uses up to 54ch of serif prose. Disclosed Kinetica paragraphs can use their entire available width. These choices respond to the content. The project grid, section padding and breakpoints belong to the website. There is no universal spacing increment or slide grid implied by these values.

## Components and interaction

**Established.** Give the main action a clear place in the reading sequence. Identify secondary destinations in words. Distinguish persistent selection from temporary hover, keep keyboard focus visible and preserve the meaning of each action when motion is disabled.

**Application-specific web behavior** follows the [interaction grammar](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/README.md#visual-interaction-grammar).

- **Secondary links.** Use 1rem at 600. Blue links on light fields change to `#0C4862` on hover or keyboard focus. Linked titles keep their own typography. The top Notes link leads to the homepage list. Its heading opens the archive.
- **Focus and selection.** Links and summaries normally have a 3px solid focus outline with 6px offset. Use the local inset or contrasting outline on media and dark fields. The 2px image highlight accompanies keyboard focus. Keep focus visible even where hover only changes text color. Text selection, the active page and a selected object in an editor are separate states.
- **Surfaces and rules.** Use a continuous section field for a change of subject and a 1px rule for adjacent entries. The footer places Contact opposite a GitHub mark and label in a 1px Panel outline with an 8px radius. Below its rule, the signature and Back to top flank an independently centered descriptor, hidden at 560px and below. The badge radius belongs to this component.
- **Technical disclosures.** Use a descriptive native summary, a plus or minus marker and a focusable, named scrolling region for wide evidence. Enter and Space operate the summary. Keep the result and its interpretation accessible outside optional implementation detail.
- **Video.** Keep the central Showcase play affordance separate from the local video controls. The [local player](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/home-preview.mjs) uses a 44px circular button at the lower right, outside the homepage project link. Local clips are muted and can start at 50% visibility. Pause offscreen and in a hidden tab. Honor manual pause, keep the poster after blocked playback and wait for deliberate play under reduced motion. The [Showcase](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/external-video.mjs) loads on activation.

**Application-specific web motion.** The [homepage sequence](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/home-motion.mjs) and its CSS use a 500ms entrance from 12px below, with delays of 0, 80 and 160ms. Sections reveal their text groups once over 420ms from 8px below. Both use `cubic-bezier(.22, .65, .28, 1)`. Link text and background colors transition over 180ms with ease-out, except in the case study contents bars. Keep the media, its controls and section edges stationary. The reading order survives with scripting off. Reduced motion skips the entrances and reveals.

**Application-specific tool behavior.** Persistent modes and selected items can use a filled surface, edge and icon. Compact controls and tabular values leave space for the working view. Keep controls grouped by task and retain feedback for keyboard operation. A tool's selection fill is too strong for the Portfolio's ordinary navigation.

### Portfolio actions

Reserve filled buttons for “Explore case study” and primary PDF downloads. Use a square profile, a 0.875rem label at 600 and 13px vertical by 20px horizontal padding. Keep the native `download` attribute on PDFs and present related destinations as text links.

| Placement | Text and resting fill | Hover fill | Active fill | Focus-visible outline |
| --- | --- | --- | --- | --- |
| Kinetica on the homepage Ink field | Ink on `#C5E5F6` | White | Panel | Sky |
| Confluence on the homepage Panel field | Paper on Ink | Accent Strong | `#0C4862` | Accent Strong |

Keep the text color through all states. Keyboard focus alone leaves the fill unchanged and adds a 3px solid outline with a 6px offset. The Kinetica PDF action retains the light fill sequence with the standard Accent outline on Paper.

### Portfolio navigation

The header and both case studies use the same [navigation markup](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Scripts/render.mjs). On Paper, show the current link in Accent at 700 without an underline. Other links use Ink at 600. Reserve the bold width with a hidden 700-weight copy of the label in the same grid cell. Keep one accessible link name and prevent neighboring links from shifting.

Hover and `:focus-visible` turn other links Accent and darken the current link to `#0C4862`. Retain a 3px Accent keyboard outline with a 6px offset in the header and zero offset in the contents bars. Links are at least 44px high. Header links are also at least 44px wide.

**Main navigation.** The homepage tracks Work, Notes, About and Contact with `aria-current="location"`, starting with Work. Follow the last section to reach the viewport midpoint, even under reduced motion. At the bottom, honor a visible requested destination or default to Contact. Child pages mark their parent with `aria-current="true"`. Both case studies belong to Work, the archive and articles to Notes, and the authorship statement to About. The 404 page has no current item.

**Case study sections.** Give the chapter navigation its own “Case study sections” label and use native fragment links. The [reading position tracker](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/case-contents.mjs) updates the chapter independently of the header. Preserve keyboard focus and native history navigation.

- **Reading position.** Set `aria-current="location"` on at most one chapter. Use the last chapter or linked subsection whose top has reached the scroll padding, allowing 1px for rounding. At the page bottom use the final boundary. Include linked subsections such as [Wall Kit](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/confluence/#wall-kit). Clear the selection before the first chapter and in unlisted sections such as [Reflection](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/confluence/#reflection).
- **Surface.** Confluence keeps a Paper bar. Kinetica uses Panel only while [Comparisons](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/kinetica/#comparisons) lies under the sticky bar’s midpoint. Elsewhere it uses Paper. On Panel use Accent Strong for the current item and for other links on hover or keyboard focus. The current link still darkens to `#0C4862` on hover or keyboard focus. Update chapter colors immediately.
- **Anchors.** From 651px, Confluence uses a sticky bar and Kinetica enables sticking with JavaScript. Set top scroll padding to the measured sticky height plus 8px. Remeasure on resize and when the bar or content changes size. With a non-sticky bar, use the default 32px padding. At 650px and below the links wrap or form a grid in normal flow.
- **Direct jumps.** Land immediately without scrolling through intervening chapters. Recheck the initial fragment after fonts load unless restoring a history entry. Refresh the current item on scroll, page display, fragment changes and history navigation. Keep links operable without scripting and tracking independent of motion preferences.

## Images and technical presentation

**Established**

1. Start with the clearest view of the result. A single image can establish scale, show a detail or explain an assembly. If two images say the same thing, keep the clearer one.
2. Pair views when a reader can identify a specific difference. Match camera, subject scale and crop where the evidence allows. State what changed and what stayed fixed. Name any other differences that affect interpretation.
3. Preserve the evidence. Keep units, signs, precision, parameter boundaries, versions, node connections and runtime state legible. Do not recolor a render, redraw a graph or replace a measured value for a cleaner composition. Keep annotations clear of the source information.
4. Let a thin frame absorb the change from a light page to a dark editor capture. Keep the caption inside the frame, separated by a rule. Explain the observation in the caption and describe the visible evidence in the alternative text.
5. Review public captures at native resolution and at delivery size. Remove sensitive information according to the [media privacy rules](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/AGENTS.md#screenshot-and-media-privacy). Hold an image if protecting privacy would change its technical meaning.

**Application-specific.** Portfolio covers and local video frames use full 16:9 sources. Technical illustrations retain their native proportions. Fit ordinary views, constrain tall diagrams and allow horizontal inspection only for a designated wide figure. Keep neighboring text within the page width. For a comparison under one caption, use two equal-size sources touching across one 1px Line seam. At 850px and below, the same seam runs horizontally between stacked views. Separately captioned figures retain their own frames. See the [Notes media formats](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/README.md#development-notes).

## Cross-media application

| Medium | Status | Carry the identity into the task |
| --- | --- | --- |
| Portfolio websites | Application-specific | Use the masthead to establish voice, uninterrupted media to show the result and a calmer measure for explanation. Check the stacked order as well as the desktop spread. |
| Development tools | Application-specific | The Building Configurator uses short labels, aligned numbers and distinct working surfaces. Let the selected object and its parameters remain visible together. |
| Technical diagrams | Proposed | Start with the system boundary and one reading direction. Draw essential paths in Ink on Paper. Use Accent to trace one relationship and an explicit key to distinguish line meanings. Keep dimension labels beside their witness lines with units. |
| Technical documentation and PDF | Proposed | Use the serif hierarchy for sections, sans serif for procedures and aligned values for settings. Keep figures with their captions across page breaks. Check at final print size and in grayscale. |
| Presentation slides | Proposed | Put a short claim on one edge and the evidence on the other. Move the detailed graph to its own slide when it becomes illegible from the back of the room. |
| Technical demonstrations and motion graphics | Established | Carry the visual hierarchy through time. [Choose a treatment](MOTION.md#choose-a-treatment) for the subject, change of view or comparison. |
| Building System T1 video | Application-specific | [Match + Wave and Spiral E](MOTION.md#selected-references) demonstrate spatial continuity, caption timing and assembly pacing. |
| New motion treatments | Proposed | Test [experimental variants](MOTION.md#experiments) in the intended medium before adoption. |

### From composition to motion

On a page, a shared edge aligns an image with its explanation. Across a cut, a recognizable outline lets the viewer find the same part again. The Ink field and Sky contour in [Wave](MOTION.md#wave) give the caption a stable reading position as the image changes. Its curve identifies the lower third and separates the layers.

Use [MOTION.md](MOTION.md) for video components, annotations and review. The [web interaction timings](#components-and-interaction) describe browser behavior only.

## Usage examples

| Reference | Preserve | Common misuse |
| --- | --- | --- |
| [Portfolio opening](https://dull-pigeon.github.io/Technical-Art-Portfolio/) | The offset italic phrase completes MAKING. The small signature leaves room for the work. | Enlarging the signature to fill the open space or repeating the discipline above each project. |
| [Confluence case opening](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/confluence/) | The masthead shortens Project Confluence to CONFLUENCE alongside “Designing a City That Adapts”. Keep the full project name in the page title. | Extending this display choice to project names elsewhere. |
| [Kinetica architecture](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/Assets/Kinetica/architecture.svg) and [case study](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/kinetica/) | Solid and dashed paths retain distinct meanings. The caption explains them. | Unifying all strokes for visual consistency or cropping a subscriber off the diagram. |
| [Corner modules and dimensions](https://dull-pigeon.github.io/Technical-Art-Portfolio/notes/confluence-corner-modules-and-building-dimensions/) | Two and three columns are compared at a fixed 200 cm module width. The settings remain visible. | Rescaling the buildings independently or cutting off the setting that explains the change. |
| [A building in two-metre bays](https://dull-pigeon.github.io/Technical-Art-Portfolio/notes/confluence-a-building-in-two-metre-bays/) | One plan identifies the selected corner. Matched views show the effect of the balcony edit. | Pairing unrelated plan and perspective views as if they were before and after. |
