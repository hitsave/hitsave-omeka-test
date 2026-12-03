# Wasabi S3 for OmekaDipViewer

OmekaDipViewer reads unpacked BagIt packages straight from Wasabi through the S3 API (`DipS3ObjectStore`). This guide sets up the buckets and keys for that, and connects the test Omeka to them.

## Keep catalog bytes in their own bucket

Keep the preservation and incoming bucket (`hitsave-incoming`: submissions, dumps, experiments) apart from the buckets whose DIP bytes Omeka serves:

| Bucket | Typical prefixes | Writers | Readers |
|--------|------------------|---------|---------|
| `hitsave-dumps` | `dumps/` | ingest-worker (`wasabi.buckets.dumps`) | staff tools |
| `hitsave-press-material` | `press-material/` | ingest-worker (`wasabi.buckets.press_material`) | OmekaDipViewer |

To set up a new catalog bucket:

1. In the Wasabi console, create the bucket in `us-east-2` (match the region in `ingest.yaml`). Turn on default encryption and block public access: Omeka uses API keys, not public ACLs.
2. Give the archiver write access. Either extend the existing IAM user policy with `List/Get/Put` on the new bucket, or create a writer key on the archiver host.
3. In `hitsave-archiver/config/preservation/ingest.yaml`, set `wasabi.buckets.press_material` and `wasabi.buckets.dumps`. Both are required; there is no fallback bucket.
4. Give Omeka its own read-only Wasabi user (`wasabi-omeka-read.yaml` for production Omeka; the JSON policy is in the ops docs). Never reuse the archiver's ingest keys.
5. Configure Omeka as in the next section. The bucket name must match where the archiver uploads press bags (`wasabi.buckets.press_material` in the archiver's `ingest.yaml`).
6. After a bucket change, reset the ledger and upload the packages again, so the preflight check hits the right bucket.

## Connect test Omeka to Wasabi

1. Copy and edit these two files. Git ignores both copies.

   - `config/omeka-test/dip-s3.yaml.example` → `dip-s3.yaml` (`bucket`, `endpoint`, `region`). Use the regional endpoint, such as `https://s3.us-east-2.wasabisys.com`.
   - `config/omeka-test/dip-s3-credentials.yaml.example` → `dip-s3-credentials.yaml` (Omeka's read-only keys).

2. Render the module config. The script needs Python with PyYAML, so it runs in a container that
   mounts this checkout and the sibling omeka-dip-viewer checkout side by side, as on the host:

   ```bash
   cd hitsave-omeka-test &&
   docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp \
     -v "$PWD:/work/hitsave-omeka-test:ro" -v "$(realpath ../omeka-dip-viewer):/work/omeka-dip-viewer" \
     -w /work/hitsave-omeka-test python:3.12-slim-bookworm \
     sh -c 'pip install --quiet --user --disable-pip-version-check pyyaml && python scripts/shell/render-dip-s3-config.py'
   ```

   It prints `Wrote …/dip-s3.config.php from …` when it succeeds. By default the script reads `config/omeka-test/dip-s3.yaml` and writes `../omeka-dip-viewer/config/dip-s3.config.php`, in the sibling omeka-dip-viewer checkout. To use other paths, pass them as arguments: `render-dip-s3-config.py [dip-s3.yaml] [output-dip-s3.config.php]`. A path outside the two mounted checkouts needs its own `-v` mount.

3. Start Omeka with the S3 overlay:

   ```bash
   docker compose -f docker-compose.yml -f docker-compose.s3-direct.yml up -d
   ```

   `docker-compose.s3-direct.yml` bind-mounts the omeka-dip-viewer checkout (`OMEKA_DIP_VIEWER_MODULE`, default `../omeka-dip-viewer`) as the `OmekaDipViewer` module, and the rendered `dip-s3.config.php` (`DIP_S3_CONFIG`, default `../omeka-dip-viewer/config/dip-s3.config.php`) as its config.

   The Omeka container runs PHP with `opcache.validate_timestamps=0`, so it keeps serving the old PHP code after you edit the mounted checkout. After you change a `.php` or `.phtml` file, run `docker restart hitsave-omeka-test-omeka-1`. CSS and JS files are served fresh without a restart.

## Omeka media fields

After ingest and hitsave-archiver's `register-dip-omeka-api.py`, the DIP media holds:

| Field | Example |
|-------|---------|
| `dip_storage` | `wasabi-s3` |
| `package_storage_prefix` | `press-material/F/{package_id}` |
| `dip_wasabi_uri` | `s3://hitsave-press-material/press-material/F/{package_id}/` |

DipViewer loads `metadata/inventory.json` from that prefix and streams the payload files from it.

## Check that Omeka can index a package

Replace `<media_id>` with the Omeka ID of the DIP media:

```bash
docker compose exec omeka php /scripts/test-dip-media-index.php <media_id>
```

## Related docs

- [build-real-dip.md](./build-real-dip.md)
- [hitsave-archiver dip-wasabi-s3.md](https://github.com/hitsave/hitsave-archiver/blob/main/docs/dip-wasabi-s3.md)
