# Athens for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Athens](https://github.com/gomods/athens)
— a Go module proxy and datastore — for
TerraMaster NAS devices running TOS 7.0+.

Single container, no external database: cached
modules stay in the app data folder (disk
storage). Packaged from the official Athens
container image, `gomods/athens:v0.20.0`
(amd64 + arm64).

## License

Athens is released under the **MIT** license;
see `upstream-LICENSE.txt`.

## First run

Point `GOPROXY` at `http://<NAS address>:18169`
to fetch and cache Go modules. There is no web
dashboard, only a simple homepage. There is no
login by default, it serves plain HTTP, and it
fetches from the internet on demand: use it only
on a trusted LAN and never expose it to the
internet. The first download is about 78 MB.

## Package contents

The submitted package
(`athens-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `athens-fe2131art.lang`
and `athens-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
