# node_exporter packaging

Build `.deb` and `.rpm` packages of [Prometheus node_exporter](https://github.com/prometheus/node_exporter)
from the upstream source pinned in the `src/node_exporter` Git submodule.

## Local builds

Initialize the source, then run the appropriate script on the target distribution:

```sh
git submodule update --init
# Debian / Ubuntu: build-essential, debhelper, dpkg-dev, Go >= go.mod version
packaging/package-deb.sh
# Fedora / RHEL / Rocky / Alma: rpm-build, systemd-rpm-macros, Go >= go.mod version
packaging/package-rpm.sh
```

Packages are collected in `packaging/output/`.

## Automatic builds and releases

[The build workflow](.github/workflows/build.yml) runs on pushes, pull requests,
manual dispatches, and published GitHub releases. It builds Debian 12, Debian 13,
Rocky Linux 9 (el9), and Rocky Linux 10 (el10) packages using the Go version from
`src/node_exporter/go.mod`. Packages are available as workflow artifacts.

Publishing a release or prerelease builds the tagged commit and attaches all
`.deb` and `.rpm` files, including source RPMs, after every build succeeds.
Rerunning the workflow replaces release assets with matching filenames.
Pushing a tag alone builds packages but does not upload release assets;
publish a GitHub release for that tag to trigger the upload. Draft releases
do not trigger builds.
