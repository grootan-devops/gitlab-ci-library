# common

The core backbone included in all pipelines. Computes semantic versions, manages `init.env`, and provides standard rule anchors and Trivy scanner scripts.

```mermaid
flowchart LR
    WVV["Workflow:Validate:Variables<br/>[stage: .pre]"]
    CI["Common:Init<br/>[stage: init]"] --> CL["Changelog:Lint<br/>[stage: check]"]
    CI --> YL[".YAML:Lint<br/>[stage: lint]"]
    CI --> CCE["Changelog:Check Existence<br/>[stage: check]"]
    CI --> TTE["Tag:Tag Existence<br/>[stage: check]"]
```

| Job / Template | Stage | Description |
| --- | --- | --- |
| `Common:Init` | `init` | Calculates `RELEASE_VERSION`, `APP_PUSH_VERSION`, `TAG`, `MAJOR_VERSION`, `MINOR_VERSION`, `CHART_NAME`, `CHART_PUSH_VERSION`. Exports `init.env`. On release branches, authoritatively resolves merged MR provenance via GitLab API and commit ancestry. When `.gitlab-ci.yml` `variables:` or `Project:Version:Init` supplies `RELEASE_VERSION`, the chart version follows it, so the project version must be SemVer — Helm rejects a four-part version. For such a project, leave out `Project:Version:Init` and the versions come from `Chart.yaml`. |
| `Candidate:Register` | `report` | Assembles canonical immutable `candidate.json` manifest from active producers (Docker digest, Chart SHA256, SBOM/Trivy job IDs, declarative package descriptors) and publishes to Generic Package Registry. |
| `.release-packages-publish-rc` | — | Script anchor executed in project build jobs: reads `.gitlab/release-packages.yml`, publishes RC package(s) to Generic Package Registry, and emits job-scoped metadata `.release/package-metadata-${CI_JOB_ID}.json`. |
| `Changelog:Lint` | `check` | Validates keepachangelog format in `CHANGELOG.md` with `.MD:Lint` — every `mdl` rule except MD007, MD013, MD024 and MD047 — so the first line is the top-level heading (MD041); a licence or comment block goes below it. Runs in the Markdownlint image (`MD_LINT_IMAGE_REPO` / `MD_LINT_IMAGE_TAG`). |
| `Changelog:Check Existence` | `check` | Ensures `CHANGELOG.md` contains an entry for the version being released. |
| `Common:Check:Library:Pin` | `check` | Fails when an `include:` pins a branch, a commit or a pre-release instead of a published tag. Covers both `project:`/`ref:` and a `remote:` raw URL whose ref is a path segment. Set `ALLOW_UNSTABLE_LIBRARY_REFS: "true"` to downgrade it to a warning — testing only. Runs on MRs to the default or a protected master branch, in child pipelines, and for Web/API `full-pipeline` / `check` runs; never on default-branch pushes. |
| `Tag:Tag Existence` | `check` | Fails if a GitLab Release already exists for the tag. |
| `Workflow:Validate:Variables` | `.pre` | Validates required inputs during manual `deploy` (checks `DEPLOY_TARGET`), `image-scan` (checks `TARGET_VERSION`), and `chart-scan` (checks local or remote chart). |
| `Trivy:Cache:Warm` | `prepare` | Downloads the Trivy databases once per pipeline, in workflows with a Trivy scan. |
| `.scan-script` | — | Base Trivy scanning engine supporting image, config, license, and SBOM scanners. |
| `.MD:Lint` | `lint` | Reusable Markdownlint template for `LINT_MD_FILES`, run in `${MD_LINT_IMAGE_REPO}:${MD_LINT_IMAGE_TAG}`. |
| `.YAML:Lint` | `lint` | Reusable yamllint template for `LINT_YAML_FILES`. |

[Documentation index](../../README.md)
