# hitsave-omeka-test

hitsave-omeka-test runs a local Omeka S on port 8088 so HitSave admins can check archive changes before they reach production. The stack carries the HitSaveArchive theme, the OmekaDipViewer module and scripts that mirror production's site settings.

This repo doesn't ingest anything. Ingest and DIP catalog registration run only from [hitsave-archiver](https://github.com/hitsave/hitsave-archiver), through `docker compose` and its `omeka-catalog` service, which then registers items in this Omeka.

## Checkout layout

The scripts expect the three repos side by side:

```text
~/hitsave-archiver/           # run ingest + Omeka catalog register (omeka-catalog) here; *.example templates live here
~/hitsave-archiver-config/    # your secrets (copy from archiver examples — see operator-config.md)
~/hitsave-omeka-test/         # this repo; config/omeka-test/*.example for Omeka admin/DB
```

For the private config, follow [operator-config.md](https://github.com/hitsave/hitsave-archiver/blob/main/docs/operator-config.md) in hitsave-archiver.

## Start the test stack

```bash
git clone https://github.com/hitsave/hitsave-omeka-test.git &&
cd hitsave-omeka-test &&
./scripts/ensure-local-config.sh &&
./scripts/shell/run-omeka-test.sh
```

When they are missing, `ensure-local-config.sh` creates `settings.yaml`, `database.ini`, `omeka-prod-source.yaml` and `sample-from-prod.yaml` in `config/omeka-test/` from their `.example` templates. Edit them before use.

To ingest a real game in hitsave-archiver and browse its DIP in this Omeka, follow [docs/build-real-dip.md](docs/build-real-dip.md).

## Mirror production settings

1. Make sure `config/omeka-test/omeka-prod-source.yaml` exists. `ensure-local-config.sh` copies it from `omeka-prod-source.yaml.example`, and Git ignores it.
2. Fill in the read-only API credentials from hitsave-archiver-config.
3. Run the mirror:

```bash
./scripts/shell/sync-omeka-prod-mirror.sh
```

## Rules for Cursor agents

`.cursor/rules/` holds glob rules for Cursor agents. They cover when an Omeka image rebuild is needed and when a bind-mounted DIP module is enough, and they name `config/**` as the single source of truth for settings.

## Docs

- [docs/config-contract.md](docs/config-contract.md): which YAML file owns which setting.
- [docs/build-real-dip.md](docs/build-real-dip.md): ingest a game in hitsave-archiver and register it in this Omeka.
- [docs/dip-wasabi-s3-direct.md](docs/dip-wasabi-s3-direct.md): let OmekaDipViewer read bags from Wasabi S3.
- [docs/omeka-production.md](docs/omeka-production.md): how production differs from test, ARKs and visibility.
- [docs/archive-theme-1plus4.md](docs/archive-theme-1plus4.md): layout spec for the HitSaveArchive theme.

## Related repos

| Repo | Role |
|------|------|
| [hitsave-archiver](https://github.com/hitsave/hitsave-archiver) | BagIt ingest, Omeka catalog registration |
| [omeka-dip-viewer](https://github.com/hitsave/omeka-dip-viewer) | DIP browse module (baked into Omeka image) |
| [hitsave-archive-theme](https://github.com/hitsave/hitsave-archive-theme) | Foundation overlay theme |

## License

Copyright 2026 Hit Save! Licensed under the [Apache License, Version 2.0](LICENSE).
