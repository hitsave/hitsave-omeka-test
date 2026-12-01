# Config contract: which file owns each setting

Each setting of the test stack has one file that owns it, its single source of truth. Check this table before you add a setting or change one, so you edit the owner and not a copy.

## Settings this repo owns

| Topic | File | Notes |
|-------|------|--------|
| Admin, DB, public URL, site slug, batch listing page | **`config/omeka-test/settings.yaml`** (from [`settings.example.yaml`](../config/omeka-test/settings.example.yaml)) | Merged with optional `settings.local.yaml`; [`sync-docker-config.py`](../scripts/shell/sync-docker-config.py) renders it to `generated.env`. Omeka DIP Viewer tuning lives only in the Omeka admin ([omeka-dip-viewer config-contract](https://github.com/hitsave/omeka-dip-viewer/blob/main/docs/config-contract.md)). |
| REST API for **local Python tools** | **`settings.yaml` → `api:`** | `site_slug` / `item_set_title` default from `omeka:` when omitted |
| Prod mirror source | **`config/omeka-test/omeka-prod-source.yaml`** (from example) | `mirror.target_site_slug` should match `omeka.site_slug` |
| Sample item copy | **`config/omeka-test/sample-from-prod.yaml`** | Points at `local.settings` for API identity |

The PHP entrypoints read `/config/settings.yaml`, which Compose bind-mounts. [`ensure-omeka-test-site.php`](../scripts/php/ensure-omeka-test-site.php) creates the site named by `omeka.site_slug`.

## Settings to keep equal across repos by hand

| Field | Test stack SSOT | Archiver uploader SSOT |
|-------|-----------------|-------------------------|
| Site slug | `settings.yaml` → `omeka.site_slug` | [`hitsave-archiver` `config/omeka-catalog.yaml`](https://github.com/hitsave/hitsave-archiver/blob/main/config/omeka-catalog.yaml) → `api.site_slug` |
| Item set title | `omeka.item_set_title` | `api.item_set_title` |
| API base (from Docker on host) | `api.base_url` (`host.docker.internal:8088`) | same file |
| Credentials | Private **hitsave-archiver-config** → `secrets/omeka-api-credentials-local.yaml` | mounted at `/config/secrets/` in archiver Compose |

hitsave-archiver owns the preservation paths and ingest limits; see [its config-contract.md](https://github.com/hitsave/hitsave-archiver/blob/main/docs/config-contract.md).

## Values copied on purpose

| Copy | SSOT | Notes |
|------|------|--------|
| Compose publish port `8088:8080` | `settings.yaml` → `omeka.public_url` | Port in URL must match compose publish |
| `omeka-prod-source.yaml` `mirror.target_site_slug` | `omeka.site_slug` | The mirror scripts don't read `settings.yaml`; keep both equal when you rename the test site |
| Legacy `config/omeka-test/omeka-api.yaml` | **`settings.yaml` `api:`** | Deprecated; [`omeka_settings.py`](../scripts/omeka_settings.py) falls back to it if present |

## Mistakes to avoid

- Hardcoding `hitsave-test` or `8088` in new scripts. Read `settings.yaml` instead, through [`omeka_settings.py`](../scripts/omeka_settings.py) or `sync-docker-config.py`.
- Copying API blocks into `sample-from-prod.yaml`. Point at `local.settings` instead.
- Storing admin passwords in committed YAML. They belong only in the gitignored `settings.yaml`.

See also [build-real-dip.md](./build-real-dip.md) and [omeka-production.md](./omeka-production.md).
