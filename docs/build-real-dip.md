# Build a BagIt package and view it in test Omeka

Follow this guide to ingest one real game with hitsave-archiver and browse its DIP in the local test Omeka on port 8088. hitsave-archiver builds and uploads the package; this repo only displays it.

You need three checkouts:

| Checkout | Purpose |
|----------|---------|
| **This repo** (`hitsave-omeka-test`) | Test Omeka + MariaDB |
| [**hitsave-archiver**](https://github.com/hitsave/hitsave-archiver) | Postgres ledger, ClamAV, ingest worker, omeka-catalog |
| [**hitsave-archiver-config**](https://github.com/hitsave/hitsave-archiver-config) (private) | API keys, Wasabi/Moby creds |

## One-time setup

### Set up private config and start the preservation services

Follow [operator-config.md](https://github.com/hitsave/hitsave-archiver/blob/main/docs/operator-config.md) in the archiver repo. It has you source `host.env`, which sets `HITSAVE_PRIVATE_CONFIG`, `HOST_PRESS_MATERIAL`, `HOST_OUTPUT` and related paths.

Then write the archiver's `config/preservation/generated.env` and start Postgres and ClamAV. The
sync script needs Python with PyYAML, so it runs in a container:

```bash
cd ~/hitsave-archiver &&
docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp \
  -v "$PWD:/repo" -v "$(realpath "${HITSAVE_PRIVATE_CONFIG:-../hitsave-archiver-config}"):/private:ro" \
  -e HITSAVE_PRIVATE_CONFIG=/private -w /repo python:3.12-slim-bookworm \
  sh -c 'pip install --quiet --user --disable-pip-version-check pyyaml && python scripts/sync-preservation-config.py' &&
docker compose up -d postgres clamav
```

### Start test Omeka with Wasabi S3

Create the local config files and the S3 config:

```bash
cd ~/hitsave-omeka-test &&
./scripts/ensure-local-config.sh &&
cp -n config/omeka-test/dip-s3.yaml.example config/omeka-test/dip-s3.yaml &&
cp -n config/omeka-test/dip-s3-credentials.yaml.example config/omeka-test/dip-s3-credentials.yaml
```

Edit `dip-s3.yaml` and `dip-s3-credentials.yaml`: fill in the keys of the read-only Wasabi user for Omeka. Then render the module config in a container (the script needs PyYAML), build the image and start the stack:

```bash
docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp \
  -v "$PWD:/work/hitsave-omeka-test:ro" -v "$(realpath ../omeka-dip-viewer):/work/omeka-dip-viewer" \
  -w /work/hitsave-omeka-test python:3.12-slim-bookworm \
  sh -c 'pip install --quiet --user --disable-pip-version-check pyyaml && python scripts/shell/render-dip-s3-config.py' &&
docker compose -f docker-compose.yml -f docker-compose.s3-direct.yml build omeka &&
./scripts/shell/run-omeka-test.sh
```

[dip-wasabi-s3-direct.md](./dip-wasabi-s3-direct.md) explains the S3 setup in detail.

To inspect local bags, you can also mount `$HOST_OUTPUT/bag` at `/dip-output`. Omeka browse reads from Wasabi, not from this mount.

## Ingest and register one game

Run these steps from `~/hitsave-archiver` with `host.env` sourced.

### 1. Describe the game in `game.yml`

```yaml
source_game_folder: /data/press-material/Publisher/GameName
game_key: game-name
omeka_item_title: "Game Name — press and marketing materials"
```

The paths are inside the ingest-worker container, not on the host.

### 2. Ingest the game

```bash
docker compose run --rm ingest-worker /config/preservation/game.yml
```

The ingest-worker writes a BagIt directory under `$HOST_OUTPUT/bag/…` and syncs an unpacked copy to a Wasabi prefix.

### 3. Register the DIP in test Omeka

```bash
docker compose run --rm omeka-catalog game-name /config/preservation/game.yml
```

`omeka-catalog` creates an Omeka item with `omeka_dip_package` media that points at the Wasabi prefix. It uploads no tar file.

## Check the result

- In the Omeka admin, the new item has media with the ingester `omeka_dip_package`.
- On the public item page, the carousel, the lightbox and the file streams load from S3.

[omeka-production.md](./omeka-production.md) explains how production differs from this test stack.
