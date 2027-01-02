# Blue Shift design guidelines

[Overview](README.md) · [Visual reference](Reference/README.md) · [Page decisions](#designing-a-new-page) · [Motion](MOTION.md) · [Tokens](tokens.json) · [Color](#color-system) · [Type](#typography) · [Layout](#layout-and-spacing) · [Interaction](#components-and-interaction) · [Evidence](#images-and-technical-presentation) · [Cross-media use](#cross-media-application)

Blue Shift gives technical work two reading distances. Across a page, a condensed title, an italic counterpoint and a large image establish the subject. Up close, the reader can follow a label to a parameter, compare two results or inspect a connection in a graph. The composition has to work at both distances.

| Status | How to use it |
| --- | --- |
| **Established** | Apply the shared principle or role in projects that adopt Blue Shift. |
| **Application-specific** | Use the recorded value or behavior to understand a particular surface. Check its fit before reusing it elsewhere. |
| **Proposed** | Treat this as an experiment. Test it with real material in the intended medium before considering it for wider use. |

## Design principles

**Established**

- **Lead with the work.** Give the moving material, environment or technical question the strongest visual position. Keep the signature small. A project name, date or technology belongs where it helps identify the work.
- **Create tension through alignment.** Set a compact, heavy title against a more expansive italic line. Offset the second line to a deliberate edge, then align the explanation with the next image or column. Leave the resulting space open.
- **Change pace with the subject.** A dark field can hold a moving study. A mist field can open a landscape or mark a change of section. Return to a quiet reading surface for sustained explanation. Keep the alignment continuous across the change.
- **Keep the evidence legible.** Separate the claim, the image that supports it and any qualification needed to interpret it. Remove repeated metadata and production notes. Keep distinctions between a plan, a test and a completed result.
- **Give every mark a job.** A rule divides adjacent readings, a border contains evidence, a highlight identifies a change. Avoid decorative curves, arrows on every link, oversized signatures and repeated panels around ordinary prose.

### Designing a new page

Use these decisions to apply the established principles. The [drawing study](Reference/README.md) illustrates one answer.

1. **Name what readers must notice.** Write the question the page answers. If it asks where a part sits, lead with a view that includes its neighbors. If it asks how far it moved, lead with the matched pair.
2. **Choose the first reading.** Give the subject the strongest position. Use the italic line for a second thought. Read the title, caption and one label in isolation. If they compete, lower the emphasis of the supporting text before adding a container.
3. **Size the evidence first.** Find the smallest essential mark at delivery size. Enlarge the figure or put the explanation below it if the mark disappears. Set the text measure by reading a full paragraph. A reader should be able to find the next line and refer back to the figure without losing their place.
4. **Choose the rhythm.** Keep related steps on one surface with a thin seam. Change the field when the task changes, for example from watching an assembly to inspecting a plan. On a phone, keep each qualification beside its image and preserve the comparison order.
5. **Decide whether an action helps.** If two stills answer the question, show both. If implementation detail interrupts the main result, put it behind a named disclosure. Keep conclusions and caveats visible before interaction.
6. **Protect the observation.** Put expression in the type, framing and pace. Keep camera, crop, units and scale comparable. If framing must differ, identify each view and describe what can still be inferred.
7. **Review the scope.** Test the decision with a second, materially different task. Record what transfers, what breaks, keyboard behavior and small-screen evidence. Keep the solution application-specific until it proves useful across projects.

### Implementation history and precedence

**Application-specific.** The [Portfolio redesign](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/commit/d8f70b055c03941875faa5ce62b90ca8d7d8a460) established the current web composition. A [later comparison revision](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/commit/bec75fbe681dc8010499791c6b3786f0df8aeb3d) tightened the presentation of paired evidence. For earlier layout and typography measurements see the [reviewed implementation at a40554f](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/tree/a40554f2e112ef8c0e425b9f298a638d7e1663bf). For interaction, motion and control styling, the [published Portfolio at 306d007](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/tree/306d00738ddafe0215f75a9053004745167f3a41) takes precedence. The [Notes contents](#notes-contents) specification extends that baseline. Links to main and live pages are for navigation and may change. Check later revisions separately before adopting them.

Use `established` for shared values. Within `applicationSpecific.portfolio`, start with the shared role and check the page, surface, state and active media query for an override. For example, `typography.sectionHeading` covers the homepage Notes and About headings. The smaller `home.selectedWorkHeading` identifies the work section above the projects. A new project can share that hierarchy without using either size or the website grid.

The [Portfolio renderer](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Scripts/render.mjs) loads [base CSS](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/styles.css) first. It supplies the reset, body metrics, links, figures, controls and older root defaults. [Blue Shift CSS](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/home.css) defines the shared palette and type on `.portfolio-home`, `.kinetica-case`, `.confluence-case`, `.portfolio-journal` and `.portfolio-error`. These body values supersede inherited root values. [Kinetica](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/kinetica.css), [Confluence](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/confluence.css), [Notes](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/notes.css) and [About](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/about.css) styles follow where needed. Check selector specificity, inherited properties, the active media query and the nearest painted background.

The shared frame uses a 1520px maximum and Accent `#226BB8`. The [404 page](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/404.html) pairs Anton numerals with an offset Source Serif 4 italic message and a secondary return link on Paper. It uses the shared signature, navigation and footer. The footer reassigns two color variables locally and shows a single descriptor on wider screens.

## Color system

**Established.** The seven primitives below define the palette. The CSS names are Portfolio mappings. The roles in [tokens.json](tokens.json) refer to these primitives by key. Select the role against the actual surface. A section can change surface while keeping the same text hierarchy.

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

**Portfolio only.** Accent on Panel measures 4.46:1, below the ordinary-text target. Use Accent Strong (`--accent-strong`, `#2166AF`, 4.80:1 on Panel) for the Confluence progress line, the Notes archive return link and the About authorship link. On Panel, the Kinetica contents bar also uses Accent Strong for the current chapter and for hover or keyboard focus on other chapters. This local value lives in `applicationSpecific.portfolio.color.accentStrong`. Keep the seven primitives unchanged.

Use Accent for ordinary emphasis on Paper and for large headings such as About on Panel. On Ink use Sky for emphasis and Paper for sustained reading. Test the painted surface again when a bar or overlay moves. The [AI authorship link](https://dull-pigeon.github.io/Technical-Art-Portfolio/about/authorship/) has no resting underline. On hover or `:focus-visible` its text changes to `#0C4862`. Keyboard focus also adds the Accent outline. Check overlaid text against the changing image behind it.

The [homepage actions](#portfolio-actions) use Ink on `#C5E5F6` for Kinetica (11.70:1) and Paper on Ink for Confluence (13.69:1). The footer uses `#B7E4FA` for links (11.39:1 on Ink), `#C5D5E5` for secondary text (10.31:1) and `#A7BBCD` for the central descriptor (7.82:1). Selection uses Ink on `#C4E5F1` (11.63:1). These are local treatments. The footer link and secondary values override `--accent` and `--muted` within the footer.

### Tool colors

**Application-specific.** The Project Confluence Building Configurator uses the same seven values. Map Ink by its text role and Panel by its blue section role. The tool calls these `--text` and `--blue-panel`. Its own `--panel` is a lighter working surface (`#F8FAFC`). Matching variable names alone would substitute the wrong color.

| Tool role | Treatment | Boundary |
| --- | --- | --- |
| Success, warning, error | Green `#086858`, amber `#8A4B08`, red `#B42E45` with a status label | Operational feedback. Check the actual tint beneath each message. |
| Current selection | A pale blue fill with a stronger edge, or an inverse mark for the active mode | Keep selection distinguishable from hover, focus and validity. |
| Functional categories | Use local keys and labels for the kinds of elements in a view | A category describes what an item is. A status describes what happened. Keep the two readings independent. |

These examples reflect the Building Configurator’s stylesheet and documented interface behavior. The [published example](https://dull-pigeon.github.io/Technical-Art-Portfolio/notes/confluence-a-building-in-two-metre-bays/) shows the working view. Category colors are specific to the tool.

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

**Portfolio calibration.** Inter uses `size-adjust: 96%` on each face to keep the reading measure close to the earlier Segoe UI layout. Keep nominal sizes and line heights in the styles below. Do not apply this correction twice. Source Serif 4 generally uses 450 for headings and 400 for editorial prose and the main italic accents. The italic About heading inherits 450. Check the actual faces, including the inequality sign, in a browser after replacing any files.

| Portfolio role | Size | Weight / line height | Tracking and use |
| --- | --- | --- | --- |
| Masthead lead | `clamp(3.5rem, 10.8vw, 10.2rem)` | 400 / 0.94 | Normal tracking, uppercase |
| Masthead response | `clamp(2.5rem, 5.5vw, 5.3rem)` | 400 / 1.15 | −0.05em, italic serif |
| Kinetica case title | `clamp(4rem, 11vw, 10.5rem)` | 400 / 0.98 | Normal tracking, uppercase. The italic subtitle uses −0.035em. |
| Home section heading | `clamp(2.15rem, 3.8vw, 3.6rem)` | 450 / 1.12 | −0.05em, serif. Development Notes is a link. About is a static italic heading on Panel. |
| Selected Work | `clamp(1.2rem, 1.7vw, 1.6rem)` | 450 / 1.25 | −0.035em, Paper on Ink. This quieter heading leaves the project title dominant. |
| Kinetica chapter | `clamp(2.2rem, 4.4vw, 4.2rem)` | 450 / 1.05 | −0.055em. Emphasized words keep the heading weight. |
| Confluence case title | `min(8.9vw, 8.4rem)` | 400 / 0.98 | Anton. The Source Serif 4 italic response uses `min(3.55vw, 3.35rem)` at 400 / 1.1 with −0.04em tracking. |
| Confluence chapter | `clamp(2.15rem, 4vw, 3.95rem)` | 450 / 1.06 | −0.05em. The lead and ordinary third-level headings use `clamp(1.65rem, 2.5vw, 2.55rem)` at 450 / 1.13 with −0.035em tracking. |
| Notes archive title | `clamp(2.35rem, 4.7vw, 4.5rem)` | 450 / 1.12 | −0.05em, serif. Month labels use Inter. |
| Article title | `clamp(1.95rem, 3.55vw, 3.55rem)` | 450 / 1.1 | −0.045em, balanced wrapping |
| Article section | `clamp(1.55rem, 2.35vw, 2.2rem)` | 450 / 1.15 | −0.035em, balanced wrapping |
| Body and article prose | 16px base, 1.0625rem article | 400 / 1.65 and 1.72 respectively | Normal base tracking, −0.01em for article paragraphs. Article prose becomes 1rem at 650px and below. |
| Figure caption | 0.8125rem base, 0.875rem in both cases and Notes | 400 / 1.6 and 1.5 respectively | Sans serif. Keep the label close to the visual. |
| Date | 0.9rem | 400 / 1.65 by default | Keep tabular dates on one line with −0.03em tracking. |
| Kinetica short technical label | 12px | 600 / 1.65 by default | Use Inter with 1px tracking for Role, Engine, Tools, Project, material names, Credits and similar short labels. Preserve existing capitalization. |
| Kinetica process step number | 12px | 600 / existing line height | Use Inter with `tabular-nums` to align the digits. |

Category labels such as **Motion & collision**, **Impact solver** and **Shader Graph** follow the short technical label rule. In Kinetica, metadata terms, micro labels and step numbers share 1px tracking and tabular figures. Keep their respective line heights of 1.65, 1.8 and 1.25.

Homepage Notes entry titles use Inter at 500. Archive entry titles use Source Serif 4 at 450. Month labels use Inter at 600 with 0.07em tracking. A Notes article title with one project prefix and comma-separated phrases uses `clamp(1.8rem, 3.32vw, 3.14rem)` and wraps between phrases where possible. Keep complete words visible and let long titles wrap naturally.

**Building Configurator only.** The Configurator uses a compact 13px/1.45 interface with tabular numbers and a Segoe UI, Arial, sans-serif stack. Its density suits repeated values and short controls.

## Layout and spacing

**Established.** Establish a shared outer edge, then decide which element may cross the interior columns. Give the image the larger span when it carries the main observation. Align the explanation with an edge or baseline visible in the image area. A parameter editor may need that room for controls and a working view together. Keep related values close, separate changes of subject more generously and give a new chapter enough space to read as a new chapter.

**Application-specific web layout**

| Surface | Wide layout | Change as space narrows |
| --- | --- | --- |
| Shared frame | Centered header, main and footer with a 1520px maximum **including** inline padding. Each side uses `clamp(20px, 4.5vw, 72px)`. Section colors extend beyond this frame. | Padding is 64.8px per side at 1440px and 20px at 375px. Let navigation wrap when needed. |
| Homepage | Twelve equal tracks with `clamp(12px, 1.6vw, 24px)` gaps. The lead begins on track 1, italic phrase on 3 and introduction on 9. | At 850px and below the introduction moves under the headline. At 650px and below the two headline sizes use the compact expressions in the tokens. |
| Kinetica homepage preview | The vertical title occupies two tracks and the moving image occupies ten. The description and action align below the image. When viewport height limits the video, center the entire group within `calc(195svh + 3rem)`. Keep the section heading and rule at full frame width. | At 650px and below, stack the full-width cover, horizontal title, copy and action. |
| Confluence homepage preview | A right-aligned italic title spans the grid above nine tracks of imagery and three tracks of copy. Each copy track has a 4.25rem minimum. | Keep this split at 768px. Below 768px, stack the full-width cover, left-aligned title, copy and action. |
| Kinetica case | The opening and comparison layouts pair a narrow explanation with wide media, reversing the media side for the weapon comparison. Most chapters use `clamp(44px, 5.5vw, 84px)` block padding. Many paragraphs are capped at 69ch. | Media stacks at 900px and below. The contents bar wraps and stops sticking at 650px. |
| Confluence case | The Anton title and right-aligned Source Serif 4 italic subtitle in Accent share a baseline across two six-track spans. Below, the Building 01 sunset view occupies eight tracks and the introduction four. | At 1100px and below use seven tracks for the image and five for copy. At 900px and below stack the image above the copy. The title and subtitle keep their separate spans until they stack at 650px and below. |
| Development Notes | Month, date and entry form a reading path. Articles put contents beside the text. Previous and Next share equal columns with the target dates. | At 850px and below month groups stack and the contents rail disappears. At 650px and below dates stack with titles and neighboring articles stack in reading order. |

The homepage introduction uses a 35ch measure on wide screens. About uses up to 54ch of serif prose at `clamp(1.0625rem, 1.55vw, 1.375rem)` with 1.55 line height. At 850px and below its heading stacks above the text. The separate authorship page uses the article hierarchy and a 72ch summary limit. Its 1:2 section grid also stacks at 850px.

Disclosed Kinetica paragraphs can use their entire available width. These choices respond to the content. The project grid, section padding and breakpoints belong to the website. There is no universal spacing increment or slide grid implied by these values.

### Confluence case layout

**Application-specific.** Use the [Confluence stylesheet](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/a40554f2e112ef8c0e425b9f298a638d7e1663bf/Dist/confluence.css) with the case template. The corresponding tokens live under `applicationSpecific.portfolio.confluence`. These measures describe the case study only. Its homepage preview has a separate breakpoint.

- **Rhythm.** Chapter bands use `clamp(44px, 5.5vw, 84px)` of block padding. Use `clamp(24px, 4vw, 62px)` between related views and `clamp(17px, 2vw, 30px)` for a closer step inside a group. Body copy starts at 1.0625rem / 1.68 with a 68ch limit. The limit lifts at 900px and the base size becomes 1rem at 650px. Opening copy reaches 1rem at 1100px.
- **Media.** Standard views split five tracks of copy and seven of media. Reversed views put the seven first. Showcase pairs four tracks of explanation with eight of media on Ink. Wall Kit takes the same split on Panel and spans full rows at 1100px and below. At 900px and below the ordinary views follow source order in one column.
- **Comparison.** The Floor 03 comparison starts as a static pair and becomes a draggable reveal when scripting is available. The separate variant and result use an 8:15 split for different source proportions. Static pairs stack at 850px and below. Keep the opening overview borderless and retain the frame around captioned evidence.
- **Compact title.** At 650px and below the display line uses `min(16vw, 5.6rem)` and the italic line uses `min(6.5vw, 2.25rem)`. The shared homepage masthead sizes do not apply here.

## Components and interaction

**Established.** Give the main action a clear place in the reading sequence. Identify secondary destinations in words. Distinguish persistent selection from temporary hover, keep keyboard focus visible and preserve the meaning of each action when motion is disabled.

### Identify the role before styling

**Established.** Name the function before choosing a color. A reader should be able to tell what can be activated, what is current and what is being described. The following examples are **Application-specific**.

| Role | Portfolio example | Decision |
| --- | --- | --- |
| Static label | Kinetica material name or Confluence chapter label | Use Muted on light fields. Confluence uses Panel on Ink. Its labels use Inter at 0.75rem, weight 600, with 1px tracking. Keep static text outside the tab order. |
| Action | Development Notes heading or a disclosure summary | Use a real link for a destination and a native summary for expansion. Retain the visible focus cue even where the resting text resembles a label. |
| Status | Completed study or In development | State the condition in words. The homepage uses 0.95rem Inter at 400, pale blue on Ink or Accent Strong on Panel. A status does not imply selection. |
| Editorial emphasis | The italic second line on a case opening | Let alignment and contrast complete the title. Blue alone carries no promise of interaction. |

Static technical labels, explanatory copy and chapter numbers should read as information. Keep link feedback exclusive to actions. An italic headline or a project status can still use emphasis color when its position and type make the role clear.

### Interaction grammar

**Established.** Current Location Navigation shows where the reader is. Content Selection shows which view or playback position is active. Hover previews an available action, focus identifies the keyboard target and a press acknowledges input immediately. Make each cue readable while another is present.

| Role | Feedback |
| --- | --- |
| Site or chapter navigation | Emphasize the current destination with color and a slight increase in visual weight. Keep the baseline, letter positions and adjacent links fixed. Use `aria-current` and a visible focus outline. Leave out the underline. |
| Mutually exclusive views | Pair emphasis color with a rule beneath the selected horizontal label. For vertical stages, emphasize the number and title beside a vertical marker. Expose the selection programmatically. Move the marker independently of layout between neighbors. Fade it across columns or skipped positions. |
| Actions | Give the primary action a filled button and secondary destinations clear link text. Omit decorative arrows. Prefer familiar Play, Pause and Replay symbols with accessible names, optical centering, generous targets and keyboard activation. |
| Disclosure | Center a plus or minus beside the heading. Keep the entire summary operable with native keyboard behavior and no hover fill. Reserve the plus for disclosure. Use explicit labels for image width changes and navigation. |
| Playback and editing | Keep the player frame, control strip and surrounding layout stable. Remember each film’s position independently. Let a drag, drawing stroke or keystroke take control immediately, even during a transition. |

### Portfolio controls

**Application-specific.** See the [published interaction grammar](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/306d00738ddafe0215f75a9053004745167f3a41/README.md#visual-interaction-grammar). The personal L and the three-storey editor mark belong to their respective applications. Neither serves as a Blue Shift logo.

- **Secondary links.** Use 1rem at 600. Blue links on light fields change to `#0C4862` on hover or keyboard focus. Linked titles keep their own typography. The top Notes link leads to the homepage list. Its heading opens the archive.
- **Focus and selection.** Links normally have a 3px solid focus outline with 6px offset. Disclosure summaries use a 3px inset outline. Use the local inset or contrasting outline on media and dark fields. The 2px image highlight accompanies keyboard focus. Keep focus visible even where hover only changes text color. Text selection, the active page and a selected object in an editor are separate states.
- **Surfaces and rules.** Use a continuous section field for a change of subject and a 1px rule for adjacent entries. The footer places Contact opposite a GitHub mark and label in a 1px Panel outline with an 8px radius. Below its rule, the signature and Back to top flank an independently centered descriptor, hidden at 560px and below. The badge radius belongs to this component.
- **Technical disclosures.** Use a native summary in Inter at 1rem and 600, with a 56px minimum height. Let wrapped labels grow. Center the geometric marker and keep the horizontal stroke fixed. Provide a named, focusable scrolling region for wide evidence. Enter and Space operate the summary. Keep the result and its interpretation accessible outside optional implementation detail.
- **Video.** Keep the central Showcase play affordance separate from the local video controls. The [local player](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/home-preview.mjs) uses a 44px circular button at the lower right, outside the homepage project link. Kinetica previews are muted and can start at 50% visibility. Pause offscreen and in a hidden tab. Honor manual pause, keep the poster after blocked playback and wait for deliberate play under reduced motion. The [Showcase](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/external-video.mjs) loads on activation.

**Assembly.** Keep a separate playback bar below the film. The film tabs and stage list use Content Selection. A 2px Accent underline identifies the selected film. The list marks the current playback stage or the position chosen by the viewer. Stage numbers change from Muted to Accent with the selected title. The title gains a 0.028em stroke while the description stays Muted. Leave the number’s stroke unchanged. Use `aria-pressed` for both choices. Fit the left rule to the actual row height with 12px clear at each end, 3px wide in the single list and 2px in the compact grid. Prepare the second poster at low priority. Load video on demand.

**Application-specific tool behavior.** Persistent modes and selected items can use a filled surface, edge and icon. Compact controls and tabular values leave space for the working view. Keep controls grouped by task and retain feedback for keyboard operation. A tool's selection fill is too strong for the Portfolio's ordinary navigation.

### Portfolio actions

Reserve filled buttons for “Explore case study” and primary PDF downloads. Use a square profile, a 0.875rem label at 600 and 13px vertical by 20px horizontal padding. Keep the native `download` attribute on PDFs and present related destinations as text links.

| Placement | Text and resting fill | Hover fill | Active fill | Focus-visible outline |
| --- | --- | --- | --- | --- |
| Kinetica on the homepage Ink field | Ink on `#C5E5F6` | White | Panel | Sky |
| Confluence on the homepage Panel field | Paper on Ink | Accent Strong | `#0C4862` | Accent Strong |

Keep the text color through all states. Keyboard focus alone leaves the fill unchanged and adds a 3px solid outline with a 6px offset. The Kinetica PDF action retains the light fill sequence with the standard Accent outline on Paper.

### Portfolio navigation

The header and both case studies use the same [navigation markup](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Scripts/render.mjs). On Paper, use Ink at 600. Keep visible text at 600 when current and apply Accent with a 0.026em text stroke and no underline. Reserve the bold width with a hidden 700-weight copy of the label in the same grid cell. Keep one accessible link name and prevent neighboring links from shifting.

Hover and `:focus-visible` turn other links Accent and darken the current link to `#0C4862`. Retain a 3px Accent keyboard outline with a 6px offset in the header and zero offset in case study bars. Header and case study links are at least 44px high. Header links are also at least 44px wide.

**Main navigation.** The homepage tracks Work, Notes, About and Contact with `aria-current="location"`, starting with Work. Follow the last section to reach the viewport midpoint, even under reduced motion. At the bottom, honor a visible requested destination or default to Contact. Child pages mark their parent with `aria-current="true"`. Both case studies belong to Work, the archive and articles to Notes, and the authorship statement to About. The 404 page has no current item.

#### Notes contents

**Application-specific · Current Location Navigation.** In Development Notes, the header marks Notes and the left rail tracks the section being read. Use native fragment links in a navigation landmark labeled “Article contents”. At most one link has `aria-current="location"`. Before the first section, the rail may have no current link.

- **Layout.** Keep the rail sticky at 22px from the top, with a maximum height of `calc(100vh - 44px)`. Scroll the rail independently to reveal the current link without moving the article or taking focus. Exclude its height from the article’s anchor offset. Hide the rail at 850px and below.
- **Type.** Set links in Inter at 0.94rem, weight 400 and line height 1.42, with Muted text on Paper. The current link uses Accent and the shared 0.026em text stroke. Keep size, weight, glyph widths and line breaks stable. Let long labels wrap. Use no hidden bold copy, underline, side rule, arrow, fill, dot or progress bar.
- **Feedback.** On hover or keyboard focus, use Accent for other links and `#0C4862` for the current link. Keep the visible focus outline and leave the background unchanged. Use the standard 120ms ease-out color transition. Case study bars change color immediately.
- **Tracking.** As the reader scrolls, mark the last heading to reach 22% of the viewport height from the top, capped at 160px in the Portfolio. When sections share the final scroll position, keep the explicit fragment target if its heading remains at or below the top scroll padding. Otherwise mark the last section at the bottom.
- **Navigation.** On click or keyboard activation, mark the destination immediately and hold it through the [anchor scroll](#web-motion). Skip intermediate highlights. Resume tracking on arrival or interruption. Honor direct links, reloads and Back or Forward navigation. Reduced motion keeps tracking active and skips animated travel and color transitions.

#### Case study sections

Give the chapter navigation its own “Case study sections” label and use native fragment links. The [reading position tracker](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/case-contents.mjs) updates the chapter independently of the header. Preserve keyboard focus and native history navigation.

- **Reading position.** Set `aria-current="location"` on at most one chapter. Use the last chapter or linked subsection whose top has reached the scroll padding, allowing 1px for rounding. At the page bottom use the final boundary. Include linked subsections such as [Wall Kit](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/confluence/#wall-kit). Clear the selection before the first chapter and in unlisted sections such as [Reflection](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/confluence/#reflection).
- **Surface.** Confluence keeps a Paper bar. Kinetica uses Panel only while [Comparisons](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/kinetica/#comparisons) lies under the sticky bar’s midpoint. Elsewhere it uses Paper. On Panel use Accent Strong for the current item and for other links on hover or keyboard focus. The current link still darkens to `#0C4862` on hover or keyboard focus. Update chapter colors immediately.
- **Anchors.** From 651px, Confluence uses a sticky bar and Kinetica enables sticking with JavaScript. Set top scroll padding to the measured sticky height plus 8px. Remeasure on resize and when the bar or content changes size. With a non-sticky bar, use the default 32px padding. At 650px and below the links wrap or form a grid in normal flow.
- **Fragment links.** Preserve native focus and history. For same-page navigation, follow the full path described in [Web motion](#web-motion). Recheck the initial fragment after fonts load unless restoring a history entry. Refresh the current item on scroll, page display, fragment changes and history navigation. Keep links operable without scripting and tracking independent of motion preferences.

### Web motion

**Established.** Use color for feedback, rules for position, opacity for replacement and small movements for hierarchy. Let a single change lead. Keep direct manipulation immediate and local feedback shorter than page transitions. Preserve reading order, layout and access to controls throughout. Avoid replaying entrances, overriding scrolling or waiting for a flourish to finish. Support interruption, fast scrolling and reduced motion. Keep native links and readable content available without animation or scripting.

**Application-specific.** These timings describe the [released Portfolio](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/tree/306d00738ddafe0215f75a9053004745167f3a41/Dist). They apply to browser interactions only. For edited video and graphics use [Motion design](MOTION.md).

**Three levels of feedback.** Use 120ms to acknowledge a control, 180ms to switch content or selection in place and 220ms to change pages. Direct manipulation stays immediate. Heading entrances and distance-based scrolling have separate timings.

| Interaction | Timing | Behavior |
| --- | --- | --- |
| Links and buttons | 120ms | Ease colors out. Press immediately. Notes contents links use this transition. Case study contents bars change color immediately. On fine pointers, hovering a project cover emphasizes its title and hovering the title outlines the cover. Keep both stationary. |
| Disclosure | 120 / 180ms | Fade and scale the vertical stroke over 120ms. Fade short content and adjust its height together over 180ms. Open large graphs directly. Retain native disclosure where interpolation is unavailable. |
| Film change | 180ms | Fade the outgoing frame and move the underline, fading it if the labels wrap onto separate rows. |
| Stage descriptions | 180ms total | Fade out over 80ms. Start the 110ms incoming fade at 70ms. Keep separators steady. |
| Stage marker | 180ms | Move and resize between adjacent rows in one column. Fade in on a skip or column change. |
| Before / After | 180ms | Animate button shortcuts only. Drag, touch and keyboard input take over instantly. Preserve the static pair as fallback. |
| Page change | 220ms | Fade the old page over the new one only with native same-origin cross-document view transitions. Keep ordinary navigation, history and scroll restoration without a timed delay. |
| Section headings | 360ms · 7px | Enter once during normal reading. Include project titles, Development Notes, About and main case headings. Skip initially visible headings, rapid scroll and fragment jumps. Keep text, evidence and controls available. |
| Main titles | 500ms · 12px | Stagger the homepage display line, italic phrase and introduction at 0, 80 and 160ms. Give each case opening a single title entrance without a stagger. |
| Fragment navigation | Up to 900ms | Scroll continuously from the current position to the target. Use the same distance curve for header links, chapter navigation and Back to top. Skip heading entrances throughout the scroll. |
| Embedded configurator | 120 / 180ms | Use 120ms for tool colors and 180ms for the expanded workspace and compact properties. Editing, undo and model updates stay immediate. |

**Scroll timing.** Measure the distance to the reachable destination in viewport heights, accounting for sticky navigation and the end of the document. The [Portfolio scroll controller](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/306d00738ddafe0215f75a9053004745167f3a41/Dist/anchor-motion.mjs) uses `min(900, 300 + 180 × √distance)` milliseconds. One screen takes 480ms and four take 660ms. Ease in and out with `t²(3 − 2t)` over the whole path. Recheck the destination as content changes size. Spread missed travel over the remaining frames after a stall. When passing through a case study, defer preview starts and editor initialization until arrival, then check visibility again. Allow touch, pointer, wheel or keyboard input and resizing to interrupt travel. Leave reduced motion and distances below 3 CSS pixels to the browser.

Both heading entrances use `cubic-bezier(.22, .65, .28, 1)`. Reduced motion skips nonessential transitions and leaves navigation tracking and manual playback available. The [tokens](tokens.json) retain the title and section values under `applicationSpecific.portfolio.home.motion`. Other browser timings live under `applicationSpecific.portfolio.webMotion`. The shared `navigation` curve replaces the former `approach`, `backToTop` and `maxTravel` fields.

## Images and technical presentation

**Established**

1. Start with the clearest view of the result. A single image can establish scale, show a detail or explain an assembly. If two images say the same thing, keep the clearer one.
2. Pair views when a reader can identify a specific difference. Match camera, subject scale and crop where the evidence allows. State what changed and what stayed fixed. Name any other differences that affect interpretation.
3. Preserve the evidence. Keep units, signs, precision, parameter boundaries, versions, node connections and runtime state legible. Do not recolor a render, redraw a graph or replace a measured value for a cleaner composition. Keep annotations clear of the source information.
4. Let a thin frame absorb the change from a light page to a dark editor capture. Keep the caption inside the frame, separated by a rule. Explain the observation in the caption and describe the visible evidence in the alternative text.
5. Review public captures at native resolution and at delivery size. Remove sensitive information according to the [media privacy rules](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/AGENTS.md#screenshot-and-media-privacy). Hold an image if protecting privacy would change its technical meaning.

**Application-specific.** Portfolio covers and local video frames use full 16:9 sources. Technical illustrations retain their native proportions. Fit ordinary views, constrain tall diagrams and allow horizontal inspection only for a designated wide figure. Keep neighboring text within the page width. For a static comparison under one caption, use two equal-size sources touching across one 1px Line seam. At 850px and below, the same seam runs horizontally between stacked views. Separately captioned figures retain their own frames. See the [Notes media formats](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/README.md#development-notes).

**Inspection in the Portfolio.** Keep ordinary images static. For wide technical evidence, preserve a readable minimum width inside a named, keyboard-focusable scrolling region. Use disclosure only to reveal additional content. Offer a separate “View full resolution” link for inspection. Use a [comparison slider](#web-motion) only when the two views share the same framing and scale. Keep the caption and static comparison available without scripting.

## Cross-media application

| Medium | Status | Carry the identity into the task |
| --- | --- | --- |
| Portfolio websites | Application-specific | Use the masthead to establish voice, uninterrupted media to show the result and a calmer measure for explanation. Check the stacked order as well as the desktop spread. |
| Development tools | Application-specific | The Building Configurator uses short labels, aligned numbers and distinct working surfaces. Let the selected object and its parameters remain visible together. |
| Technical diagrams | Proposed | Start with the system boundary and one reading direction. Draw essential paths in Ink on Paper. Use Accent to trace one relationship and an explicit key to distinguish line meanings. Keep dimension labels beside their witness lines with units. |
| Technical documentation and PDF | Proposed | Use the serif hierarchy for sections, sans serif for procedures and aligned values for settings. Keep figures with their captions across page breaks. Check at final print size and in grayscale. |
| Presentation slides | Proposed | Put a short claim on one edge and the evidence on the other. Move the detailed graph to its own slide when it becomes illegible from the back of the room. |
| Technical demonstrations and motion graphics | Established | Carry the visual hierarchy through time. [Choose a treatment](MOTION.md#choose-a-treatment) for the subject, change of view or comparison. |
| Building System T1 Showcase | Application-specific | [Match + Wave](MOTION.md#wave-timing) demonstrates spatial continuity and caption timing. [Orbiting Assembly](MOTION.md#orbiting-assembly) shows how the camera slows as assembly accelerates. |
| New motion treatments | Proposed | Test [experimental variants](MOTION.md#experiments) in the intended medium before adoption. |

### Proposed web treatments

**Proposed.** These are proposals for broader use. The Portfolio already uses height limits, selected Before / After comparisons and film selectors in the contexts above. Wider adoption still requires review. Test each with representative material at wide and narrow widths.

| Treatment | What to test |
| --- | --- |
| Media sizes based on visible height | Compare short and tall viewports, landscape phones and zoomed text. Show that the key detail, its caption and a way to continue remain discoverable without cropping. |
| Lightbox | Demonstrate a real legibility gain over the existing inline view. Verify keyboard entry, focus containment, Escape, return to the trigger and an accessible fallback. |
| Before / After Slider | Show aligned inputs, persistent labels and keyboard and touch operation. Verify that a static pair still communicates the difference without dragging. |
| State Switcher | Identify the selected state in text and programmatically. Keep framing and labels stable, and make all results available without pointer input. |
| Interactive Diagram | Identify a relationship that the static figure leaves unclear. Check focus order, touch targets and a text or static equivalent for every path. |
| Interactive 3D viewer | Measure loading cost on representative devices. Check browser and device support, keyboard, pointer and touch input, and whether a fallback without WebGL preserves the essential views. |
| Alternative cues for static headings and links | Test any departure from the [interaction grammar](#interaction-grammar) for contrast, keyboard use and touch discovery. |

### From composition to motion

On a page, a shared edge aligns an image with its explanation. Across a cut, a recognizable outline lets the viewer find the same part again. The Ink field and Sky contour in [Wave](MOTION.md#wave) give the caption a stable reading position as the image changes. Its curve identifies the lower third and separates the layers.

Use [MOTION.md](MOTION.md) for video components, annotations and review. The [web interaction timings](#web-motion) describe browser behavior only. Respect reduced motion in the host page. Keep video reading holds and reversible Wave timing independent of CSS transitions and player controls.

## Usage examples

| Reference | Preserve | Common misuse |
| --- | --- | --- |
| [Portfolio opening](https://dull-pigeon.github.io/Technical-Art-Portfolio/) | The offset italic phrase completes MAKING. The small signature leaves room for the work. | Enlarging the signature to fill the open space or repeating the discipline above each project. |
| [Confluence case opening](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/confluence/) | The masthead shortens Project Confluence to CONFLUENCE alongside “Designing a City That Adapts”. Keep the full project name in the page title. | Extending this display choice to project names elsewhere. |
| [Kinetica architecture](https://github.com/Dull-Pigeon/Technical-Art-Portfolio/blob/main/Dist/Assets/Kinetica/architecture.svg) and [case study](https://dull-pigeon.github.io/Technical-Art-Portfolio/projects/kinetica/) | Solid and dashed paths retain distinct meanings. The caption explains them. | Unifying all strokes for visual consistency or cropping a subscriber off the diagram. |
| [Corner modules and dimensions](https://dull-pigeon.github.io/Technical-Art-Portfolio/notes/confluence-corner-modules-and-building-dimensions/) | Two and three columns are compared at a fixed 200 cm module width. The settings remain visible. | Rescaling the buildings independently or cutting off the setting that explains the change. |
| [A building in two-metre bays](https://dull-pigeon.github.io/Technical-Art-Portfolio/notes/confluence-a-building-in-two-metre-bays/) | One plan identifies the selected corner. Matched views show the effect of the balcony edit. | Pairing unrelated plan and perspective views as if they were before and after. |
