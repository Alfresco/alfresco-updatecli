# Repository guidance

This repository is the shared source of truth for **which Alfresco component versions are supported per ACS release line**. Downstream repos read it to automatically open PRs that bump versions in their own compose files, Helm charts, Dockerfiles and test environments.

## Layout

- `deployments/values/supported-matrix.yaml` — the version matrix. This is the file that changes most often.
- `deployments/uber-manifest.tpl` — Go-templated [updatecli](https://www.updatecli.io/) manifest. It iterates over `.matrix` and, for each release line, emits updatecli `sources` (discover the latest matching version) and `targets` (write that version into a downstream file).

## The matrix is a public data contract

`supported-matrix.yaml` is the product. `uber-manifest.tpl` is one of its consumers, not its schema. Other repos pass the matrix as a values file to their own updatecli manifests and read entries directly (e.g. `index .matrix "community-next"`). The README lists the known consumers and how each one reads the matrix.

- A matrix entry does not need a block in `uber-manifest.tpl`. It needs a consumer, here or downstream. Test-infra entries such as `postgres` or `elasticsearch` under `community-next` are read only by downstream manifests.
- Treat release-line names, component keys and the fields inside a component (`version`, `versionFilterKind`, `pattern`, `regex`, `image`) as an API. Renaming or removing any of them, or changing what a field means, breaks consumers silently, and nothing in this repo's CI catches it. Check the consumers in the README before such a change.
- Add template blocks only when a component should be written into the files the uber manifest targets (the deployment repos' compose and Helm files).

## How the matrix and the template fit together

The matrix defines release lines (`next`, `current`, `26.N`, `25.N`, `23.N`, `community`, `community-next`), each with a short `id` (`next`, `current`, `26n`, `25n`, `23n`, `com`, `com-next`) and a set of components with version constraints. Every source/target the template generates is suffixed with the line's `id` (e.g. `repositoryTag_current`, `shareValues_25n`), so the same component across different lines never collides.

`versionFilterKind` selects how a component's `version` is interpreted:
- `semver` — the `version` is a semver constraint (`~26`, `>=5.0.0-0`, `~5.3`).
- `regex` (the template default when unset) — `version` + the component's `pattern` are concatenated into `^<version><pattern>$`. The `patterns:` anchors at the top of the matrix (`ga`, `ga_with_hotfixes`, `ga_activemq`, …) are the reusable regex fragments.
- `regex/semver` — a semver constraint plus a `regex` to pre-filter tags, needed wherever a prerelease constraint (`>=X.Y.0-0`) would otherwise match anything, such as feature-branch builds (used throughout `next` to only accept GA and `-A.N` tags, ignoring milestone and feature-branch builds). `regex` is usually one of the full-regex `patterns:` anchors (`development`, `build`), not a literal inline value.

The matrix leans heavily on YAML anchors/aliases (`&name` / `*name`) to share a spec across release lines. When you change a shared spec, you change every line that aliases it — check the alias references before editing.

**Important:** the template's `targets` reference keys that are deliberately *not* present in this repo's matrix — `compose_target`, `compose_key`, `helm_target`, `helm_key`, `helm_keys`, `compose_keys`, `helm_update_appVersion`. Those are supplied by the **consuming** repo's own values file, which is merged on top of `supported-matrix.yaml` at run time. In this repo the matrix only declares version discovery (`sources`); target blocks stay inert because those keys are absent. Do not add them here.

## Registry auth

Most images live on `quay.io` and the template injects `QUAY_USERNAME`/`QUAY_PASSWORD` — it does this only when the image string starts with `quay.io/` (community images on `docker.io` need no auth, so a component overriding `image:` to a docker.io path skips auth automatically). For multi-image components (e.g. `search-enterprise`, `cic-connector`), the source polls just one sibling image's tags as a stand-in for the whole set — their release CI pushes all sibling images with the same tag in one job, so any one is a valid proxy. No component in this manifest currently needs a GitHub SCM or `UPDATECLI_GITHUB_TOKEN`.

## Validating changes

There is no build. CI runs pre-commit only. Before committing:

```
pre-commit run --all-files
```

This checks YAML validity plus the dependabot and GitHub-workflow JSON schemas. Because the matrix relies on anchors and the manifest is a Go template, a YAML edit that parses can still be logically wrong — reason through which release-line `id`s and which aliases an edit touches.

To exercise the manifest end-to-end you need updatecli, the env vars above, and a downstream values file supplying the target keys; that normally happens in the consuming repo's pipeline, not here.

## Editing the matrix

Adding or updating a component means editing `supported-matrix.yaml`. If the uber manifest should also write a brand-new component into deployment files, add matching `sources`/`targets` blocks to `uber-manifest.tpl`. Don't flag a matrix entry just because the template doesn't reference it (see "The matrix is a public data contract"). Keep the component key identical across the matrix and the template (`index . "search-enterprise"` in the template maps to the `search-enterprise:` matrix key — hyphenated keys are accessed with `index`, dotted-name keys with `.foo`).
