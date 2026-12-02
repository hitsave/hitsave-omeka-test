# HitSaveArchive theme: discovery hub and family chrome (1+4)

This spec describes the HitSaveArchive Omeka S theme, a Foundation overlay that [archive.hitsave.org](https://archive.hitsave.org) and the local test site both run. Read it before you change the theme's layout, homepage blocks or colors. The theme source lives in [hitsave-archive-theme](https://github.com/hitsave/hitsave-archive-theme); this repo builds it into the test image and deploys it to production.

## Goals

The name "1+4" comes from the two design tracks the theme combines:

| Track | Intent |
|-------|--------|
| **1 — Discovery hub** | Homepage orients visitors: search, thematic entry points, featured/recent material. |
| **4 — Family chrome** | Header/footer align with [hitsave.org](https://hitsave.org) and [preserve.games](https://preserve.games); archive reads as “the vault.” |

The theme keeps production's Omeka settings: the homepage page `intro`, the navigation to press material and the support links (see the local mirror output after `pull-omeka-prod-mirror.py`). It adds the shared header and footer and a citation box on item pages.

## Page layout

```text
┌─────────────────────────────────────────────────────────────┐
│ Family bar: Hit Save! | Preserve Games | The Archive (here) │
├─────────────────────────────────────────────────────────────┤
│ Site title + Omeka nav (dropdown) + search                  │
├─────────────────────────────────────────────────────────────┤
│ [Homepage only] Hero + search                               │
│ Collection tiles (Press, Magazines, VHS, …)                 │
│ Featured / recent row (optional HTML or browse block)       │
├─────────────────────────────────────────────────────────────┤
│ Main content (pages, items, browse)                         │
├─────────────────────────────────────────────────────────────┤
│ Mission footer (theme setting) + family links + donate      │
└─────────────────────────────────────────────────────────────┘
```

Item pages use the theme's default resource page blocks; production sets none of its own (main column: `mediaEmbeds`, `values`, `itemSets`, `sitePages`, `mediaList`, `linkedResources`; see [omeka-production.md](./omeka-production.md)). The theme adds a "Cite this record" box when `dcterms:identifier` holds an ARK.

## Omeka configuration

### Theme source and build

- **Name:** `HitSaveArchive`, a fork of the open-source Foundation S theme plus an overlay. The Foundation S version is pinned in `FOUNDATION_S_GIT_REF` in hitsave-archive-theme.
- **Docs and license:** `README.md` and `COPYING.md` in hitsave-archive-theme.
- **Build:** this repo's `Dockerfile` clones Foundation at `FOUNDATION_REF` (default `v1.5.3`) and runs hitsave-archive-theme's `scripts/build-hitsave-archive-theme.sh` while building the `omeka-test` image.
- **Upstream checks:** when Foundation S releases a new version, run `./scripts/check-foundation-theme-upstream.sh` in hitsave-archive-theme.
- **Test mirror:** `mirror.target_theme: HitSaveArchive` in `config/omeka-test/omeka-prod-source.yaml`.

The family URL defaults live in `config/archive-theme.yml` and in the theme settings (`hitsave_org_url`, etc.).

### Homepage recipe (`intro` or a replacement page)

Build the homepage from site page blocks; no custom module is needed:

1. **HTML block: hero**
   - H1: the site title or "Hit Save! Archive".
   - One short line on video game preservation.
   - A link to site search: `/s/{slug}/item` or the search form anchor.

2. **Browse preview or HTML block: collection tiles.** Use this markup; `hitsave-archive.css` styles the classes:

   ```html
   <div class="hitsave-tiles grid-x grid-margin-x small-up-1 medium-up-2 large-up-3">
     <a class="hitsave-tile cell" href="/s/start/page/press-material">
       <span class="hitsave-tile__label">Press &amp; marketing</span>
       <span class="hitsave-tile__hint">Flyers, ads, pack-in art</span>
     </a>
     <!-- more tiles: magazines, VHS, software, … -->
   </div>
   ```

3. **Optional:** an item-with-media block or a "recent items" browse block for a carousel row.

On the test stack, replace `start` with `hitsave-test`.

### Navigation

Mirror production's order: external links first (get involved, support), then in-site pages (press material), then filtered browse links (such as a VHS fulltext search).

### Theme settings (site admin → Theme)

| Setting | Prod-oriented value |
|---------|---------------------|
| `nav_layout` | `dropdown` |
| `footer` | Non-profit mission line (see mirror YAML) |
| `hitsave_*` URLs | From `config/archive-theme.yml` |

### "Cite this record" on item pages

When Ark and Common write `dcterms:identifier` as `ark:/78322/…`, the theme shows:

- the persistent ARK string;
- a permalink to the item page;
- a suggested citation line: title, Hit Save! Archive, ARK.

DIP file URLs belong to the module (`OmekaDipViewer` plus its ARK route). While ARKs are active, the public theme must not link `/omeka-dip/file/…`.

## Colors

The palette follows the hitsave.org Ghost theme: teal-forward and multi-color, not brown or gold.

- Teal: `#00BEC1` (primary buttons/links)
- Purple: `#6d327c`, green: `#32b37b` (hub gradient + tile accents)
- Page gray: `#F4F4F4`, chrome/footer: `#222228` / `#1c1c22`
- Footer top: purple → teal → green stripe

See `asset/css/hitsave-archive.css` in hitsave-archive-theme and `config/archive-theme.yml` here.

## Deploy to production

Production runs HitSaveArchive. To deploy a new build, run `scripts/shell/deploy-hitsave-archive-theme-mario.sh` from this repo; its header comment documents the steps, `--diff`, `--preflight` and `--rollback`. Run `--diff` first, because production may carry fixes that were never built from git. After a deploy, re-apply the theme settings from the mirror and refresh the homepage blocks as in the recipe above if they changed.

Root ARK URLs (`/ark:/78322/…` without `/s/start/`) depend on Clean URL and routing on production, not on this theme.

## References

- Collection-first hubs: V&A Explore, the Cooper Hewitt collection, Digital Commonwealth.
- Omeka peers with block-based homepages on Foundation-like layouts: Nebraskaland, Library Theme.
