# Atrinik server resources

This repository owns separately released server media resources. The
maintained consumer is
[`atrinik/classic/server`](https://github.com/atrinik/classic/tree/main/server);
the fresh [`atrinik/server`](https://github.com/atrinik/server) will consume a
released archive when replacement integration lands. Consumers use immutable
checksum-pinned releases instead of Git submodules.

## Licensing and attribution

Resource licensing is asset-specific. The paintings and their terms are kept
together under `paintings/`; see `paintings/LICENSE`. Preserve that notice and
any nearby attribution when adding or replacing resources. This repository
does not apply a new blanket license to those assets.

[`catalog/resources.json`](catalog/resources.json) is the fail-closed release
catalog. It assigns stable IDs and records immutable content hashes,
dimensions, media types, source coordinates, authorship evidence,
transformations, license notices, and permitted consumers. Consumer-specific
allowlists in `catalog/allowlists/` are deterministic projections of that
catalog; consumers verify both ID and digest.

`inventory/` records candidate visuals from pinned complete-history classic
and content checkouts. Inventory rows are not approvals and are never shipped.
All have empty consumer lists and an excluded or blocked decision. In
particular, the 526 content visuals without a matching legacy declaration stay
blocked until their provenance is resolved. Rebuild and compare the inventory
with:

```sh
tools/resource-inventory.py generate \
  --classic-root /path/to/classic \
  --content-root /path/to/content
tools/resource-inventory.py validate \
  --classic-root /path/to/classic \
  --content-root /path/to/content

tools/validate.sh \
  --classic-root /path/to/classic \
  --content-root /path/to/content
```

The validation roots must be complete, clean checkouts at the pinned revisions
recorded by the inventory tool. CI checks them out under `.ci-sources/`, which
is ignored and never enters a release archive.

`runtime-paths.txt` is the allowlist of tracked assets and release-catalog
paths distributed to consumers.
Add each new top-level asset collection there; repository documentation,
release tooling, untracked files, and other development metadata are not game
resources and must not be exposed through the server's asset protocol.

## Releases

Every squash merge uses its Conventional Commits pull-request title to create
at least a patch release. Each release publishes a deterministic
`atrinik-resources-VERSION.tar.gz` archive and `SHA256SUMS`; consumers pin the
tag, source commit, asset URL, and SHA-256 digest.

Validation runs directly on `ubuntu-24.04` and installs actionlint 1.7.9 from
its SHA-256-pinned upstream archive. Release automation uses the immutable
GitHub-owned setup-node v7 action with Node 26.13.1, which meets the
semantic-release engine's `>=26.13` requirement; it does not depend on a
private organization container package.

`npm run release` runs semantic-release's engine, `@semantic-release/core`,
through `scripts/release/run.mjs` with only the plugins in `.releaserc.json`.
The `semantic-release` wrapper package is not installed: it would add the npm
CLI for its unused default npm plugin, along with the dependencies bundled in
npm, which `overrides` cannot patch. The plugins still declare
`semantic-release` as a peer, so `.npmrc` sets `legacy-peer-deps` to keep npm
from installing it.
