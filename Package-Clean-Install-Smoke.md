# Package Clean Install Smoke

This smoke validates Custodia Linux packages on disposable clean release-candidate machines. It complements the repository extraction smoke:

- `make package-smoke` extracts `.deb` and `.rpm` artifacts without touching the host package database.
- `scripts/package-install-smoke.sh install-verify` first extracts the selected artifacts and checks their expected package manifests, then installs them with `dpkg -i` or `rpm -Uvh --replacepkgs` and verifies the installed package database, binaries, manpages, systemd units, runtime directories and side-effect-free CLI entrypoints.

Use it before publishing release artifacts. Do not run it on production hosts or developer workstations with real Custodia state.

## Build artifacts

```bash
VERSION=0.1.0 REVISION=1 PACKAGE_NAMES="server client sdk" make package-linux
VERSION=0.1.0 REVISION=1 make package-checksums
cd dist/packages && sha256sum -c SHA256SUMS
```

Copy the relevant artifacts to a clean Debian/Ubuntu or Fedora/RHEL-compatible test machine.

## Safe wiring check

```bash
make package-install-smoke
```

This check does not install anything. It validates script wiring and, when artifacts exist, artifact discovery plus package payload manifests. Stale or incomplete artifacts, including missing compressed manpages, fail here before a clean VM is modified.

## Debian/Ubuntu install verify

```bash
sudo apt update
sudo apt install -y ca-certificates adduser curl

export PACKAGE_DIR=/path/to/dist/packages
export CUSTODIA_PACKAGE_INSTALL_FORMAT=deb
export CUSTODIA_PACKAGE_INSTALL_SCOPE=all
export CUSTODIA_PACKAGE_INSTALL_CONFIRM=YES
sudo -E ./scripts/package-install-smoke.sh install-verify
```

## Debian minimized image warning

For Debian/Ubuntu package validation, use a full clean VM/container that preserves installed documentation and manpages. Some minimized images include `/etc/dpkg/dpkg.cfg.d/excludes` rules such as `path-exclude=/usr/share/man/*` or `path-exclude=/usr/share/doc/*`; those filters intentionally discard paths during `dpkg -i` even when the `.deb` payload is correct. The smoke fails before installation when it detects filters that would drop expected Custodia package paths.

## Fedora/RHEL-compatible install verify

```bash
sudo dnf install -y ca-certificates curl shadow-utils rpm

export PACKAGE_DIR=/path/to/dist/packages
export CUSTODIA_PACKAGE_INSTALL_FORMAT=rpm
export CUSTODIA_PACKAGE_INSTALL_SCOPE=all
export CUSTODIA_PACKAGE_INSTALL_CONFIRM=YES
sudo -E ./scripts/package-install-smoke.sh install-verify
```

## What it verifies

Before installation, the smoke extracts each selected artifact and verifies it against the repository package manifests. This catches stale or incomplete packages before touching the package database.

After installation, it verifies:

- `custodia-server`, `custodia-client` and `custodia-sdk` are installed in the package database.
- Server/admin/signer/client binaries are installed.
- Manpages and documentation examples are installed.
- SDK source snapshots and crypto vectors are installed.
- The `custodia` user/group and server runtime directories exist with expected permissions.
- Server and signer systemd units are present but not enabled automatically.
- `custodia-admin version` and `custodia-client help` run without side effects.

The smoke does not start `custodia-server` or `custodia-signer`. Runtime startup belongs to the Quickstart, the operator end-to-end smoke and deployment-specific rehearsals.
