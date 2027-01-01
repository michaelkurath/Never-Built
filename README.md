# NEVER BUILT for TRMNL

**One unrealised future, every refresh.**

A rotating museum of real proposals for buildings, vehicles, and inventions that never became reality. Each exhibit shows the ambition, development stage, why it stayed unbuilt, and what survives.

Adapted from [GOODBYE](https://github.com/michaelkurath/TRMNL-Goodbye) at commit `63f7b5d59b2be6b096d42b41b78929d9d8e20621`. Retains the four responsive layouts, category filter, unchanged Saved State rotation algorithm, website, candidate review system, and device-render workflow. Editorial data, artwork, branding, and display fields are replaced.

## Live collection

| Live exhibit | Proposal period | Development stage |
| --- | --- | --- |
| The Illinois | 1956 | Proposal |
| Ford Nucleon | 1958 | Non-working scale model |
| Project Orion | 1958–1965* | Conventional-explosive test hardware |
| Boeing 2707 | 1966–1971* | Mock-up |
| Fun Palace | 1961–1974 | Proposal |
| Project Daedalus | 1973–1978 | Design study |
| VentureStar | 1997–2001* | Design study |
| Tatlin’s Tower | 1919–1920 | Scale model |
| OWL 100-metre Telescope | 1998–2005 | Design study |
| X-20 Dyna-Soar | 1959–1963* | Partial build |
| Rockwell X-30 | 1986–1994 | Tunnel model |
| Manned Orbiting Laboratory | 1963–1969 | Test hardware |
| Sea Dragon | 1962–1963 | Design study |
| Project Habbakuk | 1942–1943 | Prototype test |

Live exhibits have monochrome artistic interpretations in 4:3 and 2:1 exports. These are illustrative reconstructions, not archival photos or exact technical drawings. Whole subjects are preserved with white padding.

Thirteen separate candidates remain in the [research queue](data/candidates.json), including the new Gordon Strong Automobile Objective proposal (23/25). Candidates stay outside the live rotation and website until promoted. Ratings are provisional editorial judgements; models, drawings, exhibition material and partial tests are explicitly distinguished from completed projects.

## The museum collection

[Install NEVER BUILT on TRMNL](https://trmnl.com/recipes/never-built-498879) · [Explore the companion website](https://michaelkurath.github.io/Never-Built/)

Discover the other independently installable recipes in the same illustrated museum collection:

- [STILL HERE](https://trmnl.com/recipes/still-here-498915) — Unexpected survivors.
- [GOODBYE](https://trmnl.com/recipes/goodbye-467205) — Things we have lost.
- [BUILT](https://trmnl.com/recipes/built-543792) — How engineering made landmarks real.

## Choose exhibits

Set **Exhibit rotation** to **My Selection** and open **Choose exhibits**. Copy your selection from the catalogue picker and paste it into **My exhibits**. A single title stays on screen. Several titles use the normal refresh and rotation rules. Your selection can span categories. **Full Collection** is the default, and it also applies when no selected titles are available. Choose **Frame** under **Display edition** to use **My Frame exhibits**, which lists exhibits with both colour orientations. The companion website marks those titles as Frame-ready.

## TRMNL Frame

Seven exhibits have separate 16:9 landscape and 9:16 portrait colour illustrations. **Artwork only** is the default, with an optional title. **Caption overlay** adds a short exhibit label in the upper-right corner. Exhibits awaiting colour artwork use the grayscale fallback. [Frame artwork workflow](docs/IMAGE_WORKFLOW.md)

## TRMNL setup

1. Open the existing NEVER BUILT recipe master (`498879`) in TRMNL.
2. On its GitHub sync card, import the latest changes from this repository. Leave the repository folder blank; the plugin files are in `src/`.
3. Verify the polling URL, Node serverless transform, shared markup, four layouts and category field were imported. Enable Saved State for the transform.
4. Force Refresh and review the preview. Choose all categories or one category; Clear Saved State restarts the rotation.

GitHub → TRMNL import is manual. Saving an empty plugin before importing sends its empty settings back to GitHub. Import the repository configuration first.

For a separate installation, create/import a new plugin and use its own ID instead of `498879`.

The settings preserve NEVER BUILT’s installation ID. No GOODBYE installation ID, API key, or device binding is included. Empty category selections fall back to the full catalogue.

## Payload-efficient Serverless selection

TRMNL polls a tiny [`data/poll.json`](data/poll.json) manifest rather
than the full [`data/trmnl.json`](data/trmnl.json) collection.
The Node Serverless transform fetches the entire catalogue, chooses
one exhibit based on category and Saved State, and returns only its
display fields and rotation history. This avoids the polling payload
limit when new exhibits are added. The companion website continues to
use the full catalogue directly.

If the catalogue fetch fails, the refresh errors rather than silently
advancing the saved rotation. GitHub-to-TRMNL import remains manual:
sync the changed polling URL and transform in the recipe master.

## Checks and preview

```sh
node scripts/validate-data.js
node scripts/validate-candidates.js
node scripts/validate-assets.js
node scripts/test-transform.js
node scripts/test-catalogue.js
node scripts/build-website.js
```

Device previews use Ruby, Firefox, ImageMagick and `trmnl_preview` 0.34.0: run `trmnlp lint` and `trmnlp serve`. GitHub Actions renders all four layouts on OG (800×480), X landscape (1872×1404), and X portrait (1404×1872). Artifacts: `never-built-render-previews-0` and `never-built-render-previews-1`; `never-built-render-previews-empty` checks missing transform selection with a populated catalogue. The render fixture pins each of the two newest live exhibits and serves local artwork, so pull-request previews do not depend on unreleased images already existing on main.

## Data and website

[data/trmnl.json](data/trmnl.json) contains live exhibits; [data/candidates.json](data/candidates.json) holds the queue. Fields: `proposal_period`, `proposal_year`, `stage`, `caption`, `why_unbuilt`, `what_remains`, source metadata and qualified notes. Artwork metadata is `ai_artistic_reconstruction`.

The reused website has live counts, sources, category filters, deep links, Today and Random controls, and artwork labels. `node scripts/build-website.js` assembles `_site/`; serve it locally. The Pages workflow publishes the same build. For a new repository, first enable **Settings → Pages → Source: GitHub Actions**; the workflow token cannot enable Pages itself.

See [editorial process](docs/EDITORIAL_PROCESS.md), [source review](docs/STARTER_REVIEW.md), [image workflow](docs/IMAGE_WORKFLOW.md), and [roadmap](ROADMAP.md).

## License

[LICENSE.md](LICENSE.md): CC BY 4.0 and TRMNL Community Plugin terms. Original and adapted work by Michael Kurath.

Latest collection update: **44 live exhibits and 13 candidates**. Crystal Heights is exhibit 044; new candidate Pittsburgh Point Park Civic Center scored 21/25. See [15 November review](docs/PROMOTION_2026-11-15.md).


30 October update: NEWTON'S CENOTAPH (028) promoted; new candidate CARDIFF BAY OPERA HOUSE (23/25). Source and artwork record: [review](docs/PROMOTION_2026-10-30.md).

31 October update: CARDIFF BAY OPERA HOUSE (029) promoted; new candidate THE PEAK (21/25). Source and artwork record: [review](docs/PROMOTION_2026-10-31.md).
