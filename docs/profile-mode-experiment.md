# Profile mode experiment

This document records the mathematics/programming switch in GitHub-rendered Markdown, its original experiments, and subsequent layout refinements. The original mode switch was merged in PR #4.

## What switches

The two image buttons target headings inside a pair of sibling `<details name="profile-mode">` elements. Mathematics starts open. Each panel owns its image, introduction, and project links.

The mathematics panel uses the supplied morning homology-study artwork; the programming panel uses the supplied replacement artwork `月光下的静谧编码.png`, stored as `assets/generated/profile-code.png`. Both PNGs are copied byte-for-byte from the supplied originals. Each panel contains its own About Me section, topic headings, project descriptions, and links. Only the terminal header, navigation buttons, and contact footer are shared.

No client JavaScript, image service, cache invalidation, or new deployment is involved.

## Why the links include user-content-

On 2026-12-06, both GitHub's Markdown API and the actual experiment branch page retained the two `name` attributes, rewriting their shared value to `user-content-profile-mode`. The first `open` attribute was also retained.

The actual GitHub page generated target IDs `user-content-mathematics-mode` and `user-content-programming-mode`. The image buttons use these exact IDs so fragment navigation has a real target inside the corresponding panel.

The API alone does not generate the heading anchors, so the published branch page is the rendering check. The initial prototype had ordinary-fragment comparison controls; the profile layout removes those controls and retains the exact-target links.

## Verification status

| Check | Result |
| --- | --- |
| Two same-name details survive actual GitHub page rendering | Passed |
| Mathematics is the only initially open panel in rendered HTML | Passed |
| Both prefixed fragment links have matching target IDs inside the panels | Passed |
| SVG buttons parse as standalone XML | Passed |
| All local asset and documentation paths exist | Passed |
| Programming button opens its panel and closes Mathematics | Passed on the updated profile; rechecked in the actual branch page |
| Mathematics button opens its panel and closes Programming | Passed on the updated profile; rechecked in the actual branch page |
| Supplied images, mode introductions, headings, and project links switch together | Observed on updated profile `a0af2b9`: programming fragment reload, then click to Mathematics |
| Morning artwork and text fit a narrow viewport | Visually observed at about 409 px wide |
| Opening Programming through its summary closes Mathematics | Passed on the updated profile |
| Repeated-fragment click in probe C | Failed: after manually closing Programming, the same exact fragment did not reopen it |
| Horizontal summaries with shared full-width body in E–G | Not met; measured on the actual page, including a 390 px viewport for F |
| Selected artwork in H | No source or checked computed-style change when the same control changes open state |
| Picture-wrapped summary image activation in probe D | Passed both directions and repeated-image close/reopen on the actual GitHub page |
| Keyboard operation in probe C | Enter on the plain Programming summary opened it and closed Mathematics; full profile and other browsers remain unverified |

## Profile wording

The wording comes from the [pre-experiment README](https://github.com/proffitteoy/proffitteoy/blob/04c2d5b4b091a19052a11a12024f02293a23aeb5/README.md). Both panels reuse its full greeting and introduction. The four original About Me bullets and the full contact note are retained. The eight selected projects keep their original descriptions and technology tags. Role labels for Topp and Mathematician-Humanizer identify a distance library and a writing tool. Project selection follows the mathematical or engineering focus; ordering uses depth, complexity and contribution scope as described below.

The new research-interest list and rewritten biographies have been removed. Each button shows only its mode name, with a small `click me` hint beneath it. The decorative times are removed from both the buttons and panel summaries. Mathematics uses warm ivory, gold and brown; Programming uses deep navy and ice blue. The category subtitles and arrows are removed. The colored control remains 160 × 32 px with a centered 14 px semibold system-font label and 6 px corners, following [Primer medium control tokens](https://primer.style/product/primitives/size/). Each SVG and README image is 160 × 52 px to include the 11 px hint below the control. The image URLs carry the click-me visual revision.

Each panel keeps the original greeting and introduction above the table at full width. Only About Me and its bullet list occupy the left 45% column; the artwork occupies the right 55% column, with its width increased from 280 to 460 px. The table uses the full available width, and GitHub's normal image max-width can shrink the artwork to its cell. The project table remains below at full width. This layout keeps the existing fragment targets and details ownership. GitHub Markdown API rendering for this revision retained the full-width introductions above the tables, the About Me headings and bullet lists in the left cells, and 460 px artwork in the right cells. SVG XML, local asset paths, and diff formatting checks pass. Actual desktop and narrow-screen appearance has not been rechecked for this revision. The dated screenshots and layout probes below describe earlier revisions and are not acceptance evidence for this revision.

The heading names in the historical interaction snapshots below refer to the revisions tested. The biography uses the original About Me heading; the project sections follow the mathematics and programming modes. Future body checks should use the mathematics bullet beginning "My current focus is topological data analysis" and the programming bullet beginning "I work on machine learning problems", together with the respective artwork. The mode fragment targets and exclusive group are unchanged.

## Project selection and order

The user removed anime-avatar-runtime and Iris-Terminal from the profile. They are absent from the current README; mentions in dated browser evidence describe earlier revisions.

The mathematics mode covers mathematical research and mathematical computation. Homology, persistent homology, persistence-diagram distances and their algorithms belong in this mode, including their software implementations and upstream mathematical-algorithm contributions. The programming mode covers the competition Web platform, writing-tool engineering and application contributions.

The order weighs mathematical and algorithmic depth, implementation breadth, and the owner's contribution scope. GUDHI is evaluated through the owner's specific mathematical-algorithm contributions.

| Order | Project | Basis in the owning README or contribution record |
| --- | --- | --- |
| Mathematics 1 | [homology-operator-lab](https://github.com/proffitteoy/homology-operator-lab/blob/main/README.md) | Operator constructions, proofs, counterexamples, persistence and geometry. The downstream homology-operator implementation remains linked in the same family. |
| Mathematics 2 | [cocycle-rs](https://github.com/Aequiludium/cocycle-rs/blob/main/README.md) | Computational topology: filtered complexes, persistent homology over prime fields, representatives and diagram distances. |
| Mathematics 3 | [Topp](https://github.com/proffitteoy/Topp/blob/main/README.md) | Exact bottleneck and Wasserstein distance algorithms for persistence diagrams, with an optimized computational implementation. |
| Mathematics 4 | [GUDHI contributions](https://github.com/GUDHI/gudhi-devel/pulls?q=is%3Apr+author%3Aproffitteoy) | Mathematical-algorithm correctness, including multi-field cohomology and bottleneck-distance fixes. |
| Mathematics 5 | [early-rumor-propagation-tda](https://github.com/proffitteoy/early-rumor-propagation-tda/blob/main/README.md) | Applied TDA research, topological feature construction and statistical learning experiments. |
| Programming 1 | [ai-data-competitions-ui](https://github.com/gduf-community/ai-data-competitions-ui/blob/main/README.md) | A multi-workflow Web system with SSR, BFF, authentication, registration, Q&A and management interfaces. |
| Programming 2 | [Mathematician-Humanizer](https://github.com/proffitteoy/Mathematician-Humanizer/blob/main/README.md) | Writing and reading tooling implemented through skills, CLI and MCP interfaces. |
| Programming 3 | [animeko contributions](https://github.com/open-ani/animeko/pulls?q=is%3Apr+author%3Aproffitteoy) | CAPTCHA handling and other bounded application contributions. |

## Actual browser evidence

The following results were observed on 2026-12-06 in the Codex in-app browser. The engine version was not captured. States below come from the actual page accessibility tree, not from the HTML source alone.

| Revision and action | Mathematics | Programming | Visible content |
| --- | --- | --- | --- |
| `a228885`, initial load | Expanded | Collapsed | Initial mathematics sample |
| `a228885`, click Programming image link | Collapsed | Expanded | Initial programming image, introduction, GUDHI and Iris-Terminal links |
| `a0af2b9`, reload with `#user-content-programming-mode` | Collapsed | Expanded | Supplied late-night artwork, programming About Me, Open Source Contributions, Software & Tools |
| `a0af2b9`, click Mathematics image link | Expanded | Collapsed | Supplied morning artwork, mathematics About Me, Research Interests, research project table |

The updated mathematics view was also inspected in a screenshot: the supplied morning artwork and mathematical biography appeared together, and both image buttons stayed side by side in the narrow viewport.

The programming fragment reload showed the supplied `profile-code.png` and the engineering biography, plus GUDHI, animeko, and the software project table. Clicking Mathematics changed the URL to `#user-content-mathematics-mode`; the programming body disappeared from the accessibility tree and the supplied `profile-math.png`, mathematical biography, interests, and research projects appeared.

## Can the collapsed module rows be hidden?

Not with the presentation controls tested in GitHub README rendering. Fresh requests to GitHub's official `POST /markdown` endpoint on 2026-12-06 produced these results:

| Input on summary | Rendered result |
| --- | --- |
| `hidden` | Attribute removed |
| `style="display:none;list-style:none"` | Attribute removed |
| `class="sr-only visually-hidden d-none"` | Attribute removed |
| `aria-hidden="true"` | Attribute removed; this would not visually hide the row anyway |
| A `style` element containing `summary {display:none}` | Escaped into text rather than applied |

An empty summary would still leave the native disclosure marker. The profile therefore retains named, accessible summaries instead of claiming a fully hidden tab interface. The inactive body is hidden; its summary row remains visible. A separate webpage could use CSS or JavaScript for a tab interface, while separate Markdown pages would navigate away from the profile.

## Does choosing one mode close the other?

Yes in the tested in-app browser. The existing shared `name="profile-mode"` already supplies the exclusive group; no extra image service or script was added. A fresh test of the current branch page (README content revision `a0af2b9`, branch head `42b6a55` before this documentation update) read both actual DOM `open` attributes after each user action:

| Action | Mathematics open | Programming open | Visible body check |
| --- | --- | --- | --- |
| Initial load without fragment | true | false | Mathematics content |
| Click Programming image button | false | true | Open Source Contributions present; Research Interests absent |
| Click Mathematics image button | true | false | Research Interests present; Open Source Contributions absent |
| Click Programming summary | false | true | Programming content |

This confirms that both directions close the other panel, and opening a summary also respects the exclusive group. The images, biography, topic headings, and project table all belong to their respective bodies.

The earlier sequence testing close/reopen with the same fragment timed out. The later controlled probe C reproduced a failure, recorded below. Enter on the plain summary in probe C passed; full-profile keyboard behavior and other browsers remain unverified. A summary can still be closed manually, leaving neither panel open; the current implementation is an exclusive accordion, not a widget that forces exactly one tab to remain selected.

## Controlled results on 2026-12-06

The native-summary variants tested so far do not satisfy the combined requirement of two horizontal controls, a shared full-width body, and an automatically styled selected control. Verdict for that combined requirement: **NOT VERIFIED**. No profile README layout was replaced on the strength of this proposal.

These measurements and actions used the actual GitHub Preview of this document at `0bc0bac`, in the Codex in-app browser. The browser engine version was not exposed by these observations. Browser-control timeouts were recovered before reading the resulting page state; a timed-out action was never counted as a pass without that check.

| Probe / action | Observed result |
| --- | --- |
| A: sibling native summaries | Both details are article children, 846 px wide; their summary rows are vertically separated. |
| B: details in two table cells | Summary rows share the same vertical coordinate, but each details is only 396 px wide and remains inside its own `td`. This does not create a shared output region. |
| A: click the Programming image inside summary | GitHub wraps the bare image in an anchor. The click opened `assets/ui/code-button.svg?v=compact-day-night`; returning to the document showed Mathematics still open and Programming still closed. |
| C: click Ordinary Programming | URL became `#anchor-probe-programming`; Mathematics remained open, Programming remained closed. |
| C: click Exact Programming | URL became `#user-content-anchor-probe-programming`; Mathematics closed and Programming opened. |
| C: close Programming through its plain summary | Both details closed; the exact Programming fragment remained in the URL. |
| C: click Exact Programming again | Both details stayed closed. Repeating an unchanged fragment is a known failure in this environment. |
| C: after returning to the document, press Enter on the plain Programming summary | Mathematics closed and Programming opened. Native summary activation respects the shared-name group. |

The ordinary and exact fragment links were tested on the same page and group. The ordinary-link failure does not establish that the exact-target workaround never works; the exact-target success does not establish reliable tab behavior. Both paths have now been exercised, and the repeated-fragment failure limits the existing horizontal-link approach.

The bare-image summary also has an independent problem: the rendered HTML contains `<summary><a ... href="...code-button.svg..."><img ...></a></summary>`. Clicking the image activates that anchor. Clicking the disclosure marker or a non-link part of the summary is a different action and must not be counted as a successful image-button test.

A focused request to GitHub's official `POST /markdown` endpoint retained `<summary><picture><img ...></picture></summary>` without an image anchor, while preserving the shared details name. Probe D below tests that small correction on the actual page. API rendering alone is not an interaction pass. The subsequent actual-page test at `e1cc3f4` passed both image-click directions and close/reopen; the detailed comparison is recorded under D.

The existing SVG assets are fixed images; neither implementation supplies state-driven selected artwork. Native disclosure markers indicate open/closed state, but do not provide the requested custom tab selection style. The compact 160 × 32 sizing and distinct morning/night palettes remain in place.

## Browser acceptance steps

Open the [branch README](https://github.com/proffitteoy/proffitteoy/blob/codex/profile-modes-20261206/README.md) in rendered Preview mode.

1. Load without a fragment. Confirm Mathematics is open and Programming is closed.
2. Click the Programming image button. Confirm Programming opens, Mathematics closes, and the image, introduction, and links all change together.
3. Click the Mathematics image button. Confirm the reverse transition.
4. Open Programming through its summary. Confirm Mathematics closes.
5. Close the active summary, then click its image button again while the URL already has that fragment. Record whether it reopens; repeated-fragment behavior must be tested separately.
6. Reload with `#user-content-programming-mode`. Confirm the programming panel opens on initial navigation.
7. Use the switch link at the end of each panel to return to the other mode.
8. Use Tab and Enter to activate each image link, and Enter or Space to toggle each summary. Repeat the switching check in a narrow viewport.

Record browser/version, both `open` values, and scroll position after each action. Fragment navigation can scroll the page, and the active summary can be closed manually; the design is an accordion with navigation buttons rather than a locked tab widget.

Do not merge or describe the profile as fully validated until the pending checks have evidence.

## Native summary layout probes

These isolated controls test layout and activation. They do not replace the profile README. Results are recorded after testing the actual GitHub page.

### A. Native summaries with full-width bodies

<details name="probe-stacked" open>
<summary><img src="../assets/ui/math-button.svg?v=compact-day-night" width="160" height="32" alt="Stacked probe Mathematics"></summary>

<p>Stacked mathematics body. This paragraph measures the available content width.</p>

</details>

<details name="probe-stacked">
<summary><img src="../assets/ui/code-button.svg?v=compact-day-night" width="160" height="32" alt="Stacked probe Programming"></summary>

<p>Stacked programming body. This paragraph measures the available content width.</p>

</details>

### B. Native summaries in two table columns

<table width="100%">
<tr>
<td width="50%" valign="top">
<details name="probe-columns" open>
<summary><img src="../assets/ui/math-button.svg?v=compact-day-night" width="160" height="32" alt="Column probe Mathematics"></summary>
<p>Column mathematics body. This paragraph measures the content available inside its table cell.</p>
</details>
</td>
<td width="50%" valign="top">
<details name="probe-columns">
<summary><img src="../assets/ui/code-button.svg?v=compact-day-night" width="160" height="32" alt="Column probe Programming"></summary>
<p>Column programming body. This paragraph measures the content available inside its table cell.</p>
</details>
</td>
</tr>
</table>

### C. Ordinary and exact-target fragment comparison

[Ordinary Mathematics](#anchor-probe-mathematics) · [Ordinary Programming](#anchor-probe-programming)

[Exact Mathematics](#user-content-anchor-probe-mathematics) · [Exact Programming](#user-content-anchor-probe-programming)

<details name="probe-anchor" open>
<summary>Anchor probe Mathematics</summary>

### Anchor Probe Mathematics

Mathematics anchor body.

</details>

<details name="probe-anchor">
<summary>Anchor probe Programming</summary>

### Anchor Probe Programming

Programming anchor body.

</details>

### D. Picture-wrapped image summaries

This is a control for the image-link problem in A, not a horizontal-tab layout. Each image is wrapped in `picture` to prevent GitHub from adding its automatic image link. The summaries still occupy separate rows.

<details name="probe-picture" open>
<summary><picture><img src="../assets/ui/math-button.svg?v=compact-day-night" width="160" height="32" alt="Picture probe Mathematics"></picture></summary>

<p>Picture mathematics body. Its image is the native summary activation target.</p>

</details>

<details name="probe-picture">
<summary><picture><img src="../assets/ui/code-button.svg?v=compact-day-night" width="160" height="32" alt="Picture probe Programming"></picture></summary>

<p>Picture programming body. Its image is the native summary activation target.</p>

</details>

Actual-page interaction result at `e1cc3f4`: **VERIFIED** for correcting the bare-image activation problem in A. This verdict applies to image activation, not to the complete tab layout.

The actual page retained `summary > themed-picture > picture > img`, without the image anchor present in A. In the same browser, clicking the bare image in A navigated to the SVG file, while clicking the wrapped image in D stayed on the document and changed the details state:

| Action in D | Mathematics open | Programming open |
| --- | --- | --- |
| Initial rendered state | true | false |
| Click the Programming image | false | true |
| Click the Mathematics image | true | false |
| Click the Mathematics image again | false | false |
| Click that same Mathematics image once more | true | false |

The picture wrapper corrects the image-click target. Both details remain article children with vertically stacked summaries and 846 px full-width bodies in the measured layout. Clicking the active summary can still close everything. It does not create shared tab-panel positioning, lock one mode open, or change the SVG selected appearance. The profile README retains its existing layout; this verified variant remains an isolated experiment.

## Layout and state round 2

This round keeps the verified picture-summary activation and shared details names. Its primary claim is narrower than event handling: two summary image controls must occupy one horizontal row while the active body starts below that row, shares the article's left edge and fills the article width. Test both modes. A body that overflows from its cell or loses its details ancestor does not pass. A hard-coded width must also survive a narrow viewport.

For geometric checks, summary image top coordinates must differ by at most 2 px; the active body's left edge and width must be within 2 px of the article content region. The inactive body must remain hidden and inside its respective details. State appearance is a separate check: record image sources and computed image/summary styles before and after activation; a disclosure triangle alone is not a recolored image button.

### E. Legacy align and width on sibling details

GitHub's Markdown API retains these attributes. This probe measures whether the browser actually uses them to position details; retained markup alone is not a layout result.

<details name="probe-legacy-align" align="left" width="50%" open>
<summary><picture><img src="../assets/ui/math-button.svg?v=compact-day-night" width="160" height="32" alt="Aligned layout Mathematics"></picture></summary>

<p>Legacy mathematics body. Its width is measured against the article.</p>

</details>

<details name="probe-legacy-align" align="right" width="50%">
<summary><picture><img src="../assets/ui/code-button.svg?v=compact-day-night" width="160" height="32" alt="Aligned layout Programming"></picture></summary>

<p>Legacy programming body. Its width is measured against the article.</p>

</details>

### F. Floated tables with percentage-width bodies

These sibling tables use the native `align="left"` attribute and compact width hints. Each details body contains a `width="100%"` table. Measure the resulting table/summary coordinates and body widths, including GitHub's table wrappers, before drawing any conclusion about shared full-width output.

<table align="left" width="180">
<tr><td>
<details name="probe-float-tables" open>
<summary><picture><img src="../assets/ui/math-button.svg?v=compact-day-night" width="160" height="32" alt="Float layout Mathematics"></picture></summary>
<table width="100%"><tr><td><p>Floated mathematics body. Measure its width and parent.</p></td></tr></table>
</details>
</td></tr>
</table>

<table align="left" width="180">
<tr><td>
<details name="probe-float-tables">
<summary><picture><img src="../assets/ui/code-button.svg?v=compact-day-night" width="160" height="32" alt="Float layout Programming"></picture></summary>
<table width="100%"><tr><td><p>Floated programming body. Measure its width and parent.</p></td></tr></table>
</details>
</td></tr>
</table>

<br clear="all">

### G. Crossing table cells to reach a spanning body

This intentionally invalid nesting checks parser repair, rather than proposing it as an implementation. The source opens details inside header cells and closes them around later `colspan="2"` body rows. GitHub's Markdown API closes each details at its header-cell boundary: the spanning paragraphs then have no details ancestor. Actual-page checks must verify their ancestry and visibility after toggling. A full-width paragraph that remains visible in both states fails the interaction requirement.

<table width="100%">
<tr>
<td width="50%"><details name="probe-spanning-cells" open><summary><picture><img src="../assets/ui/math-button.svg?v=compact-day-night" width="160" height="32" alt="Spanning layout Mathematics"></picture></summary></td>
<td width="50%"><details name="probe-spanning-cells"><summary><picture><img src="../assets/ui/code-button.svg?v=compact-day-night" width="160" height="32" alt="Spanning layout Programming"></picture></summary></td>
</tr>
<tr><td colspan="2"><p>Spanning mathematics body. It must remain inside the mathematics details to be valid.</p></details></td></tr>
<tr><td colspan="2"><p>Spanning programming body. It must remain inside the programming details to be valid.</p></details></td></tr>
</table>

### H. Appearance before and after opening

Reuse the valid controls in D for this check. Their artwork stays at 160 × 32 px with the existing separate morning and night palettes. Compare the same Mathematics control while open and closed; compare the same Programming control while closed and open. Different colors between the two modes are not evidence of a selected-state style. Inspect the native marker separately from the image artwork.

### Round 2 layout results

Verdict: **NOT VERIFIED** for the requested layout. These results are from the actual GitHub page at `2037c25` in the same in-app browser. The desktop article content region was 846 px wide, starting at x = 370 px. Coordinates below are CSS pixels. Measurements of a closed body's bounding rectangle are not treated as visibility evidence; body dimensions below refer to the active mode only.

| Variant / state | Summary arrangement | Active body / ownership | Result |
| --- | --- | --- | --- |
| E, Mathematics open | Image top coordinates differ by 78 px. `align="right"` right-aligns the Programming image; both details still compute to `display: block`, `float: none`, width 846 px despite `width="50%"`. | Mathematics body is 846 px wide. | Full-width body, but controls remain on separate rows. |
| F, Mathematics open | Both image controls share the same top coordinate. | Body width 404.78 px, x = 398 px, inside its table/details. | Horizontal controls, but output is confined to its floated panel. |
| F, Programming open | Both controls still share a row. Programming image moves from x = 861.72 px to x = 605.88 px when the first panel shrinks and the second grows. | Body width 412 px, x = 602.94 px: about 233 px to the right of the article's left edge. | No common body width/origin; control positions also depend on which content is expanded. |
| F, Programming open, 390 × 844 viewport | Article content width is 309 px. Images are at the same x but their top coordinates differ by 68 px. | Programming body remains 412 px wide, exceeding the article by 103 px. | Controls wrap vertically and the nested output overflows the available width. |
| G, Mathematics open / Programming closed | The two controls share a table header row. | The API repaired both details to end inside their original cells. Actual-page inspection found each details contains only its summary. The Programming spanning paragraph returned visible even though its corresponding details was closed. | Full-width rows escape the state owner and remain visible; rejected. |

These failures have different causes. Width hints do not make block-level details share a row. Floating or placing the complete details in a cell keeps its body in that same formatting region. A later spanning cell cannot remain a descendant of details opened in an earlier cell: the table parser closes that element. None of these attributes provides independent placement of the summary and its body while preserving their state relationship.

This eliminates the tested variants, not every conceivable GitHub-compatible HTML construction. The layout claim must continue to be judged by rendered ownership, geometry and both states; retained attributes or a screenshot of one favorable state are insufficient. The profile README remains unchanged.

### Round 2 appearance results

Verdict: **NOT VERIFIED** for state-driven selected image appearance. In D, Mathematics changed from open to closed and Programming from closed to open after clicking the Programming image. For each of those same controls, the image `src` and all checked computed properties were unchanged:

- Summary: text color `rgb(31, 35, 40)`, transparent background, font weight `400`.
- Image: opacity `1`, filter `none`, transparent background and border color `rgb(31, 35, 40)`.

The comparison checks each mode against its own previous state, so the pre-existing morning/night color difference is not mistaken for selection feedback. This test establishes no automatic recoloring or image replacement in the existing markup. The native disclosure indicator is a separate browser-provided state cue; it is not a selected SVG variant. No reliable mechanism for deriving a picture source or selected artwork from the parent details `open` state has been found in this round.

The viewport override was reset after the narrow check. Browser-control failures were recovered or left uncounted: an unavailable `checkVisibility()` helper and a timed-out combined read did not establish visibility. The explicit inactive-paragraph visibility result above came from a later successful single locator check.

### Source scope

[GitHub Community #211160](https://github.com/orgs/community/discussions/211160), opened on 2026-10-24 with follow-up on 2026-11-02, reports navigation through the README Outline sidebar. The report does not test the explicit `#user-content-...` links used by this profile. Its standalone HTML example gives the target a literal matching ID. These are different navigation paths and require separate tests.

[GitHub Community #14964](https://github.com/orgs/community/discussions/14964) is an unanswered request for native profile Markdown tabs. [GitHub's collapsed-section documentation](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-collapsed-sections) documents details, summary and the default open attribute. It does not establish shared tab-panel layout or custom selected-button styling.
