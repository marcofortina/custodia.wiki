# Release Publishing

This page is the wiki-level orientation for publishing a Custodia release. The
versioned source of truth lives in the repository as
[docs/RELEASE_PUBLISHING.md](https://github.com/marcofortina/custodia/blob/master/docs/RELEASE_PUBLISHING.md).

Use this page to understand the flow. Use the repository runbook and scripts for
exact commands.

## What the release script does

The publishing flow is automated by:

```text
scripts/release-publish.sh
scripts/github-release-assets.sh
```

The orchestrator validates the repository, builds packages, generates release
assets, manages the tag, creates or updates the GitHub release and verifies that
assets are attached.

## Normal release flow

From a clean repository checkout:

```bash
VERSION=0.1.0 REVISION=1 ./scripts/release-publish.sh dry-run
```

Then create a draft release:

```bash
VERSION=0.1.0 \
REVISION=1 \
RELEASE_REPO=marcofortina/custodia \
RELEASE_CONFIRM=YES \
./scripts/release-publish.sh draft
```

Keep the release as a draft until the downloaded assets verify correctly.

## Asset verification

The release must contain:

```text
SHA256SUMS
artifacts-manifest.json
release-provenance.json
custodia-sbom.spdx.json
custodia-server_0.1.0-1_amd64.deb
custodia-client_0.1.0-1_amd64.deb
custodia-sdk_0.1.0-1_all.deb
custodia-server-0.1.0-1.x86_64.rpm
custodia-client-0.1.0-1.x86_64.rpm
custodia-sdk-0.1.0-1.noarch.rpm
```

Download and verify before publishing:

```bash
rm -rf /tmp/custodia-release-check
mkdir -p /tmp/custodia-release-check
cd /tmp/custodia-release-check

gh release download v0.1.0 --repo marcofortina/custodia
sha256sum --ignore-missing -c SHA256SUMS
python3 -m json.tool artifacts-manifest.json >/dev/null
python3 -m json.tool release-provenance.json >/dev/null
python3 -m json.tool custodia-sbom.spdx.json >/dev/null
```

## Annotated tag check

Custodia uses annotated release tags. For annotated tags, this command returns
the tag object hash:

```bash
git rev-parse v0.1.0
```

To compare the release tag with the commit, dereference the tag:

```bash
git rev-parse HEAD
git rev-parse 'v0.1.0^{}'
git ls-remote --tags origin 'v0.1.0^{}'
```

All three commit hashes must match before publishing the draft.

## Publish the draft

After asset and tag verification:

```bash
gh release edit v0.1.0 --repo marcofortina/custodia --draft=false
```

Then run at least one package install smoke from the public GitHub release on a
clean VM.

## Recovery

If the draft or tag points to the wrong commit, delete the draft release and the
wrong local/remote tag, then rerun the orchestrator from a clean checkout. Do not
silently move a published tag after users may have downloaded artifacts.
