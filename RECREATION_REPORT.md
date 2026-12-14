# Academy Basketball: recreation report

**Status: local QA pass only, incomplete. WWS ingestion not verified.** Not pixel-perfect and not import-ready.

## Route map

| Source URL | Route | Page file | Content key |
| --- | --- | --- | --- |
| https://www.academybasketball.com.au/ | `/` | `src/pages/index.astro` | `pageContent["/"]` |
| https://www.academybasketball.com.au/contact | `/contact` | `src/pages/contact.astro` | `pageContent["/contact"]` |

These are the two routes in the captured `sitemap.json` and navigation. The live sitemap and redirects were not checked. No redirects are defined.

Shared header, footer and phone content is under the top-level `site` key in `src/cms/content.json`, beside `pageContent`. Confirm that the WWS importer reads it.

## Assets

| Referenced as | Used for |
| --- | --- |
| `/assets/academy-Logo-200x185.webp` | header and footer logo |
| `/assets/basketball_whistle_mesh_sports_97242_1920x1080-Optimised.webp` | home hero `<img>` |

- **Missing:** neither. Both are in `public/assets/` and load in the local render.
- `site-data.json` lists several logo size variants under one filename, and only one file was captured. It appears to be a small variant, so it may look soft in the 107×99 header slot.
- The source `og:image` was not captured, so no Open Graph tags were added.

## Visual QA (repair pass)

Block positions and heights were measured in local Chromium (`scripts/qa.mjs`, output in `recreation/generated/pages/`) and compared with the source boxes in the supplied QA report. The supplied comparison tool was **not rerun**, so its findings are not confirmed closed and there is no new pixel diff.

| Page height (px), source / build | 1440 | 1024 | 640 | 390 |
| --- | --- | --- | --- | --- |
| Home | 2079 / 2078 | 2470 / 2469 | 2354 / 2356 | 2695 / 2697 |
| Contact | 1467 / 1466 | 1422 / 1421 | 1466 / 1468 | 1498 / 1500 |

At these widths the main blocks are within about 2px of the source vertically. Some renders were also checked by eye.

This machine resolves "Arial" to an unrelated display font. The QA script maps it to Liberation Sans for rendering only.

## Differences from the source

1. **Hero is stacked, not layered.** The source puts the title (and, on desktop, the phone button) over the photo. Here they sit on a dark band below a shorter photo. The layout contract allows a negative-margin overlap only once a converter report shows it is honoured, and none exists. This is the most visible difference, and the hero pixel diff will stay high.
2. **Header and hero at 1024.** The supplied report treats them as one source block. Here they are separate sections, with the phone button inside the hero section. Positions match, but the tool may still report section findings there.
3. **1024 px container cap.** At 1440 the source content is about 1280–1296 px wide. The logo, intro box and cards are narrower here, and text wraps differently.
4. **Card overlap dropped.** White cards that straddle the grey/white boundary in the source do not here; the boundary sits at a card edge.
5. **Intermediate widths.** The source changes layout at 401, 480, 768, 1025 and 1200 px; the contract allows 600, 820 and 1024. Expect mismatches at about 480–600, 768 and 1025–1199 px. These were not re-measured.
6. **Large blank areas** in the source are reproduced with padding and margin, partly on plain wrapper `div`s around each `section`. Check that WWS keeps them.
7. The hero crop uses `object-fit: cover` with estimated positions.

## Forms and integrations

- **Enquiry form:** Name\*, Email\*, Enquiry\*, Send. It is a real `<form action="#" method="post">` with no script. **The third-party endpoint is unconfirmed** and no delivery is wired up. The capture shows `method="get"` to `/contact#`, with delivery presumably handled by WebWave script.
- Submitting posts to the current page URL on whatever host serves it. Nothing goes to a third party, and no enquiry is delivered.
- Validation is native `required`, plus `type="email"` (the source field is a text input). It was not tested interactively, and nothing was submitted.
- Links: Blue Card (public Queensland page), `tel:0746421834` (the source href contains spaces), and the two footer credit links.
- The footer email is plain text in the source. Here it is a `mailto:` link with the same appearance.
- Source analytics and WebWave scripts were not recreated.

## Copy retained as found (for the client to review)

- `environment.Registration` (no space), `Ages 5- 12 years`, `10am -11am`, `Referee's`.
- "basktball" and a double space in the meta descriptions.
- The "Powered by WebWave" footer credit, which will be inaccurate once the site moves to WWS.
- Registration is copy only. No online registration workflow exists or was added.

## Build and stack

- `node node_modules/astro/astro.mjs build` does not work: that file does not exist. The CLI is `node_modules/astro/bin/astro.mjs`.
- That CLI refused to run: only Node 20.20.2 is available and Astro requires `>=22.23.4`.
- The local build used Astro's programmatic API, which skips that version check: `node --input-type=module -e "import { build } from 'astro'; await build({});"`. It built 2 pages. **Rebuild on Node 22.23.4 or newer before relying on it.**
- QA on Node 20: `node --experimental-websocket scripts/qa.mjs`.
- Styling is plain CSS in `src/styles/global.css`. Tailwind is installed but not used.

## Import risks and unsupported or unverified items

- The WWS converter check (`check:ingestion`) was not run, and there was no native preview at 1280, 768 or 390.
- The home cards stack at `max-width: 1024px` to match the 1024 screenshot. The WWS desktop canvas is also 1024 wide, so it may stack them on desktop too.
- The stacked contact order relies on `flex-direction: column-reverse`, which the converter may ignore.
- Fonts are system Arial/Helvetica with no font file in the repo, which the contract asks for. Confirm the rendering in WWS.
- Native editability of a headline and image, including save and reopen, is untested.
- Nothing was committed, pushed or published. No existing GitHub repo or WWS draft was checked for.
