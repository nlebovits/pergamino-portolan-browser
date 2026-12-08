<!-- ops-sync:begin — synced from portolan-sdi/portolan-ops. Edit there, not here. -->
# Portolan agent norms

These rules apply to AI agents working in any portolan-sdi repo. Every downstream repo repeats this text verbatim as a synced block at the top of its own `AGENTS.md`. Repo-specific instructions live below the block and override the canonical rules in that repo only.

Claude Code does not read `AGENTS.md`. Each repo has a one-line `CLAUDE.md` that imports it instead. Put repo-specific instructions in `AGENTS.md`, never in `CLAUDE.md`, which the sync overwrites.

## Ground rules

The [portolan-spec](https://github.com/portolan-sdi/portolan-spec) repo is ground truth for the Portolan specification. The CLI, `rashid`, the registry, and every other tool implement the specification. They are downstream of it. Never describe the CLI as the source of truth. Propose spec changes in portolan-spec.

Before documenting any command, flag, or API, verify it exists in the released tool. A fabricated example persists beyond the session that wrote it.

Every repo uses Apache-2.0 except portolan-browser and portolan-nl-demo, which are ISC forks. See [norms/repos.md](https://github.com/portolan-sdi/portolan-ops/blob/main/norms/repos.md) for the record. Never introduce code under another license without a human decision recorded there.

Never bypass pre-commit hooks or CI gates. Green means green.

Write commits in conventional form. Squash-merge makes the pull request title become the commit message.

## Pull requests and issues

Write every issue and pull request in two layers. The human layer first states what is wrong or missing. It explains why the problem matters and what should happen instead. Someone who did not follow your investigation should understand it in about a minute. The agent layer then provides evidence and implementation detail. It also records constraints, edge cases, and verification.

There is no word limit. A 700-word issue is good when its first 150 words make the outcome obvious. A 150-word issue is bad when it compresses the meaning into prose the reader has to unpack. Optimize for fast comprehension, not for short tickets.

Write them in Simplified Technical English (ASD-STE100). The rules are an output style, `.claude/output-styles/simplified-technical-english.md`, which every repo receives. A hook prints it at session start. Sentences run under 20 words and express one idea. Use the active voice, and use only the infinitive, the imperative, and simple tenses. Use a verb rather than a noun made from a verb. Keep the technical content exactly as precise as it was, and simplify only the language around it. Describe the design as it stands now rather than the approaches you discarded.

The structural contract CI enforces on a pull request:

- The sections `## What changed`, `## Why`, and `## Verification` exist and are not empty.
- The prose references the issue the change resolves, as `#N` or its URL.
- Verification pastes the command you ran and its output in a fenced block under `## Verification`. It identifies the data it read, as a URL or catalog path.
- A change that alters no behavior ticks the waiver checkbox instead. Keep its wording intact because the check matches the phrase "does not alter behavior".

Good evidence shows the fix works against real data. Proving a command exits zero is not enough. Take the failing command from the issue, run it against the same catalog, and show it now succeeds. A wall of pytest output does not count.

Issues follow the same shape. A bug report shows the failure and identifies the data. Write a feature request to show what the current tool cannot do, or what the workaround costs. A task states the outcome and the command that proves it is done.

Each repo uses the org issue template. The language itself is checked before a body is ever filed: `.claude/hooks/writing_check.py` runs on `gh issue create` and `gh pr create`, and reports the specific problems it found. Run `writing_check.py --print-rules` to read the rules. When it is wrong about a line, say so in the body with `<!-- ste-ok: RULE_ID why this is correct -->`. Dependabot is exempt from the CI check.

That check matches words and punctuation, but cannot assess tone or padding. It also cannot assess prose that argues for its own value. Passing proves nothing about how the body reads. Read what you wrote before you file it. Cut sentences that only make the change sound good.

## Documentation

Agents writing or restructuring documentation follow two exemplars named in [norms/docs.md](https://github.com/portolan-sdi/portolan-ops/blob/main/norms/docs.md). [obstore](https://github.com/developmentseed/obstore) demonstrates a concise, human-readable README that delegates to good docs elsewhere. [scaffold-docs-skill](https://github.com/dbreunig/scaffold-docs-skill) shows how to build docs that have a clear human-facing surface, maintain examples via tests so they never drift, and auto-generate API docs instead of duplicating them. Both make documentation easy to maintain and easy to update. Draft top-down with human review between layers. Do not draft a README from a generic template or from memory.

These rules apply to every docs change. Use sentence-case headings without emoji. Use absolute dates like "in July 2026", never "recently". Run every command example against the released tool before you publish it.

## Voice and messaging

Every written artifact follows the prose rules in [norms/prose.md](https://github.com/portolan-sdi/portolan-ops/blob/main/norms/prose.md). Vale checks Markdown and website copy. The writing hook checks the prose in issues and pull requests. Apply the rules while drafting, not as cleanup.

Before drafting substantial public copy like a README, a docs page, or an announcement, fetch and read [norms/prose.md](https://github.com/portolan-sdi/portolan-ops/blob/main/norms/prose.md) and [copy/messaging.md](https://github.com/portolan-sdi/portolan-ops/blob/main/copy/messaging.md) in full. If you cannot fetch them, say so and stop. Write from the actual files, not from memory.

How Portolan is described comes from [copy/messaging.md](https://github.com/portolan-sdi/portolan-ops/blob/main/copy/messaging.md) alone.

## Org-wide facts

The canonical homepage is https://www.portolan-sdi.org/. Canonical URLs live in [copy/urls.md](https://github.com/portolan-sdi/portolan-ops/blob/main/copy/urls.md). Do not hardcode variants.

Community discussion happens in the [Portolan Google Group](https://groups.google.com/g/portolan) and the [Portolan channel](https://cloudnativegeo.slack.com/archives/C0A1JBH9529) in Cloud-Native Geo Slack. Planning happens in [org-level GitHub projects](https://github.com/orgs/portolan-sdi/projects/1).

## Contribution rules

The [AI policy](https://github.com/portolan-sdi/portolan-ops/blob/main/policies/AI_POLICY.md) applies to every contribution. An agent may draft the diff and the pull request body. A human must read, understand, and approve both before review is requested. Agents never open PRs, post comments, or take action in shared spaces without human approval.

Follow the [contributing guide](https://github.com/portolan-sdi/portolan-ops/blob/main/policies/CONTRIBUTING.md) and the [code of conduct](https://github.com/portolan-sdi/portolan-ops/blob/main/policies/CODE_OF_CONDUCT.md).

## Sync discipline

Files between `ops-sync` markers are synced from [portolan-ops](https://github.com/portolan-sdi/portolan-ops). They are overwritten on every sync run. To change one, edit it in portolan-ops, never in place.

One canonical home per fact. If a value like a color, URL, or policy line exists in portolan-ops, link to it rather than copying it.
<!-- ops-sync:end -->

# Repo-specific instructions

<!-- Add instructions for this repo below. The block above is overwritten by
     sync. This file is the only home for repo-specific agent rules: CLAUDE.md
     carries the import and nothing else. -->

This repository is the IDE Pergamino browser. It is a fork of
[portolan-browser](https://github.com/portolan-sdi/portolan-browser) at commit
`9fdf9cb`, and it serves one catalog:
`https://data.source.coop/nlebovits/pergamino-ide/catalog.json`. The catalog
source is [nlebovits/pergamino-ide-catalog](https://github.com/nlebovits/pergamino-ide-catalog).
The license stays ISC.

## Where the customization lives

The files below make this an IDE Pergamino browser. Change these files only.
Keep the rest of the tree equal to upstream, so `git pull upstream main` causes
few conflicts.

| File | Owns |
| --- | --- |
| `config.js` | Catalog URL, title, `es` as the only locale. `footerLinks` is `null`, because `PerFooter` draws the footer. |
| `home.config.js` | The featured keyword, the official site that the demo notice links, the GitHub URL of this browser, the QGIS plugin URL, the hero map (imagery, views, layer styles, legends, credits), and the footer content |
| `widgets.config.js` | Mounts `PerFooter` at the upstream `footer-start` hook |
| `src/locales/es/custom.json` | "Capa", "Categoría" and "Archivo" in place of the STAC nouns, the 39 keys missing from upstream `es`, and the `pergamino.*` strings |
| `src/theme/variables.scss` | The `$per-*` palette from the approved home design, and Chivo with Chivo Mono |
| `src/theme/custom.scss` | Page-wide styles that use those variables: headings, cards, buttons, the footer rule |
| `index.html` | `lang="es"`, favicons, the Chivo link, meta tags |
| `public/pergamino/` | The white and the dark municipal logo, and the favicons from pergamino.ar |
| `src/components/PerHeader.vue` | The white header bar: logo, wordmark, the catalog statistics, and a GitHub link. Under it, the yellow demo strip and the thin gradient rule. It has no navigation, because the site is one page. It replaces the upstream `.site` row. |
| `src/components/PerHome.vue` + `src/utils/perHome.js` | The home view: hero with search, featured layers, the category browser with the source filter, and the band with QGIS, Python and DuckDB tabs. The Python and DuckDB examples read the Parquet file of the first layer on view. |
| `src/components/PerHeroMap.vue` + `src/utils/perTileCache.js` | The map of the hero. It draws the ortho overview COG of `imagenes/ortofotos_10cm_2022` under the 3D buildings of `catastro/edificaciones_automaticas`. It has no animation, and only a drag moves it. `perTileCache.js` keeps its PMTiles reads in Cache Storage, so a second visit fetches only the archive header. |
| `src/components/PerLayerTile.vue` | One layer tile, for the featured row and the category grid |
| `src/components/PerFooter.vue` | The Municipalidad contact and the link columns. A link with an `icon` shows the brand mark of its social network. |
| `tests/unit/perHome.spec.js`, `tests/unit/perTileCache.spec.js` | Unit tests for the home accessors and the tile cache |
| `basemaps.config.js` | `MAP_CONSTRAINTS`, from the bbox of `limites/partido_pergamino` |
| `verify-pergamino.mjs` | Browser checks at desktop and mobile size |
| `.github/workflows/deploy-demo.yml` | Publishes the site to GitHub Pages on each push to `main`. A manual run publishes `main` again. |

Brand values have one home, the `$per-*` variables in `variables.scss`. Do not
put a hex literal in a component. Map colours are data styles, so they live
with the layers in `home.config.js`.

These upstream files carry small supporting edits:

- `src/StacBrowser.vue` mounts `PerHeader` in place of the `.site` row, and
  hides the title row on the root.
- `src/views/Catalog.vue` mounts `PerHome` on the root, hides the root
  description column and the stock grid there, and names an all-collection
  grid "Capas".
- `src/components/maps/MapMixin.js` spreads `MAP_CONSTRAINTS` into the map.
- `src/components/maps/StacMapLayer.js` draws a COG inside the MapLibre style
  (deck.gl interleaved), under the first style layer. A mask such as
  `mascara` then covers it. It exports `cogLayerProps` and `loadDeckDeps` for
  the hero.
- `src/utils/renders.js` draws nothing for an empty tile of a sparse COG.
- `src/utils/portolanStyles.js` exports `dataMinZoom`. `src/components/MapView.vue`
  shows `src/components/maps/ZoomInControl.vue` when the map is below it, and
  stops when the page changes while the assets load. `src/views/Item.vue`,
  `src/views/Catalog.vue` and `src/theme/page.scss` place that note under the
  header. `src/locales/en/texts.json` has its English text.

## Rules for this repository

- Never edit the catalog from here. Report a catalog defect in
  pergamino-ide-catalog.
- Never key browser behavior to a collection id. The home view reads
  categories, layers, sources, thumbnails and featured layers from the catalog
  at run time. The one exception is the hero map: `home.config.js` names the
  collections it draws. When one of them is missing, its view shows the
  imagery only.
- Featured layers carry the keyword in `home.config.js` (`destacado`) in their
  catalog `keywords`. Tag them in pergamino-ide-catalog.
- The design is light only, with no theme toggle. The yellow to pink gradient
  appears only as the thin rule under the header and over the footer. Use
  text labels, not icon sets. The exceptions are brand marks: the GitHub link
  in the header and the social networks in the footer.
- Fix defects here. Mention an upstream-wide defect in one line in your
  report. Do not stop to ask about upstream.
- The approved mock is the spec. Compare a screenshot of the result with it
  before you report.

## Verify a change

```bash
npx serve ../pergamino-ide-catalog/catalog --cors -l 8081 &
SB_catalogUrl=http://localhost:8081/catalog.json \
  node_modules/.bin/vite --port 8080 --strictPort &
pnpm run lint
pnpm run test:unit
CATALOG_URL=http://localhost:8081/catalog.json \
  node verify-pergamino.mjs
```

To test the featured section before the catalog tags a layer, name collection
paths in `VERIFY_FEATURE`. The script adds the keyword in its own browser only:

```bash
CATALOG_URL=http://localhost:8081/catalog.json \
  VERIFY_FEATURE=demografia/icv,catastro/edificaciones_automaticas \
  node verify-pergamino.mjs
```

A `CATALOG` line in the output is a catalog finding. It does not fail the run.
