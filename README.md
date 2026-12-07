# InfluxDB for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[InfluxDB](https://github.com/influxdata/influxdb) — a high-performance
time-series database: write metrics, logs and sensor data with the line
protocol API and query it with SQL or InfluxQL — for TerraMaster NAS
devices running TOS 7.0+.

Single container. Packaged from the official InfluxDB Docker image on
Docker Hub, `influxdb:3.12.3-core` (Apache License 2.0). This is the
InfluxDB 3 Core (open-source) edition, not the Enterprise edition.

## Package contents

The submitted package (`influxdb-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide, Chapter 9 (Docker Development) and contains
exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `influxdb-fe2131art.lang` | Multilingual listing text (26 languages) |
| `influxdb-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`influxdb:3.12.3-core` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image runs as its
dedicated non-root user `influxdb3` and ships curl, which the compose
uses to probe the documented `/health` endpoint as its liveness
check.

API port: **18115** (host) → 8181 (container). There is **no built-in
web interface**: the port serves the HTTP API for writing, querying
and administering data. All server state lives in the TOS data folder
(`/home/influxdb3/.influxdb3` inside the container: catalog,
write-ahead log and object-store files), so back that folder up with
the rest of the NAS data.

**First start — create the operator token.** Authentication is on by
default, but until the first admin (operator) token exists the API
accepts unauthenticated requests, so create your operator token
right after the first start (`influxdb3 create token --admin` or
`POST /api/v3/configure/token/admin`) and keep the app on your local
network. No token is included in this package. The API is plain HTTP
for the local network only.

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/influxdb/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.
