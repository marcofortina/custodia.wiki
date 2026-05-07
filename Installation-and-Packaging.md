# Installation and Packaging

Custodia supports source builds and Linux DEB/RPM packaging.

## Build model

The default build produces a universal `custodia-server` binary with both SQLite and PostgreSQL store support compiled in. Lite or Full behavior is selected by configuration, not by installing a different product.

## Install model

- `custodia-server` package: server, signer, admin CLI, systemd units, runtime config examples, manpages.
- `custodia-clients` package: encrypted client CLI, SDK source snapshots, shared crypto vectors, client docs, manpages.

## Important commands

```bash
make
make check
make man
make install
make install-smoke
VERSION=0.1.0 REVISION=1 make package-deb
VERSION=0.1.0 REVISION=1 make package-rpm
make package-smoke
```

## References

- [Linux packages](https://github.com/marcofortina/custodia/blob/master/docs/LINUX_PACKAGES.md)
- [Quickstart](https://github.com/marcofortina/custodia/blob/master/docs/QUICKSTART.md)
- [Build metadata](https://github.com/marcofortina/custodia/blob/master/docs/BUILD_METADATA.md)
- [Reproducible builds](https://github.com/marcofortina/custodia/blob/master/docs/REPRODUCIBLE_BUILDS.md)
- [SBOM](https://github.com/marcofortina/custodia/blob/master/docs/SBOM.md)
