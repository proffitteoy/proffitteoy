# Profile mode experiment

This branch tests a mathematics/programming switch in GitHub-rendered Markdown. It is a prototype, and the default-branch profile is unchanged.

## What switches

The two image buttons target headings inside a pair of sibling `<details name="profile-mode">` elements. Mathematics starts open. Each panel owns its image, introduction, and project links.

For this interaction experiment, the mathematics panel reuses the existing studio artwork and the programming panel reuses the existing terminal SVG. Dedicated morning/night illustrations and the full profile content follow only after the interaction is validated.

No client JavaScript, image service, cache invalidation, or new deployment is involved.

## Why the links include user-content-

On 2026-12-06, both GitHub's Markdown API and the actual experiment branch page retained the two `name` attributes, rewriting their shared value to `user-content-profile-mode`. The first `open` attribute was also retained.

The actual GitHub page generated target IDs `user-content-mathematics-mode` and `user-content-programming-mode`. The image buttons use these exact IDs so fragment navigation has a real target inside the corresponding panel.

The plain-fragment links at the bottom are comparison controls. They let us distinguish native fragment targeting from GitHub's own fragment-mapping behavior. The API alone does not generate the heading anchors, so the published branch page is the rendering check.

## Verification status

| Check | Result |
| --- | --- |
| Two same-name details survive actual GitHub page rendering | Passed |
| Mathematics is the only initially open panel in rendered HTML | Passed |
| Both prefixed fragment links have matching target IDs inside the panels | Passed |
| SVG buttons parse as standalone XML | Passed |
| All local asset and documentation paths exist | Passed |
| Clicking a button opens its panel and closes the other | Pending browser test |
| Images, text, and project links switch together | Pending browser test |
| Mobile layout and keyboard operation | Pending browser test |

The automated browser currently reaches GitHub's sign-in page. Server HTML checks do not substitute for the pending interaction checks.

## Browser acceptance steps

Open the [branch README](https://github.com/proffitteoy/proffitteoy/blob/codex/profile-modes-20261206/README.md) in rendered Preview mode.

1. Load without a fragment. Confirm Mathematics is open and Programming is closed.
2. Click the Programming image button. Confirm Programming opens, Mathematics closes, and the image, introduction, and links all change together.
3. Click the Mathematics image button. Confirm the reverse transition.
4. Open Programming through its summary. Confirm Mathematics closes.
5. Close the active summary, then click its image button again while the URL already has that fragment. Record whether it reopens; repeated-fragment behavior must be tested separately.
6. Reload with `#user-content-programming-mode`. Confirm the programming panel opens on initial navigation.
7. Try the two ordinary-fragment controls and record any behavior difference.
8. Use Tab and Enter to activate each image link, and Enter or Space to toggle each summary. Repeat the switching check in a narrow viewport.

Record browser/version, both `open` values, and scroll position after each action. Fragment navigation can scroll the page, and the active summary can be closed manually; the design is an accordion with navigation buttons rather than a locked tab widget.

Do not merge or describe the profile as fully validated until the pending checks have evidence.
