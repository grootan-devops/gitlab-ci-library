# release & notify

```mermaid
flowchart LR
    CI["Common:Init<br/>[stage: init]"] --> RP["Release:Prepare<br/>[stage: release]"]
    RP --> RT["Release:Transaction<br/>[stage: release, locked]"]
    RT -->|"triggers child"| RV["Release:Verify"]
    RV --> RU["Release:Upload<br/>& Package Promote"]
    RU --> REL["Release"]
    REL --> RNT["Release:Notification:Teams<br/>[stage: notify]"]
```

The `release/.gitlab-ci.yml` module provides the complete serialized release transaction and notification dispatch:

- `Release:Prepare`: Downloads the candidate manifest `candidate.json` from the Generic Package Registry, validates provenance, and generates the downstream `release-pipeline.yml` specification.
- `Release:Transaction`: Bridge job with `resource_group: production-release` triggering `release-pipeline.yml` with `strategy: depend`, atomically executing all release operations without concurrent race conditions.
- `Release:Verify`: Verifies candidate deliverables (dev image, dev chart, declared packages) and protects against version collisions.
- `Image:Promote` and `Chart:Promote`: Publish the candidate to production and write its name, digest and repository for the release notes.
- `Release:Packages:Promote`: Copies the declared packages to stable Generic Packages after a SHA256 check.
- `Release:Upload`: Fetches verified reports from producing job IDs, and uploads release assets (Trivy report bundle, taking each `parallel:matrix` root's reports under its `PROJECT_PATH`, installed packages, SBOM, `${CHART_NAME}-${TAG}.tgz`, and test report archive) to the Generic Package Registry, and exports the scoped markdown summaries, including `${RELEASE_MIGRATION_FILE_NAME}`, as job artifacts for the release description. Migration notes are not uploaded to the package registry by default. Failures fail the pipeline (no `allow_failure`).
- `Release`: Receives the scoped markdown summaries, generates the formal GitLab Release with consolidated changelog, migration notes, CVE summary tables (one section per Terraform root when the Terraform jobs run as a matrix), image digest, chart info and license audit, and links to the release packages and SonarQube. A retry updates the description of an existing release.
- `Release:Notification:Teams`: Dispatches Microsoft Teams Adaptive Cards with commit, branch, release notes, and buttons for the release and SonarQube via Power Automate webhook URL (`RELEASE_MESSAGE_TEAMS_WORKFLOWS_URL`).

## Release packages

Files and folders that a release should publish are listed in `.gitlab/release-packages.yml` (`RELEASE_PACKAGES_FILE`):

```yaml
schema: 1
packages:
  - path: bin/server
    package: server
  - path: dist/docs
    package: docs
    required: false
```

| Field | Default | Meaning |
| --- | --- | --- |
| `schema` | — | Always `1`. |
| `path` | — | File or folder, relative to the directory the job runs in. A folder is packed as `<folder>.tar.gz`. |
| `package` | the name of `path` | Name in the Generic Package Registry. |
| `required` | `true` | `true` fails the pipeline when the path is missing or no job has published the package. |
| `stable` | `true` | `false` keeps the package at its candidate version; a release does not copy it. |

The build job that creates them publishes the candidate and hands its details on:

```yaml
Project:Build:
  script:
    - make build
    - !reference [.release-packages-publish-rc, script]
  artifacts:
    paths:
      - .release/package-metadata-${CI_JOB_ID}.json
```

On a release, `Release:Packages:Promote` copies the candidate under the released version.

[Documentation index](../../README.md)
