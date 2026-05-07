# Release and Packaging Process

This page is the release-oriented overview. Exact commands and guardrails live in repository documentation and scripts.

## Release principles

- Never release binaries with `dev unknown unknown` metadata.
- Package manifests must include expected binaries, systemd units, config examples, manpages, and docs.
- Install smoke tests must run against a temporary `DESTDIR`.
- Systemd hardening and audit-log permission guardrails must pass.
- Generated manpages must match release metadata.

## Suggested release checks

```bash
make
make check
make man
make install-smoke
VERSION=0.1.0 make release-metadata-check
VERSION=0.1.0 REVISION=1 make package-deb
VERSION=0.1.0 REVISION=1 make package-rpm
make package-smoke
```

## References

- [Build metadata](https://github.com/marcofortina/custodia/blob/master/docs/BUILD_METADATA.md)
- [Reproducible builds](https://github.com/marcofortina/custodia/blob/master/docs/REPRODUCIBLE_BUILDS.md)
- [Linux packages](https://github.com/marcofortina/custodia/blob/master/docs/LINUX_PACKAGES.md)
- [Release check](https://github.com/marcofortina/custodia/blob/master/docs/RELEASE_CHECK.md)
- [SDK release policy](https://github.com/marcofortina/custodia/blob/master/docs/SDK_RELEASE_POLICY.md)
