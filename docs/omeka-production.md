# Omeka production and test: DIP viewer, ARKs, visibility

This doc records how production Omeka at [archive.hitsave.org](https://archive.hitsave.org) is set up, how OmekaDipViewer ingest should behave there, and how the local hitsave-omeka-test stack differs. Read it before you change ARK settings, item visibility or the DIP viewer on either stack. It complements this repo's [README.md](../README.md) and the hitsave-archiver preservation docs.

## How production differs from test

| | Production | Test (this repo) |
|---|------------|----------------------|
| URL | https://archive.hitsave.org | `config/omeka-test/settings.yaml` → `omeka.public_url` (e.g. `http://127.0.0.1:8088`) |
| Site slug | `start` | `hitsave-test` (configurable) |
| DIP browse | One **OmekaDipViewer** package per game (Wasabi S3 BagIt) | Same module; S3 overlay in test |
| ARKs | **Ark** module active | **Common + Ark** in test image (Ark 3.5.17; prod 3.5.15), NAAN **78322**, internal ids; resolver URL **`/s/{site_slug}/ark:/…`** (prod serves **`/ark:/…`** at host root) |

To copy production's theme, navigation and resource page template into test, run `scripts/shell/pull-omeka-prod-mirror.py` and then `scripts/php/apply-omeka-prod-mirror.php`. They write to the gitignored `config/omeka-test/mirror/`. Copy `omeka-prod-source.yaml.example` first.

## Persistent identifiers (ARKs)

An ARK is a persistent identifier of the form `ark:/78322/9677`, where 78322 is Hit Save!'s NAAN (its number as an assigning authority) and 9677 is the Name of one record. Hit Save! explains its ARKs to the public on the [Identifiers](https://archive.hitsave.org/s/start/page/identifiers) site page (`ark:` prefix → [arks.org](https://arks.org)).

### Modules on production

These modules were checked through the production API (read-only):

- **[Ark](https://gitlab.com/Daniel-KM/Omeka-S-module-Ark)** by Daniel Berthereau, v3.5.15, active. It creates and resolves ARKs, stores them in metadata and registers the `/ark:/…` routes.
- **[Common](https://gitlab.com/Daniel-KM/Omeka-S-module-Common)**, which Ark requires. Ark checks the minimum version at install.
- **[Clean Url](https://gitlab.com/Daniel-KM/omeka-s-module-CleanUrl)**, active. It provides optional clean URLs for SEO and often runs alongside ARKs.

The Omeka REST API doesn't expose the Ark module's settings. Configure them in Admin → Modules → Ark → Configure, or inspect `omeka_settings` and the module config on the server.

### Names come from internal IDs, not NOID

Production uses the Omeka resource ID as each ARK's Name. It doesn't use the Ark module's NOID name generator or its NOID storage backend (`files/arkandnoid`, LMDB/XML templates, check digits, etc.). NOID was tried early on but never worked reliably here.

The matching Ark settings are:

- **Name processor for resource:** Internal resource id (`ark_name` = `internal`), not Noid.
- **NAAN:** 78322 (Hit Save! assigning authority).
- **Property:** `dcterms:identifier` (`ark_property`).

### Identifier format in production

| Resource | Example | Notes |
|----------|---------|--------|
| Item | `ark:/78322/9677` | Name segment = Omeka `o:id` |
| Item set | `ark:/78322/1459` | e.g. Press and Marketing Materials |
| Media (native attachment) | `ark:/78322/9677/9678` | One **component** level: Omeka media id under item **9677** |
| DIP file | `ark:/78322/6282/198/f1` | **Component path** under item Name **6282** (see below) |
| DIP derivative | `ark:/78322/6282/198/f1.access` | **Variant path** after the file component (thumbnail, stream, etc.) |

Each item carries its ARK as a literal in `dcterms:identifier`. Production serves the public NAAN policy page at [https://archive.hitsave.org/ark:/78322](https://archive.hitsave.org/ark:/78322).

### Qualifiers: component paths and variants

Hit Save follows the [ARK Alliance identifier concepts](https://arks.org/about/identifier-concepts-and-conventions/). After NAAN/Name, an ARK can carry optional qualifiers. The name mapping authority (NMA), here `archive.hitsave.org`, reads a qualifier as an entry point into the record; a qualifier is never a second minted Name.

Hit Save uses two qualifier mechanisms from the [ARK spec](https://arks.org/assets/documents/2024/ark_spec_39.pdf):

| Mechanism | Separator | Use on Hit Save |
|-----------|-----------|-----------------|
| **Component path** | `/` | Containment: item → DIP package (media) → logical file inside the BagIt `data/` tree |
| **Variant path** | `.` | Same logical file, different delivery: original bytes vs thumbnail vs streaming access copy |

The Name is always the Omeka item `o:id`, the game or accession record. Never mint separate Names for DIP files.

Canonical examples, in the classic spelling (the modern `ark:78322/6282/198/f1` is equivalent):

| Intent | ARK | Resolves to (target behaviour) |
|--------|-----|----------------------------------|
| Cite the game | `ark:/78322/6282` | Item show page |
| Cite a file inside the DIP | `ark:/78322/6282/198/f1` | OmekaDipViewer file **f1** on DIP media **198** (same bytes as `/omeka-dip/file/198/f1`) |
| Stream / access copy | `ark:/78322/6282/198/f1.access` | Same as `?variant=access` today |
| Thumbnail (when exposed) | `ark:/78322/6282/198/f1.thumbnail` | Derived preview, not a new component |

Component path rules:

- The `{dip_media_id}` segment is the Omeka media row of the package (`omeka_dip_package`).
- The `{file_key}` segment is the stable key from `metadata/inventory.json`, the same key as in `/omeka-dip/file/{media_id}/{file_key}`.
- Native file media on an item use a single component: `ark:/78322/{item_id}/{media_id}`.

Variant path rules:

- A variant is a suffix on the deepest component, joined with `.`, never an extra `/` level.
- Variant names are operational, and the NAAN doesn't reassign them: `access`, `thumbnail` and future derivatives such as `poster`. Document each one on the Identifiers or NAAN policy page once it is exposed.
- For citable links to derivatives, prefer ARK variants over query strings. `?variant=access` stays a valid HTTP shortcut until ARK resolution is implemented.

Two things Hit Save never does:

- Mint a new ARK Name per file inside a DIP. That would split the file's identity from its item.
- Encode thumbnails or transcodes as extra `/` components. They are variants of the same file component.

### Implementation status

OmekaDipViewer 0.3.20 and later registers a site route for the DIP component path, alongside Daniel-KM's Ark module:

`{public_url}/s/{site_slug}/ark:/78322/{item_id}/{dip_media_id}/{file_key}[.{variant}]`

For example, on the test stack `http://127.0.0.1:8088/s/hitsave-test/ark:/78322/201/202/f0` returns the bytes of `screenshot.jpg`, the same as `/omeka-dip/file/202/f0`. Variants use the ARK variant suffix, such as `…/f2.access` for a streaming copy.

Production still serves `/ark:/…` at the host root, while test uses the `/s/{site_slug}/ark:` prefix until its root routing matches production. The Ark module still resolves item ARKs and single-segment media ARKs; files inside a package use the four-segment path above, not a second minted Name.

### Resolution

- **Local NMA:** `https://archive.hitsave.org/ark:/78322/{name}` → item (or item set) show page; extended qualifiers → item page, file stream, or redirect (when implemented).
- **Global resolver:** `https://n2t.net/ark:/78322/{name}` redirects through [arks.org](https://arks.org) to `archive.hitsave.org` (verified for sample items). The resolver must forward full qualifier strings to the NMA unchanged.

### When the Ark module assigns ARKs

The Ark module hooks `api.create.post` and `api.update.post` on items, media and item sets. When `dcterms:identifier` holds no ARK yet, the module mints one (`addArk` in Ark's `Module.php`). It never overwrites an existing ARK.

For agent ingest through hitsave-archiver's `scripts/register-dip-omeka-api.py`, this means:

- Never send `dcterms:identifier` with `ark:/78322/…` from the uploader. The item ID is unknown until after the create, and on production the module should mint the ARK.
- After a successful `POST /api/items` on production with Ark active, expect `dcterms:identifier` = `ark:/78322/{new_item_id}` on read-back.

### Checklist: DIPs and ARKs on a production-like environment

1. Install Common and Ark on any new environment that must behave like production. The test mirror doesn't need them, but they help.
2. Match production: NAAN 78322, name processor `internal`, property `dcterms:identifier`.
3. Confirm that the n2t and NAAN registration still point at `archive.hitsave.org`.
4. Create one DIP item per game, which gets one ARK. After ingest, check `https://archive.hitsave.org/ark:/78322/{id}`.
5. When resolver support ships, document the DIP component and variant qualifiers on the public Identifiers page. Until then, keep HTTP `/omeka-dip/file/{media_id}/{file_key}` as the operational URL.
6. Implement qualifier resolution: `/{dip_media_id}/{file_key}[.{variant}]` → DipViewer, with item-level visibility (see the next section).

## Item and media visibility on production

Omeka S stores `o:is_public` separately on each item and each media record. Core Omeka has no setting that makes media inherit the item's visibility.

### Intended policy

- New ingest items start private. The test stack sets this with `api.default_is_public: false` in `config/omeka-test/settings.yaml`, and the archiver uploader with `config/omeka-catalog.yaml`. Agent catalog registration on production follows the same rule.
- Catalogers control visibility on the item. They shouldn't need a separate "hide this DIP media" step when the whole item is a draft or published.
- When an item is published, its DIP media should be public too, so the site carousel, the file tree and the `/omeka-dip/file/…` streams work for anonymous visitors.

### What ingest does today

hitsave-archiver's `scripts/register-dip-omeka-api.py` sets the same `o:is_public` on the item and on the DIP media row. It creates both through API JSON, without a file upload.

OmekaDipViewer's `DipFileController` serves a DIP file when either the media or its item is readable. A public item with private DIP media therefore still streams its files.

### Gap to close

The admin "Make public" action on an item doesn't update the item's media. A listener in OmekaDipViewer, or an ops procedure, should sync the DIP media's `o:is_public` when the item changes.

## OmekaDipViewer (DIP browse)

- **Module:** [`omeka-dip-viewer`](https://github.com/hitsave/omeka-dip-viewer), installed as `modules/OmekaDipViewer`. Its ingester is "DIP package (browse in place)", with the `omeka_dip_package` renderer.
- **Indexing:** the module indexes files from `metadata/inventory.json` on Wasabi and streams payload bytes from the bag prefix.
- **Site layout:** production uses the HitSaveArchive theme's default item page blocks (see below). The viewer renders each package where the theme's `mediaEmbeds` block puts it, at the top of the main column; `dip-layout.js` moves a single package's file tree into a right column, and an item with several packages gets one "Package N of M" section each, with its file tree beside it.
- **Module upgrades:** after code changes, bump the version in the module's `config/module.ini` and run `scripts/php/ensure-omeka-dip-viewer-upgrade.php`. The script syncs the DB version and clears OPcache.

Production sets no resource page blocks of its own, so item pages use the theme's defaults from `theme.ini`. In the `main` region, in this order: `mediaEmbeds`, `values`, `itemSets`, `sitePages`, `mediaList`, `linkedResources`. Each media renders inside a `div.media-render`. The test site uses the same defaults: `scripts/php/omeka-site-theme-lib.php` sets no blocks and clears any stored override. Test item page changes in this layout.

Omeka's API doesn't expose theme settings, so the production pull can't read the blocks. Check them against production's live item markup instead. Until 2026-12-02 the pull and the test bootstrap hard-coded a custom `mediaList` layout (`full_width_main`/`main`/`right`) that production never had. Viewer 0.5.28 worked on the test site but broke on production because of it.

## Ingest configuration files

| File | Purpose |
|------|---------|
| `config/omeka-test/settings.yaml` | SSOT for test stack; `api:` block for REST tools (see [config-contract.md](./config-contract.md)) |
| `config/omeka-test/omeka-prod-source.yaml` | Read-only prod mirror source (copy from `omeka-prod-source.yaml.example`; gitignored) |
| hitsave-archiver `config/omeka-catalog.yaml` | omeka-catalog container (keep aligned with test `settings.yaml` `api:` / `omeka:`) |
| hitsave-archiver `config/preservation/ingest.yaml` | Worker / ledger; not Omeka-specific |

The Press and Marketing Materials item set has `o:id` 1459 on production. The test stack finds it by the title in `settings.yaml` (`omeka.item_set_title` or `api.item_set_title`).

## Related scripts

| Script | Role |
|--------|------|
| `scripts/shell/run-omeka-test.sh` | Build/start test Omeka, install/upgrade OmekaDipViewer |
| `scripts/php/ensure-omeka-dip-viewer-upgrade.php` | DB version sync + orphan module cleanup |
| `scripts/php/apply-omeka-prod-mirror.php` | Apply mirrored pages/theme; **replaces** pages by slug (avoids duplicate blocks on re-run) |
| `scripts/shell/pull-omeka-prod-mirror.py` | Pull site/pages/template from prod API into gitignored `config/omeka-test/mirror/` |
