# Migration Guide

This document records required consumer actions when upgrading between releases.
Breaking changes must include an entry before release.

To upgrade, apply every section after your pinned version up to the target, oldest first.
Newer sections are split into **Required** (the upgrade breaks or misbehaves without it),
**Recommended** (aligns an existing project with the current standards) and **Verify**.

## 2.1.1

No required action.

### Recommended

- Update every `include` of this library from `2.1.0` to `2.1.1`.
  - Node.js images now build on `grootantech/micro-node-24` `1.3.3`, which no longer carries CVE-2026-144684 (`postcss-selector-parser`).
  - `Python:Lint:MyPy` now installs the project's dependencies first, so a project that failed it with `import-not-found` or a missing mypy plugin now gets the real type-check result.

### Verify

- If `Python:Lint:MyPy` starts reporting new type errors, they were hidden by the missing imports. They are in the project's own code.
- The job installs every extra in `pyproject.toml` (`--all-extras`) and the default dependency groups, so mypy can check test code too.

## 2.1.0

Projects on `.Python:12` stay on Python 3.12. The default `TOOLKIT_IMAGE_TAG` moved from `2.5.0` to `2.6.0`.

### Required

- **GitLab 19.1 or later.** An older GitLab does not know the new `retry` reasons and refuses the pipeline.
- **Convert the project's `.betterleaks.toml` or `.gitleaks.toml`, if it has one.** The secret scan runs on Betterleaks 2, which
  refuses `allowlist`, `allowlists`, `entropy` and `secretGroup`: the scan fails with "unknown configuration fields". Write
  exceptions as `prefilter` (whole files) or `filter` (single findings), before the first table:

  ```toml
  prefilter = '''
  matchesAny(attributes["path"] ?? "", [`(^|/)testdata/`])
  '''
  filter = '''
  finding.secret == "password"
  || (finding.rule_id in ["generic-api-key"] && matchesAny(attributes["path"] ?? "", [`^docs/`]))
  '''

  [extend]
  useDefault = true
  ```

  A rule with the id of a built-in one now replaces it completely. Check the file with
  `betterleaks config check --config .betterleaks.toml` ([all changes](https://github.com/betterleaks/betterleaks/blob/v2.0.3/docs/v2_migration.md)).
- **Replace entries of `.betterleaksignore` that name a commit and a file.** Only SHA-256 fingerprints of the secret itself count;
  others are skipped with a warning, and their findings return in scans of the full history. For the findings that were
  accepted before, copy `match.fingerprint` from
  `betterleaks git . --config .betterleaks.toml --include merges --redact --output report.json`.
- **Regenerate `chart/README.md`.** The toolkit moves helm-docs from 1.15.1 to 1.16.1, whose version is in the last line of the
  file, so `Chart:Check:README` fails until then. Inside `chart/`, with helm-docs 1.16.1:
  `helm-docs --template-files README.gotmpl --sort-values-order file --document-dependency-values`

### Recommended

- Update every `include` of this library from `2.0.0` to `2.1.0`.
- A Python 3.14 project extends `.Python:14` in place of `.Python:12` and builds its image from `${PYTHON_314_MICRO_BASE_IMAGE}`.
  It then drops `uv python install` and `UV_PYTHON_CACHE_DIR`. A project that sets its own `TOOLKIT_IMAGE_TAG` needs `2.6.0` or later.

### Verify

- A manual secret scan of the full history passes.
- In a project on `.Python:14`, the log of `Python:Dependency:Download` names CPython 3.14 and shows no download of Python.
- The toolkit brings uv 0.14.0, Node.js 26.15.1, Java 25.0.5.1, OpenTofu 1.13.13, hadolint 2.17.0, helm-docs 1.16.1, gosec 2.31.0, Biome 2.6.12, Betterleaks 2.0.3 and AWS CLI 2.44.8. New lint findings may appear.
- `Chart:Check:README` passes.

## 2.0.0

### Required

- **`Python:Lint:ISort` and `Python:Lint:PyCodeStyle` are gone.** A project that overrides either job in its `.gitlab-ci.yml`,
  for example to disable it, removes that block: without the template it is a job with no script, and GitLab refuses the pipeline.
- **Candidate charts are only in the development repository** (`${CHART_REPOSITORY}/dev`) or the `dev` channel. An environment that
  installs `-rc.` charts from the production repository or the `stable` channel changes its `repoURL`.
  The chart credentials need push access to the development repository: until now a failed push there was only a warning.
- **`ADDITIONAL_RELEASE_ARTIFACT` is gone.** List its files and folders in `.gitlab/release-packages.yml`
  ([fields](docs/modules/release-notify.md#release-packages)) and add `!reference [.release-packages-publish-rc, script]` to the
  build job. The release ignores the old variable without an error.
- Remove `release_asset` from `.gitlab/release-packages.yml`; nothing reads it.
- Check `stable: false` and `required: false` in that file: they now work, so such a package is no longer released, and may be missing.

### Recommended

- Let Ruff do the work of both. Its default selection leaves most of `E` and `W` out:

  ```toml
  [tool.ruff]
  line-length = 110

  [tool.ruff.lint]
  extend-select = ["E", "W", "I"]
  ```

  Take `line-length` from `max-line-length` in the `[pycodestyle]` section, or from the isort settings. Ruff's rules for spaces
  around operators and commas (`E2`) are still in preview: a formatter, `ruff format` or Black, covers them.
- Delete `[tool.isort]`, the `[pycodestyle]` section of `setup.cfg` or `tox.ini`, and both packages from the dev dependencies.
- Update every `include` of this library from `1.13.6` to `2.0.0`.
- Remove entries from `ignored-cves.yml` that the image scan reports as stale after the upgrade: the new base images carry fewer findings.

### Verify

- The `lint` stage shows `Python:Lint:Ruff` and `Python:Lint:MyPy`, and both pass.
- After a merge request pipeline, the candidate chart is in the development repository and not in the production one.
- With `.gitlab/release-packages.yml`, the release publishes the listed files and folders under the released version.
- The next GitLab Release shows the changelog and migration sections of its version, the image digest and the chart details.

## [1.13.5...1.13.6] - 2026-12-21

No required action. The default runtime base image tags moved: `micro-root` 1.2.0 to 1.2.3, `micro-nginx` 1.2.2 to 1.2.6,
`micro-python-3-12` 1.2.1 to 1.3.0, `micro-java-25` 1.3.1 to 1.4.1 and `micro-node-24` 1.2.1 to 1.3.1.
The default `TOOLKIT_IMAGE_TAG` moved from `2.4.0` to `2.5.0`.
`DOCKER_DIND_IMAGE_TAG` moved to `29.10.2-dind`, `BUILDKIT_IMAGE_TAG` to `v0.35.2` and `SONAR_SCANNER_CLI_IMAGE_TAG` to `12.5.0.4351_8.5.0`.
Projects that set their own `*_MICRO_BASE_IMAGE_TAG`, `TOOLKIT_IMAGE_TAG` or these image tags are unaffected.

### Recommended

- Update every `include` of this library from `1.13.5` to `1.13.6` to pick up the new default base images.
- Remove entries from `ignored-cves.yml` that `Image:Scan` reports under "Fixed items still in ignore list" after the upgrade.

### Verify

- Image builds run against the new base tags (see the `FROM` line of `Image:Build`).
- `Chart:Check:README` still passes. The toolkit now ships helm-docs 1.15.1 (was 1.14.2); regenerate `chart/README.md` if the checksum differs.
- `Node:Lint` and `Chart:Scan` run on Biome 2.6.11 and Trivy 0.77.0; new findings may appear.
- The `Sonarqube` job runs on `sonar-scanner-cli` 12.5 (a minor bump); confirm the analysis still completes.
- `Image:Scan` passes; entries for CVEs the new bases no longer carry are reported as stale and must be removed.

## [1.13.4...1.13.5] - 2026-12-07

No required action. Default `TOOLKIT_IMAGE_TAG` moved from `2.1.0` to `2.4.0` (adds the AWS CLI).
Projects that set their own `TOOLKIT_IMAGE_TAG` are unaffected.

### Recommended

- Update every `include` of this library from `1.13.4` to `1.13.5` to pick up the new default toolkit image.

### Verify

- Jobs using the default toolkit image run against `grootantech/toolkit:2.4.0`.

## [1.13.3...1.13.4] - 2026-12-01

No required action. Projects with `CHART_REGISTRY` set (OCI registries such as Harbor) fail `Release:Verify`'s "Preflight Helm Chart" step and `Chart:Promote` with `not found in registry (dev or stable)`, even though the chart exists at the configured OCI registry; move to 1.13.4.
Projects that do not set `CHART_REGISTRY` are unaffected and keep identical behavior.

### Recommended

- Update every `include` of this library from `1.13.3` to `1.13.4` if your project sets `CHART_REGISTRY`.

### Verify

- Release pipelines for projects with `CHART_REGISTRY` set complete `Release:Verify`'s Helm chart preflight check and `Chart:Promote` successfully against the configured OCI registry instead of failing on GitLab's Helm Package Registry.

## 1.13.3

No required action. Projects on 1.13.0–1.13.2 fail child release pipeline creation on `Release:Transaction` (`downstream_pipeline_creation_failed`); move to 1.13.3.
Projects still on 1.12.x apply the 1.13.0 section with this release.

### Recommended

- Update every `include` of this library from `1.13.1` or `1.13.2` to `1.13.3`.

### Verify

- Release pipelines run `Release:Prepare` and trigger `Release:Transaction` successfully, with `Release:Verify`, promotion jobs, `Release:Upload`, `Release`, and `Release:Notification:Teams` created and executing in the child pipeline.

## 1.13.2

No required action.

### Recommended

- Update every `include` of this library from `1.13.1` to `1.13.2` to pick up the `NGINX_MICRO_BASE_IMAGE_TAG` bump to `1.2.2` (RHEL 9.9 rebuild, clears the fixable CVEs tracked in ZA-881).

## 1.13.1

No required action. Projects pinned to 1.13.0 fail GitLab lint and run no jobs; move to 1.13.1.
Projects still on 1.12.x apply the 1.13.0 section with this release.

### Recommended

- Update every `include` of this library from `1.13.0` to `1.13.1`.

### Verify

- GitLab CI lint accepts the project's `.gitlab-ci.yml`, and MR pipelines run `Candidate:Register`.

## 1.13.0

### Required

- **Declarative Package Publishing:** Custom jobs for uploading RC binaries (`Go:Package:Upload:RC`) and promoting stable packages (`Go:Package:Promote`) should be retired. Add `.gitlab/release-packages.yml` and append `!reference [.release-packages-publish-rc, script]` to your existing build job script.
- **Fail-Closed Release Verification:** Fast-track release now strictly requires an authoritatively verified merged Merge Request. Direct pushes to protected release branches are rejected immediately. Supports Merge Commit, Squash Merge, and Fast-Forward Merge strategies.
- **Strict Candidate Integrity & Preflight Probes:** Missing Docker images, Helm charts, SBOMs, or declared packages will cause the release pipeline to fail during preflight before any production writes. The previous fallback of repackaging un-scanned working trees has been removed.

### Recommended

- Remove custom `Common:Init` `after_script` dotenv filtering workarounds. `Common:Init` exports $\le 16$ variables.
- Remove application binaries from `ADDITIONAL_RELEASE_ARTIFACT` if they are declared in `.gitlab/release-packages.yml` to avoid duplicating packages as release assets.
- A project that overrides an image variable (`TOOLKIT_IMAGE_TAG`, `*_BUILD_IMAGE_TAG`, `DOCKER_DIND_IMAGE_TAG`, `BUILDKIT_IMAGE_TAG` or `SONAR_SCANNER_CLI_IMAGE_TAG`) keeps its pinned value; drop the override to take the new defaults (`toolkit:2.1.0`, `docker:29.10.0-dind`, `buildkit:v0.35.0`, `sonar-scanner-cli:12.4.0.4321_8.4.0`).

### Verify

- MR pipelines run `Candidate:Register` in the report stage and publish `candidate.json`.
- Master release pipelines run `Release:Prepare` and `Release:Transaction` under `resource_group: production-release`.
- Declarative packages are promoted to stable Generic Packages with matching SHA256 without compiling on master.

## 1.12.1

No required action.

### Recommended

- A project that runs the Terraform jobs as a `parallel:matrix` and added a job of its own to copy
  each root's scan reports to the repository root removes that job: the release now collects them
  itself.

### Verify

- The release's `trivy_scan_report.tar.gz` contains each root's reports under its `PROJECT_PATH`,
  and the release notes carry a "Terraform root" section per root.

## 1.12.0

### Required

- **Node.js jobs run on Node.js 26.** Jobs extending `.Node:24` take the toolkit image, now
  `grootantech/toolkit:2.0.1`, which ships Node.js 26 and npm 12.2 instead of Node.js 24. A
  project whose `package.json` `engines` field, lockfile or tests require Node.js 24 must allow
  26, or keep the previous build image for those jobs until it can:

  ```yaml
  variables:
    NODE_JS_24_BUILD_IMAGE_TAG: 1.2.0
  ```

  The runtime base (`NODE_JS_24_MICRO_BASE_IMAGE_TAG`) stays on Node.js 24.
- A project that overrides an image variable (`TOOLKIT_IMAGE_TAG`, `*_BUILD_IMAGE_TAG`,
  `MICRO_*_BASE_IMAGE_TAG`, `DOCKER_DIND_IMAGE_TAG`, `BUILDKIT_IMAGE_TAG` or
  `SONAR_SCANNER_CLI_IMAGE_TAG`) keeps its pinned value; drop the override to take the new
  default.

### Recommended

- Run a merge request pipeline once on this release before pinning it everywhere: the toolkit
  also moves Terraform to 1.17, OpenTofu to 1.13, Maven to 3.10 and Trivy to 0.76, which can
  report new findings or lint warnings.

### Verify

- The merge request pipeline passes with the new pin.
- `Image:Build` passes the new base image tags as build arguments (for example
  `grootantech/micro-node-24:1.2.1`).

## 1.10.2

### Required

No migration required.

### Verify

- In a project without SonarQube, the release notification arrives in Teams, without a SonarQube button.

## 1.10.1

### Required

No migration required.

### Verify

- A release pipeline in a project without SonarQube creates its release, with only the package link.

## 1.10.0

### Required

No migration is required outside Terraform, provided every include of the library moves to
`1.10.0` together: the chart and Terraform templates reference rule sets that
`common/.gitlab-ci.yml` gains in this release.

- **Terraform jobs run wherever `terraform/` is included.** None checks for
  `${PROJECT_PATH}/main.tf` any more. Point `PROJECT_PATH` at the Terraform root, or remove the
  include from a project that has no Terraform.
- **Terraform cache key.** The Terraform jobs cache `.terraform` under `PROJECT_CACHE_KEY`, as
  every other stack's jobs do, instead of the fixed key `terraform`. A Terraform project sets it,
  for example `PROJECT_CACHE_KEY: terraform`.
- **Removed Terraform rule anchors.** A project that extends `.terraform-workflow-rules` or
  `.terraform-module-test-rules` extends `.lint-workflow-rules` or `.terraform-scan-rules`
  instead.

### Recommended

- **Docker Hub.** A project that set `IMAGE_DEV_REPOSITORY_SUFFIX: -dev` to avoid the invalid
  `/dev` path can drop it.
- **Terraform.** A project that overrode `Terraform:Lint` to run `terraform init` first can drop
  the override.
- **`TF_STATE_NAME`.** `Terraform:Init` runs `terraform init -backend=false`, so it reads no state
  and needs no backend credentials. A project can drop `TF_STATE_NAME`, and any backend
  credentials it set only for CI.
- **Several Terraform roots.** A repository with more than one root runs the Terraform jobs once
  per root with `parallel: matrix` over `PROJECT_PATH` and `PROJECT_CACHE_KEY`, as
  `docs/examples/terraform.md` shows.
- **Terraform `WORKFLOW` options.** A Terraform repository that declares its own `WORKFLOW`
  options lists `full-pipeline`, `check`, `lint` and `secret-scanning`. Drop `build`: no
  Terraform job runs in it any more.
- **Project rule overrides.** A project that writes its own `rules:` extends a library anchor
  when one admits the same workflows, or starts its list with
  `- !reference [.verify-rules, rules]` instead of copying the merge request and child pipeline
  conditions.

### Verify

- `init.env` carries the same keys as before.
- In a Terraform repository whose root calls a git or registry module, `Terraform:Lint` passes.
  `Terraform:Init` passes without backend credentials, also on a root whose state is
  GitLab-managed (`backend "http"`), and `Terraform:Scan` attaches its report. A manual `check`
  pipeline no longer lists `Terraform:Init`, and a release pipeline no longer lists
  `Trivy:Cache:Warm`.
- A merge request pipeline and each manual workflow list the same jobs as before the upgrade,
  apart from the Terraform changes above.

## 1.9.0

### Required

- `Terraform:Check:README` follows the `check` workflow. A manual (web or API) pipeline runs it
  when `WORKFLOW` is `check` or `full-pipeline`, no longer for `lint`; merge request and parent
  pipelines are unchanged. A Terraform repository that declares its own `WORKFLOW` options
  includes `check` (`full-pipeline`, `check`, `lint`).
- `argocd_server` and the `ARGOCD_SERVER` CI/CD variable hold the Argo CD host without a scheme,
  for example `argocd.example.com`. The deploy jobs pass it to `argocd --server`, which does not
  accept `https://`; remove the scheme where a project copied the earlier example.

### Recommended

The Dockerfile standards and project-job conventions are now documented in full. Align an
existing project with them:

- PID 1 is `ENTRYPOINT ["/usr/bin/dumb-init", "--"]`, with the process, or a start script that
  ends in `exec`, in `CMD`.
- Base images come from the injected build-arg `ARG`s. A `# renovate:` annotation goes only on a
  public-registry image version held in an `ARG`, and no secret is passed as an `ARG`.
- Paths the application writes at runtime, and a single-page application's runtime
  configuration, are chart mounts rather than files built into the image.
- Project jobs use the canonical `Project:Build` and `Project:Unit:Test` names, and `WORKFLOW`
  declares only the options whose modules are included.

### Verify

- In a Terraform repository, a manual pipeline with `WORKFLOW=check` lists
  `Terraform:Check:README`.
- A deploy's `argocd app get` reaches the server named by `argocd_server`.

## 1.8.2

No migration is required. The GitLab template API remains unchanged.

## 1.8.1

The ArgoCD component now verifies the target image for every deploy. If the deployed chart does not
use an image built by the project (so no `${IMAGE_REGISTRY}/${IMAGE_REPOSITORY}` image exists for
`TARGET_VERSION`), set the new input `validate_image: false` on the
`deploy/gitops/.argocd.gitlab-ci.yml` include. No other change is required.

To push a GitOps repository that is another project on GitLab before 19, set `gitops_repo_token`
(and optionally `gitops_repo_username`), or the `GITOPS_REPO_TOKEN` / `GITOPS_REPO_USERNAME` CI/CD
variables, to a token with `write_repository`. Without them the job keeps using `CI_JOB_TOKEN`.

Candidate deploys from the GitLab Helm Package Registry now write
`.../packages/helm/dev` as the chart `repoURL`, matching where `Chart:Push` publishes them.
Release versions still write `.../packages/helm/stable`, and `HELM_CHANNEL` is honoured.

## 1.8.0

No migration is required. The GitLab template API remains unchanged.

## 1.7.0

No migration is required. The GitLab template API remains unchanged.

## 1.6.0

No migration is required. The GitLab template API remains unchanged.

## 1.5.0

No migration is required. The GitLab template API remains unchanged.

## 1.4.0

No consumer pipeline migration is required. Release migration notes (`RELEASE_MIGRATION.md`) are exported as job artifacts for the release notes description and are no longer uploaded to the Generic Package Registry as downloadable release assets. Default container base and builder images have been upgraded to their latest stable releases (`micro-root:1.1.0`, `micro-nginx:1.1.1`, `micro-python-3-12:1.1.1`, `micro-java-25:1.1.1`, `micro-node-24:1.1.1`, `toolkit:1.1.0`). Repositories that override these variables (`MICRO_*_BASE_IMAGE_TAG` or `TOOLKIT_IMAGE_TAG`) retain their pinned values.

## 1.3.0

No migration is required. The GitLab template API remains unchanged.

## 1.2.0

The documentation restructuring requires no consumer configuration changes; update bookmarks
to moved sections and start from the README index.

`.Chart:UnitTest` now defaults `MOCK_CHART` to `tests` instead of `test`. Rename the
mock consumer chart directory to `tests/`, or keep the old location temporarily by setting
`MOCK_CHART: test`. Its unit-test suites must be under
`${CHART_DIR}/${MOCK_CHART}/tests/*_test.yaml`.

Python, Java, and Node consumers define stack-scoped dependency jobs:
`Python:Dependency:Download`, `Java:Dependency:Download`, or `Node:Dependency:Download`,
extending the matching language runtime and hidden template. Go retains the library-provided
`Go:Dependency:Download` job. If you copied an interim generic `Dependency:Download` example,
rename it to the appropriate stack job and extend the matching hidden template.

Dependency caches now use the stable `PROJECT_CACHE_KEY` directly instead of adding a
`cache:key:files` lockfile digest. Keep the same key and cache path on the dependency warmer
and `Image:Build`; the latter must restore the `.uv`, `.npm`, `.m2`, or `.cache` directory
from the runner cache so the Dockerfile can install dependencies offline. No cache key
override is needed when the existing project key is already shared by those jobs.
Use read-write (`rw`) BuildKit bind mounts for these package-manager caches, and ensure the
mount source is admitted by `.dockerignore`.

The Python CI anchor now uses the toolkit Python 3.12 build image (not the production micro
image) and clears its entrypoint for GitLab Runner. If a consumer
overrides it with `["/bin/bash"]`, remove that override to inherit `.Python:12`'s
`entrypoint: [""]`. No micro-image rebuild is required for this template fix.
The Python container example now uses the `app/`, `main.py`, and `config.py` layout and a
read-write `.uv` BuildKit bind mount. Adapt those source paths and the exposed port to the
actual service when copying the example.

The Docker image build passes `CI_PROJECT_DIR` and `PROJECT_PATH` as build arguments. Use
`PROJECT_PATH` in Dockerfiles that need to locate an application in a monorepo; do not rely
on `CI_BUILDS_DIR`, which is no longer passed.

Chart publishing now selects OCI when `CHART_REGISTRY` is nonempty. To keep publishing to the
current project's GitLab Helm Package Registry, leave it unset or empty, including inherited
group settings. Initialization no longer substitutes `CI_REGISTRY`.

For OCI, set `CHART_REPOSITORY` to the namespace/path without the chart name, and supply
`CHART_REGISTRY_USERNAME` / `CHART_REGISTRY_PASSWORD`. Docker Hub uses the namespace root
for both candidate and release charts. Image settings are independent.

If `CHART_REGISTRY` previously authenticated only private dependencies, move that host and
credential pair to `CHART_DEPENDENCY_REGISTRY`, `CHART_DEPENDENCY_REGISTRY_USERNAME` and
`CHART_DEPENDENCY_REGISTRY_PASSWORD`. Keep publishing settings separate.

Registry/API failures now block checks, scans and promotion instead of allowing a false
availability result or a local-chart substitution. Fix access/connectivity rather than bypassing
the check. See [configuration](docs/configuration.md#helm-chart-publishing--authentication).

## 1.1.0

No migration is required. The GitLab template API remains unchanged.

## 1.0.0

No migration is required for the initial release.
