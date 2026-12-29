# Open Climate Service Docker

A generic climate data API service, built on top of the [Open Geo Service](https://github.com/dhis2/open-geo-service) framework (formerly Open Climate Service). It exposes climate datasets (temperature, precipitation, indices, etc.) via a REST/OpenEO-compatible API for the South Sudan geographic extent.

## Requirements

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) package manager

## Setup

Install dependencies:

```bash
make install
```

Configure the service by editing `climate-service.yaml`, South Sudan is provided as an example:

```yaml
id: south-sudan-climate-service
name: South Sudan Climate Service

extent:
  name: South Sudan
  bbox: [23.15, 3.20, 36.40, 12.70]  # [xmin, ymin, xmax, ymax] WGS84
  country_code: SS

data_dir: ./data
plugins_dir: ./plugins/
```

Create `.env` from the example (`cp .env.example .env`). It points at the config file:

```bash
GEOSERVICE_CONFIG=climate-service.yaml
```

## Running

```bash
make run
```

The API will be available at `http://localhost:8000`. This local install has no web interface; run the Docker image for that.

## Docker

Build and run with Docker:

```bash
docker build -t hisptz/ocs .

mkdir -p data

docker run -p 8000:8000 \
  --user "$(id -u):$(id -g)" \
  --env-file .env \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/climate-service.yaml:/app/climate-service.yaml:ro \
  hisptz/ocs
```

The image builds on `ghcr.io/dhis2/open-geo-service:main`, so a rebuild with `docker build --pull` picks up upstream changes. It holds no config: mount yours as above. Data source keys (`CDS_API_KEY`, `EDH_API_KEY`) come from `.env`; write them without quotes.

The container must be able to write to the data folder, or it stops at startup with `Permission denied: '/app/data/writer.lock'`. `--user` runs it as you, so it can write to your `./data`. Without `--user` it runs as uid 999, which suits a named volume or a folder owned by 999.

A pre-built image is published to the GitHub Container Registry on every push to `main`:

```bash
docker pull ghcr.io/hisptz/ocs:latest
```

### Upgrading from an image built before the rename

Upstream renamed Open Climate Service to Open Geo Service. When moving an existing deployment:

- **Back up the data folder first.** The first start moves datasets into `catalog/` and state into `state.sqlite3`; going back means restoring the copy.
- **Rename the config variable** if you set it: `CLIMATE_SERVICE_CONFIG` is now `GEOSERVICE_CONFIG`. The image already points it at `/app/climate-service.yaml`.
- **Pass data source keys as environment variables**: `CDS_API_KEY` and `EDH_API_KEY`, for example in `.env`. `~/.ecmwfdatastoresrc` is no longer read. See [Data source credentials](https://open-geo-service.dhis2.org/setup/credentials/).

## Project Structure

```
.
├── climate-service.yaml   # Service configuration (extent, data paths)
├── data/                  # Local data storage (artifacts, downloads, jobs)
├── plugins/               # Custom plugins loaded at runtime
├── Dockerfile
├── Makefile
└── pyproject.toml
```

## CI/CD

GitHub Actions builds and publishes the Docker image to `ghcr.io` on:
- Push to `main` → tagged as `latest`
- Git tags → tagged with the version

## License

See [open-geo-service](https://github.com/dhis2/open-geo-service) for upstream licensing.
