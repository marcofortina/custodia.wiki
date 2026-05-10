# Installation and Packaging

Custodia supports source builds and Linux DEB/RPM packaging. Current command-level details live in the repository quickstart and package docs; this page is the Wiki orientation layer.

## Build model

The default build produces a universal `custodia-server` binary with both SQLite and PostgreSQL store support compiled in. Lite or Full behavior is selected by configuration, not by installing a different product.

## Install model

- `custodia-server` package: server, signer, admin CLI, systemd units, server docs, YAML examples, SQLite backup helper and manpages.
- `custodia-client` package: encrypted client CLI, client manpage and client docs. Client runtime profiles are per-user under `$XDG_CONFIG_HOME/custodia/<client_id>` or `$HOME/.config/custodia/<client_id>`.
- `custodia-sdk` package: SDK source snapshots, sourceable Bash helper, shared crypto vectors and SDK documentation.

## Important commands

```bash
make build-server build-client build-sdk man
sudo make install
make install-smoke
VERSION=0.1.0 REVISION=1 PACKAGE_NAMES="server client sdk" make package-linux
make package-smoke
make package-checksums
```

## Source install split

Source installs follow the same artifact split as packages:

```bash
make build-server man
sudo make install-server
make build-client man
sudo make install-client
make build-sdk
sudo make install-sdk
# Or install all three after building them:
sudo make install
```

`make install` installs server, client, SDK snapshots and the relative manpages. It does not rebuild as root; run `make` as a normal user first.

## References

- [Linux packages](https://github.com/marcofortina/custodia/blob/master/docs/LINUX_PACKAGES.md)
- [Quickstart](https://github.com/marcofortina/custodia/blob/master/docs/QUICKSTART.md)
- [Build metadata](https://github.com/marcofortina/custodia/blob/master/docs/BUILD_METADATA.md)
- [Reproducible builds](https://github.com/marcofortina/custodia/blob/master/docs/REPRODUCIBLE_BUILDS.md)
- [SBOM](https://github.com/marcofortina/custodia/blob/master/docs/SBOM.md)
