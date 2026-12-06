# Profile mode experiment

This branch tests a mathematics/programming switch in GitHub-rendered Markdown. It is a prototype, and the default-branch profile is unchanged.

## What switches

The two image buttons target headings inside a pair of sibling `<details name="profile-mode">` elements. Mathematics starts open. Each panel owns its image, introduction, and project links.

The mathematics panel uses the supplied morning homology-study artwork; the programming panel uses the supplied late-night code-studio artwork. Both PNGs are copied byte-for-byte from the supplied originals. Each panel contains its own About Me section, topic headings, project descriptions, and links. Only the terminal header, navigation buttons, and contact footer are shared.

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
| Programming button opens its panel and closes Mathematics | Passed on prototype `a228885`; latest click recheck interrupted by automation timeouts |
| Mathematics button opens its panel and closes Programming | Passed on updated profile `a0af2b9` |
| Supplied images, mode introductions, headings, and project links switch together | Observed on updated profile `a0af2b9`: programming fragment reload, then click to Mathematics |
| Morning artwork and text fit a narrow viewport | Visually observed at about 409 px wide |
| Summary toggle, repeated-fragment click, keyboard operation, and other browsers | Pending browser tests |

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

These observations verify the core accordion/fragment mechanism in the tested environment and the updated panel ownership. Later automation calls repeatedly timed out, so the remaining boundary checks were not completed. In particular, do not infer that the newest Programming click, closing and reopening the same fragment, summary keyboard behavior, or cross-browser compatibility has passed.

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
