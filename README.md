# draw.io for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[draw.io](https://github.com/jgraph/drawio) — an open-source
diagramming and whiteboarding app: draw flowcharts, network diagrams,
UML, floor plans and more in the browser, with shapes, connectors and
templates — for TerraMaster NAS devices running TOS 7.0+.

Single container. Packaged from the official draw.io Docker image on
Docker Hub, `jgraph/drawio:32.8.2` (Apache License 2.0). The editor
runs entirely in the browser; diagrams are not stored on the server —
the user saves them to their device, browser storage or a connected
cloud drive. Cloud integrations (Google Drive, OneDrive, GitHub and
others) are not configured in this package; they need the user's own
credentials. The web UI is plain HTTP for the local network only.

## Package contents

The submitted package (`drawio-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide, Chapter 9 (Docker Development) and contains
exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `drawio-fe2131art.lang` | Multilingual listing text (26 languages) |
| `drawio-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`jgraph/drawio:32.8.2` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image is Tomcat 9
with Java 11, runs as its dedicated non-root user `tomcat`, and ships
its own healthcheck (a curl probe of `/`); the compose repeats the
same probe so the TOS package states its own liveness check.

Web UI port: **18114** (host) → 8080 (container). The package mounts
no volumes: draw.io is stateless on the server side, so there is no
data folder to persist and nothing to back up from the app itself.
The image also exposes 8443 (HTTPS with a self-signed certificate),
which this package does not publish (single-port policy).

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/drawio/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.
