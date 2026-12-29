# Agent guide

As of 2026-12-29, verified against the code

This repository publishes prebuilt UMD bundles for Rancher UIPlugin. Extension builds happen outside this repository. The NeuVector release includes its upstream source reference and local patch.

| Topic | Path |
| --- | --- |
| Cluster provisioner releases | `extensions/multisite-cluster-provisioner/` |
| Marketplace releases | `extensions/cloud-services-marketplace/` |
| NeuVector releases | `extensions/neuvector-ui-ext/` |

## Bundle workflow

1. Select the extension and version. Read `extensions/<name>/<version>/package.json` for the package `name`, `version`, and `main`. The file named by `main` is under that version's `plugin/` directory.
2. Keep the unpacked release and its sibling `<version>.tgz` together, including any chunks and assets under `plugin/`. Publish changes under a new version and retain older versions so existing URLs keep resolving. Release commits come from an external CI pipeline, so change an extension at its source instead of editing bundles here.
3. Use the version directory and archive on `raw.githubusercontent.com` as the UIPlugin `endpoint` and `compressedEndpoint`, respectively. Keep the configured name and version aligned with the package.

## Delivery and checks

Merging to `main` is the publication: UIPlugin URLs read from `main`, so changing or deleting a published version directory or archive changes or breaks what existing installations load, with no further release step. When an installation picks up a change is not evidenced in this repository. The only CI job is `agents-md-current`, which checks this page only; bundles are not tested or linted here.
