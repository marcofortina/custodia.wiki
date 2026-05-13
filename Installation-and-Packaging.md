# Installation and Packaging

Custodia supports bare-metal source installs, bare-metal DEB/RPM packaging and Kubernetes deployment from a Git-built image plus Helm/manifests. Current command-level details live in the repository docs; this page is the Wiki orientation layer. Start with [[Deployment Matrix|Deployment-Matrix]] when choosing a target/profile combination.

## Build model

The default build produces a universal `custodia-server` binary with both SQLite and PostgreSQL store support compiled in. Lite or Full behavior is selected by configuration, not by installing a different product. Kubernetes images must preserve the same model: build the server image with `GO_BUILD_TAGS="sqlite postgres"` and let Helm/YAML select the active backend at runtime.

## Deployment model

- Bare metal from source/Git clone.
- Bare metal from DEB/RPM packages.
- Kubernetes from an image built from the Git checkout, then installed with Helm/manifests.

For Full bare-metal installs, use [[Bare-Metal Full Install|Bare-Metal-Full-Install]] after installing binaries. The server package/source install includes the production readiness environment template under the installed docs directory. For Kubernetes installs, create Secrets and Web MFA material with [[Kubernetes Bootstrap Material|Kubernetes-Bootstrap-Material]] before running Helm.

Lite and Full are runtime profiles for each deployment target, not different packages or products.

## Package model

- `custodia-server` package: server, signer, admin CLI, systemd units, server docs, YAML examples, SQLite backup helper and manpages.
- `custodia-client` package: encrypted client CLI, client manpage and client docs, including the Alice/Bob smoke runbook. Client runtime profiles are per-user under `$XDG_CONFIG_HOME/custodia/<client_id>` or `$HOME/.config/custodia/<client_id>`; client-only hosts do not need server directories, service users or systemd units. For real remote enrollment without `--insecure`, prepare OS trust with [[Client Trusted CA|Client-Trusted-CA]].
- `custodia-sdk` package: SDK source snapshots, sourceable Bash helper, shared crypto vectors and SDK documentation.

## Important commands

```bash
make build-server build-client build-sdk man
sudo make install
make install-smoke
VERSION=0.1.0 REVISION=1 PACKAGE_NAMES="server client sdk" make package-linux
make package-smoke
make package-install-smoke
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

## Kubernetes note

Kubernetes operators should not rely on `kubectl exec` into application pods for normal online administration. Metadata-only admin actions such as client enrollment, future client revocation and client-CRL status, CRL PEM download and CRL serial checks should be available through the API/Web Console; bootstrap, Kubernetes Secrets, Helm values and storage/HSM wiring remain deployment tasks. Kubernetes Lite must use a PVC for SQLite; running Lite on pod-local filesystem storage is intentionally rejected by the chart. Build Kubernetes images with both `sqlite` and `postgres` tags before installing Lite or Full values; omitting the tags produces a non-universal image and breaks Lite. Start from the committed Full/Lite values examples and run `make helm-check` before committing chart values changes. The chart fails closed for Lite without PVC, missing Web MFA Secret wiring and Full PKCS#11 signer values without an explicit command delivery model.

## References

- [Linux packages](https://github.com/marcofortina/custodia/blob/master/docs/LINUX_PACKAGES.md)
- [Deployment matrix](https://github.com/marcofortina/custodia/blob/master/docs/DEPLOYMENT_MATRIX.md)
- [Kubernetes install](https://github.com/marcofortina/custodia/blob/master/docs/KUBERNETES_INSTALL.md)
- [Bare-metal Full install](https://github.com/marcofortina/custodia/blob/master/docs/BARE_METAL_FULL_INSTALL.md)
- [Kubernetes bootstrap material](https://github.com/marcofortina/custodia/blob/master/docs/KUBERNETES_BOOTSTRAP_MATERIAL.md)
- [[Kubernetes Operations|Kubernetes-Operations]]
- [Quickstart](https://github.com/marcofortina/custodia/blob/master/docs/QUICKSTART.md)
- [Build metadata](https://github.com/marcofortina/custodia/blob/master/docs/BUILD_METADATA.md)
- [Reproducible builds](https://github.com/marcofortina/custodia/blob/master/docs/REPRODUCIBLE_BUILDS.md)
- [SBOM](https://github.com/marcofortina/custodia/blob/master/docs/SBOM.md)

## Web Console/API, not pod shell

Kubernetes installations should not require `kubectl exec` for normal online administration. Use the Web Console/API for status, diagnostics, client enrollment tokens, future client revocation, client-CRL status, CRL PEM downloads, CRL serial checks, access request views, audit views, audit JSONL downloads and audit-chain verification. Deployment bootstrap, Kubernetes Secrets, Helm values, CA/HSM placement and backup remain runbook tasks.

## Installed operational helper

Server installs include `custodia-operational-readiness-smoke`: `/usr/local/sbin/custodia-operational-readiness-smoke` for source installs and `/usr/sbin/custodia-operational-readiness-smoke` for DEB/RPM installs. Use it for package-only endpoint checks when the Git checkout is not present on the server.
