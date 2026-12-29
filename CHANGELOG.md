# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.1] - 2026-12-29

### Fixed

- `Python:Lint:MyPy` in `python/.gitlab-ci.yml` installs the project's locked dependencies before it runs. It ran `mypy` in a bare toolkit image, so every project import failed with `import-not-found`, and a plugin such as `pydantic.mypy` failed with `No module named 'pydantic'`. The job now runs `uv sync --frozen --no-install-project --all-extras` and then `uv run --no-sync mypy --python-executable .venv/bin/python`, so mypy and its plugins see the project environment.

### Security

- Updated `NODE_JS_24_MICRO_BASE_IMAGE_TAG` in `common/.gitlab-ci.yml` from `1.3.2` to `1.3.3`. `grootantech/micro-node-24` 1.3.3 replaces the `postcss-selector-parser` bundled in the npm CLI with `7.1.8`, fixing CVE-2026-144684.

## [2.1.0] - 2026-12-25

### Added

- Python 3.14 next to 3.12:
  - `.Python:14` in `python/.gitlab-ci.yml`, with `PYTHON_314_BUILD_IMAGE_REPO` / `_TAG` and `UV_PYTHON: "3.14"`.
  - The build argument `PYTHON_314_MICRO_BASE_IMAGE` in `image/.docker.gitlab-ci.yml`, from `PYTHON_314_MICRO_BASE_IMAGE_REPO` / `_TAG`: `grootantech/micro-python-3-14` `1.0.0`.

### Changed

- Updated the default `grootantech/toolkit` in `common/.gitlab-ci.yml` from `2.5.0` to `2.6.0`, which adds Python 3.14 and updates uv 0.14.0, Node.js 26.15.1, Java 25.0.5.1, OpenTofu 1.13.13, hadolint 2.17.0, helm-docs 1.16.1, gosec 2.31.0, Biome 2.6.12, Betterleaks 2.0.3 and AWS CLI 2.44.8. `python` and `python3` stay on 3.12.
- `Git:Secret:Scan` in `secret-scanning/.gitlab-ci.yml` runs Betterleaks 2. It never tries a found secret against its provider, and config files and `.betterleaksignore` need the new format.
- `retry` in `common/.gitlab-ci.yml` names the failure reasons that replace the deprecated `stuck_or_timeout_failure` and `job_execution_timeout`. Jobs are retried in the same cases, without the warnings of GitLab's CI lint. It also names `runner_external_dependency_failure` and `runner_interrupted`, which GitLab 19.1 split off from `runner_system_failure`: a job is retried again when a registry could not be reached or the runner restarted. It needs GitLab 19.1 or later.

### Fixed

- `Git:Secret:Scan` reads the `.betterleaks.toml` or `.gitleaks.toml` of the project again. Since toolkit `2.1.0`, Betterleaks no longer loaded it by itself, so its exceptions had no effect.

## [2.0.0] - 2026-12-23

### Added

- `.gitlab/release-packages.yml` accepts folders: `.release-packages-publish-rc` packs a `path` that is a folder as `<folder>.tar.gz`, and `Release:Packages:Promote` publishes it with the release. `docs/modules/release-notify.md` describes the file.

### Changed

- Updated the default runtime base images in `common/.gitlab-ci.yml` to their latest stable releases:
  - `grootantech/micro-root` from `1.2.3` to `1.2.4`
  - `grootantech/micro-nginx` from `1.2.6` to `1.2.7`
  - `grootantech/micro-python-3-12` from `1.3.0` to `1.3.2`
  - `grootantech/micro-node-24` from `1.3.1` to `1.3.2`
  - `grootantech/micro-java-25` from `1.4.1` to `1.4.2`
- CI calls the github-ci-library 1.11.2 reusable workflows instead of 1.7.0.

### Removed

- `ADDITIONAL_RELEASE_ARTIFACT` in `common/.gitlab-ci.yml` and `release/.gitlab-ci.yml`. `.gitlab/release-packages.yml` publishes files and folders.
- The unused `release_asset` field of `.gitlab/release-packages.yml` and `candidate.json`.
- `Python:Lint:ISort` and `Python:Lint:PyCodeStyle` in `python/.gitlab-ci.yml`. Ruff sorts imports (`I`) and checks style (`E`, `W`), so `Python:Lint:Ruff` ran the same checks a second time, and the settings of the tools could contradict each other.

### Fixed

- `stable: false` and `required: false` in `.gitlab/release-packages.yml` are respected. `.release-packages-publish-rc` and `Candidate:Register` read them as `true`, so such a package was released, and a missing optional one failed the pipeline.
- `Candidate:Register` finds a required package that has no `package` name under the name of its `path`, as it is published.
- The GitLab Release and the Teams card carry the changelog and migration notes of the version again. `Candidate:Register` (`common/.gitlab-ci.yml`) records `Changelog:Check Existence` and `Migration:Check Existence`, so `Release:Upload` restores their files. The image digest and chart details in the notes come from `Image:Promote` and `Chart:Promote`, and name the released versions.
- `Chart:Push` in `chart/.gitlab-ci.yml` publishes release candidates to the development repository or the `dev` channel. It read `RC_VERSION_SUFFIX`, which `Common:Init` does not export, so candidates went to production and were mirrored to `dev`. It now also recognises `-rc.` in `CHART_PUSH_VERSION`.
- `Release:Verify` and `Chart:Promote` in `release/.gitlab-ci.yml` log in to a `CHART_REGISTRY` that is the project's own `CI_REGISTRY` with the job's credentials when no chart credentials are set, as `Chart:Push` does.
- The documentation says what the templates do:
  - `docs/pipeline-lifecycle.md`: manual workflows other than `deploy` and `release` do nothing on `master`; the `report` and `release` stages; the inputs, titles, admitted jobs and job counts of the `WORKFLOW` options; the edges of the merge request and scan diagrams.
  - `docs/configuration.md`: `TARGET_VERSION` does not override the release version and `DEPLOY_TARGET` has no default; a missing chart candidate stops the release; `SKIP_CVE_SCAN`, `SCAN_FAIL_ON_WARNING`, `HADOLINT_IGNORE`, `TEST_REPORT_DIR` and `MASTER_BRANCH_REGEX` are listed.
  - `docs/security.md`: a scan with only warnings succeeds; the example no longer waives an ID that the library already ignores, which failed the scan as a stale entry.
  - `docs/project-jobs.md` and `docs/examples/`: the Python, Java and Go jobs extend the runtime anchor first, get their rules, and write `junit.xml` where it is collected; the check example includes the modules it needs; the Node.js example offers only the environments it deploys.
  - `README.md` and `docs/modules/`: `Image:Build` restores the dependency cache only with a `cache:` block in the project; `Changelog:Lint` runs in `check`; `.Image:Test` runs after the push and needs `TEST_PATH`; what the monorepo files, the Java and Go test templates, the GitOps checks and `Git:Secret:Scan` do.

## [1.13.6] - 2026-12-21

### Changed

- Updated the default runtime base images in `common/.gitlab-ci.yml` to their latest stable releases:
  - `grootantech/micro-root` from `1.2.0` to `1.2.3` (`MICRO_ROOT_BASE_IMAGE_TAG`)
  - `grootantech/micro-nginx` from `1.2.2` to `1.2.6` (`NGINX_MICRO_BASE_IMAGE_TAG`)
  - `grootantech/micro-python-3-12` from `1.2.1` to `1.3.0` (`PYTHON_312_MICRO_BASE_IMAGE_TAG`)
  - `grootantech/micro-java-25` from `1.3.1` to `1.4.1` (`JAVA_25_MICRO_BASE_IMAGE_TAG`)
  - `grootantech/micro-node-24` from `1.2.1` to `1.3.1` (`NODE_JS_24_MICRO_BASE_IMAGE_TAG`, RHEL 9.8 to 9.9)
  - [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from [`2.4.0` to `2.5.0`](https://github.com/grootan-devops/toolkit/compare/2.4.0...2.5.0) (`TOOLKIT_IMAGE_TAG`; Trivy 0.76.2 to 0.77.0, Biome 2.6.9 to 2.6.11, helm-docs 1.14.2 to 1.15.1, Helm 4.3.2 to 4.3.3)
  - `docker` from `29.10.0-dind` to `29.10.2-dind` (`DOCKER_DIND_IMAGE_TAG`)
  - [`moby/buildkit`](https://github.com/moby/buildkit) from `v0.35.0` to [`v0.35.2`](https://github.com/moby/buildkit/releases/tag/v0.35.2) (`BUILDKIT_IMAGE_TAG`)
  - `sonarsource/sonar-scanner-cli` from `12.4.0.4321_8.4.0` to `12.5.0.4351_8.5.0` (`SONAR_SCANNER_CLI_IMAGE_TAG`)

### Security

- Node.js image builds no longer fail `Image:Scan` on `CVE-2026-136270` (glibc) and `CVE-2026-137201` (`semver`), which `micro-node-24:1.2.1` carries and `1.3.1` fixes.

## [1.13.5] - 2026-12-07

### Changed

- Default `TOOLKIT_IMAGE_TAG` bumped from `2.1.0` to `2.4.0` (adds AWS CLI to the shared toolkit image).

## [1.13.4] - 2026-12-01

### Fixed

- `Release:Verify`'s "Preflight Helm Chart" step and the generated `Chart:Promote` job in `release/.gitlab-ci.yml` now branch on `CHART_REGISTRY` the same way `Chart:Push` (`chart/.gitlab-ci.yml`) already does. Previously both unconditionally checked/pulled/published against GitLab's own Helm Package Registry (`packages/helm/{dev,stable}/charts/...`), so any project publishing its chart to an OCI registry (e.g. Harbor) via `CHART_REGISTRY` failed `Release:Verify` with `PREFLIGHT ERROR: Candidate Helm chart ... not found in registry (dev or stable)` even though the chart existed and had already been deployed successfully from that registry. `Chart:Promote`'s SHA-256 checksum verification against `candidate.json` is unchanged; projects that don't set `CHART_REGISTRY` keep the original GitLab Package Registry behavior unmodified.

## [1.13.3] - 2026-11-28

### Fixed

- `Release:Verify` and `Release` in `release/.gitlab-ci.yml` no longer fail child release pipeline creation on `Release:Transaction` (`downstream_pipeline_creation_failed`). Their unquoted `echo "🔍 Preflight: ..."` and `EXISTING_RELEASE=$(curl ... --header "JOB-TOKEN: ...")` script lines in the generated `release-pipeline.yml` each contained a colon followed by a space, so YAML parsed them as mappings and GitLab lint rejected the child pipeline with `jobs:release:verify:script config should be a string or a nested array of strings` and `jobs:release:script config should be a string or a nested array of strings`. Both lines are now block scalars.
- `Release:Prepare` in `release/.gitlab-ci.yml` now prepends `RELEASE_VERSION` when `DEV_CANDIDATE_VERSION` starts with `-` (for repositories whose `RELEASE_VERSION` is read from `Chart.yaml`) and carries a matched candidate package version into `release-pipeline.yml`, ensuring `Release:Verify` fetches the verified candidate manifest cleanly.
- `Release:Verify`, `Release:Packages:Promote`, and `Release:Upload` in `release/.gitlab-ci.yml` no longer coerce `false` `required` or `stable` flags in `candidate.json` to `true` via `jq`'s `// true` fallback; missing optional reports or packages now log a warning and skip instead of failing the pipeline.
- `Release` in `release/.gitlab-ci.yml` now creates GitLab releases via `curl --data-binary @release_payload.json` instead of passing `CONSOLIDATED_RELEASE_CHANGELOG.md` on the `release-cli` command line, avoiding `Argument list too long` failures on large vulnerability reports.

## [1.13.2] - 2026-11-25

### Changed

- Bumped `NGINX_MICRO_BASE_IMAGE_TAG` to `1.2.2`, picking up the RHEL 9.9 rebuild of `grootantech/micro-nginx` that clears the fixable CVEs tracked in ZA-881.

## [1.13.1] - 2026-11-20

### Fixed

- `Candidate:Register` in `common/.gitlab-ci.yml` no longer breaks every consumer pipeline. Its unquoted `PIPELINE_JOBS=$(curl ... --header "JOB-TOKEN: ...")` script line contained a colon followed by a space, so YAML read it as a mapping and GitLab lint rejected the include with `jobs:candidate:register:script config should be a string or a nested array of strings`, leaving pipelines with no jobs. The line is now a block scalar.

### Added

- `.github/scripts/check_script_types.py` and a `script-types` job in the PR and lint workflows: every `script`, `before_script` and `after_script` item in the templates must parse as a string, a `!reference` or a list of them, so an entry Yamllint accepts but GitLab rejects fails the PR.

## [1.13.0] - 2026-11-17

### Added

- Declarative Package Publishing (`.gitlab/release-packages.yml` & `.release-packages-publish-rc` in `common/.gitlab-ci.yml`): projects declare build outputs that should become versioned Generic Packages without needing per-package CI upload or promotion jobs. Default file location is `.gitlab/release-packages.yml`.
- Job-scoped package metadata output (`.release/package-metadata-${CI_JOB_ID}.json`) supporting single build jobs and parallel multi-architecture build matrices.
- `Candidate:Register` job in `report` stage of MR verification: validates expected deliverables inventory and publishes canonical immutable `candidate.json` to Generic Package Registry under `generic/candidates/${RELEASE_VERSION}/candidate-${APP_PUSH_VERSION}.json`, grouping candidate manifests per release version to eliminate package registry UI clutter.
- Downstream release pipeline serialization: `Release:Prepare` validates MR provenance and generates `release-pipeline.yml`, which `Release:Transaction` executes atomically under `resource_group: production-release` with `strategy: depend`.
- Mandatory Artifact Preflight Probes: `Release:Verify` validates candidate dev container images (`crane manifest`), Helm charts, and declared generic packages before entering the promote stage, guaranteeing fail-closed zero-write safety on missing deliverables.
- Multi-Strategy Merge Support: `Common:Init` authoritatively resolves MR provenance and latest verification pipelines across standard merge commits, squash merges, and fast-forward merges.
- Monorepo Multi-Service Resolution: `Common:Init` dynamically discovers downstream child verification pipelines across monorepo services by matching parent bridge names.

### Changed

- Updated default build, service, and scanner images in `common/.gitlab-ci.yml` to their latest releases:
  - [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from `2.0.1` to `2.1.0` (`TOOLKIT_IMAGE_TAG`), updating Node.js 26.13.0, npm 12.2.2, Terraform 1.17.1, OpenTofu 1.13.9, Trivy 0.76.2, uv 0.13.7, Biome 2.6.6, and yq 4.54.2.
  - `docker` from `29.9.2-dind` to `29.10.0-dind` (`DOCKER_DIND_IMAGE_TAG`).
  - [`moby/buildkit`](https://github.com/moby/buildkit) from `v0.34.1` to `v0.35.0` (`BUILDKIT_IMAGE_TAG`).
  - `sonarsource/sonar-scanner-cli` from `12.3.0.4285_8.1.0` to `12.4.0.4321_8.4.0` (`SONAR_SCANNER_CLI_IMAGE_TAG`).

### Fixed

- Stale Commit Promotion: `Common:Init` resolves the exact merged MR via the GitLab API, verifies the head pipeline status on the exact merged source commit SHA, and fails immediately if the latest commit failed checks.
- Same-Version Competing MRs: removed all `crane ls ... | tail -n1` fallbacks; candidate selection is strictly bound to the verified pipeline ID and MR identity.
- Direct Master Push Artifact Theft: direct pushes to release branches without an associated merged MR fail immediately; removed recent-pipeline guessing fallback.
- Fail-Closed Missing Candidate Integrity: missing Docker dev image, Helm chart, SBOM, scan report, or declared package fails before production writes; removed unscanned working-tree repackaging fallback in `Chart:Promote`.
- Failed Upload Masking: removed `allow_failure: true` from `Release:Upload`; release creation strictly requires successful promotions and uploads.
- Floating Tag Regressions: `Image:Promote` verifies SemVer ordering before updating `latest`, `MAJOR`, and `MINOR` aliases, ensuring older retries do not roll aliases backwards.
- Image Digest Mutation: `Image:Promote` promotes container images via `crane copy` without label mutation, preserving source digest and configuration.
- Generic Package Duplication: `Release:Upload` and `Release:Packages:Promote` check SHA256 before uploading to Generic Package Registry, skipping duplicate uploads idempotently.
- Dotenv Limit Optimization: streamlined `Common:Init` dotenv exports to $\le 16$ core variables.
- Matrix Terraform Scan Reports: adapted 1.12.1 fix where Terraform scan reports and TF_CVE summaries from `parallel:matrix` roots are bundled and merged into the release notes.

## [1.12.1] - 2026-11-18

### Fixed

- Terraform scan reports from a `parallel:matrix` of roots reach the release. Each root's `Terraform:Scan` saves its reports under its `PROJECT_PATH`, and `Release:Upload` only looked in the repository root, so a multi-root project released without its Trivy bundle and without a Terraform section in the release notes. `Release:Upload` now bundles the reports of every root under its path in `trivy_scan_report.tar.gz` and merges each root's `TF_CVE.md` into the release notes under a heading naming the root. A project with a single root gets the same bundle and notes as before.
- `docs/examples/terraform.md`, `docs/modules/terraform.md` and `docs/modules/release-notify.md` describe how a multi-root project's scans reach the release.

## [1.12.0] - 2026-11-01

### Changed

- Updated the default images in `common/.gitlab-ci.yml` to their latest stable releases:
  - [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from [`1.1.0` to `2.0.1`](https://github.com/grootan-devops/toolkit/compare/1.1.0...2.0.1) (`TOOLKIT_IMAGE_TAG`), the default build image of every job that does not set its own. Toolkit 2.0.0 moves Node.js from 24 to 26 and npm to 12.2, and updates Helm 4.3.1, Trivy 0.76.1, Terraform 1.17.0, OpenTofu 1.13.2, yq 4.54.1, Go 1.27.3, Maven 3.10.0, uv 0.13.5, golangci-lint 2.15.0 and Biome 2.6.3.
  - `docker` from `29.3.1-dind` to `29.9.2-dind` (`DOCKER_DIND_IMAGE_TAG`)
  - [`moby/buildkit`](https://github.com/moby/buildkit) from [`v0.29.0` to `v0.34.1`](https://github.com/moby/buildkit/releases/tag/v0.34.1) (`BUILDKIT_IMAGE_TAG`)
  - `sonarsource/sonar-scanner-cli` from `12.2.0.4256_8.1.0` to `12.3.0.4285_8.1.0` (`SONAR_SCANNER_CLI_IMAGE_TAG`)
  - `grootantech/micro-root` from `1.1.0` to `1.2.0` (`MICRO_ROOT_BASE_IMAGE_TAG`)
  - `grootantech/micro-nginx` from `1.1.1` to `1.2.1` (`NGINX_MICRO_BASE_IMAGE_TAG`)
  - `grootantech/micro-python-3-12` from `1.1.2` to `1.2.1` (`PYTHON_312_MICRO_BASE_IMAGE_TAG`)
  - `grootantech/micro-node-24` from `1.1.1` to `1.2.1` (`NODE_JS_24_MICRO_BASE_IMAGE_TAG`)
  - `grootantech/micro-java-25` from `1.2.0` to `1.3.1` (`JAVA_25_MICRO_BASE_IMAGE_TAG`)
- `docs/modules/nodejs.md`: `.Node:24` runs the toolkit build image, which ships Node.js 26 from toolkit 2.0.0; the runtime base stays on Node.js 24.

## [1.10.2] - 2026-10-27

### Fixed

- `Release:Notification:Teams`: drops a card button whose URL is not absolute. Without `SONAR_EXTERNAL_URL` the SonarQube button pointed at `/dashboard?id=…`; the Teams workflow accepted the request (HTTP 202) but could not post the card, so no notification arrived.

## [1.10.1] - 2026-10-27

### Fixed

- `Release`: attaches the SonarQube link only when `SONAR_EXTERNAL_URL` or `SONAR_URL` is an http(s) URL. Without one the link was `/dashboard?id=…`, and GitLab refused the whole release with `Links url is blocked: Only allowed schemes are http, https, ftp`, so a project without SonarQube could not release.

## [1.10.0] - 2026-10-26

### Added

- `.verify-rules` (`common/.gitlab-ci.yml`): merge requests to the default branch or a protected `*/master`, and monorepo child pipelines. Rule sets start with `- !reference [.verify-rules, rules]` instead of repeating both conditions.
- `.check-workflow-rules`: the `check` workflow's rule set, shared by `Chart:Check:Dependency` and `Terraform:Check:README`.
- `docs/workflow-map.json`: the `WORKFLOW` options each module provides and the job that shows an option is active, for audit tools to read at the release a project pins. `docs/maintainer-guide.md` says how to keep it in step with the modules.
- `docs/examples/terraform.md`: a repository with several Terraform roots runs the Terraform jobs once per root with `parallel: matrix` over `PROJECT_PATH` and `PROJECT_CACHE_KEY`.

### Changed

- CI calls the github-ci-library 1.7.0 reusable workflows instead of 1.3.1.
- Docker Hub image candidates go to `<repo>-dev`, because Docker Hub has no nested repositories and the `/dev` path was not valid there.
- `Deploy:ArgoCD:Validate:Chart`: logs in to the chart registry with its `CHART_REGISTRY_USERNAME` / `CHART_REGISTRY_PASSWORD` pair, or reads it anonymously when it has none. The CI job token is sent only to `CI_REGISTRY`.
- Every job that extends `.image-registry-login` defaults `IMAGE_REGISTRY` to `CI_REGISTRY`, as `Common:Init` does.
- `docs/maintainer-guide.md`: the release and versioning policy (public interface, semantic versioning, deprecations) replaces the initial-release note.
- Terraform jobs no longer look for `${PROJECT_PATH}/main.tf`: including `terraform/` opts a project in, as with every other module. `Terraform:Init`, `Terraform:Validate` and `Terraform:Lint` use the shared `.lint-workflow-rules`, and `Terraform:Module:Test` uses `.terraform-scan-rules`, as `Terraform:Scan` does.
- `Terraform:Init` no longer runs in the `build` and `check` workflows, where no job needs it.
- `Terraform:Init` runs `terraform init -backend=false` and no longer reads `TF_STATE_NAME`: no CI job reads state, so a Terraform pipeline needs no backend credentials.
- The Terraform jobs cache `.terraform` under `PROJECT_CACHE_KEY`, as every other stack's jobs do, instead of the fixed key `terraform`, so each root of a repository keeps its own.
- `Trivy:Cache:Warm` runs only in workflows with a Trivy scan. A repository with a `main.tf` no longer warms the cache in release pipelines or in the `lint`, `check` and `secret-scanning` workflows.
- Rule sets name their manual workflows with one regular expression, such as `$WORKFLOW =~ /^(full-pipeline|lint)$/`, instead of a chain of comparisons. Every job is admitted to exactly the pipelines it was before.
- `.unit-test-workflow-rules`, `.lifecycle-rules`, `.master-fast-track-rules` and `.terraform-check-rules` reference their identical `.build-test-rules`, `.common-init-rules`, `.release-rules` and `.check-workflow-rules` instead of copying them, and stay for projects that extend them. `.Node:Test:Unit` extends `.build-test-rules`, as the other unit-test templates do. `Chart:Values:Lint` and `Chart:Check:Dependency` extend `.lint-workflow-rules` and `.check-workflow-rules` instead of copying them.

### Removed

- `.terraform-workflow-rules` and `.terraform-module-test-rules`. Use `.lint-workflow-rules` and `.terraform-scan-rules`.

### Fixed

- Buildah `Image:Build`: the truncated `needs:` entry that stopped any pipeline including `image/.buildah.gitlab-ci.yml` from being created. It needs only `Common:Init`: Buildah builds micro images, not application images, so there is no `Project:Build` or dependency download to wait for. It takes the docker job's rules (`.image-build-workflow-rules`), so it runs only for merge request verification and `full-pipeline` or `image-build-and-push` runs. Without them it would have built an unused image in every pipeline, release pipelines included.
- Docker `Image:Build`, `Chart:Promote`: a relative `PROJECT_PATH` is no longer applied twice when `before_script` has already entered it.
- `WORKFLOW=image-scan`, `Deploy:Komodo:Validate:Image`: check the image in `CI_REGISTRY` when `IMAGE_REGISTRY` is unset, instead of `/<repository>`.
- `docs/modules/image.md`: lists `Image:Promote`, which is where the alias tags are applied (not `Image:Push`).
- `docs/pipeline-lifecycle.md`: a Terraform repository's `WORKFLOW` options include `secret-scanning`, which its include set has, and not `build`, where no Terraform job runs.
- A Terraform repository without `${PROJECT_PATH}/main.tf` no longer has its pipeline refused. `Terraform:Validate` and `Terraform:Lint` needed `Terraform:Init`, which that check had skipped.
- `Terraform:Lint`: restores the cache that `Terraform:Init` fills, so `tflint --call-module-type=all` finds git and registry modules instead of failing with `module is not found. Did you run "terraform init"?`.
- `Terraform:Init` on a root whose backend is not S3. It passed the S3-only `workspace_key_prefix`, so a root on GitLab-managed state (`backend "http"`) failed with `Invalid backend configuration argument`.
- `Terraform:Scan` scans the Terraform root. Only the chart jobs set `IAC_SCAN_PATH`, so it ran `trivy config` without a path and failed with `Require at least 1 argument`.

## [1.9.0] - 2026-10-01

### Added

- `docs/project-jobs.md`: job wrappers, the canonical `Project:Build` / `Project:Unit:Test` names, extends order, `optional:` on every `needs:`, inherited keys, `Project:Build`, split build and test jobs, script formatting.
- `docs/getting-started.md`: the complete include set, image-only repositories, conditional modules, module prerequisites and `.gitignore` entries.
- `docs/pipeline-lifecycle.md`: job responsibilities, declaring `WORKFLOW` options per project shape, the job class each workflow admits, and disabling an inherited job.
- `docs/docker.md`: micro base image limits, `DOCKER_BUILD_ARG_<NAME>` build arguments, the cache handoff to `Image:Build`, final-layer cleanup, `.dockerignore` rules, and a project base image with its `Dockerfile.base` and builder.
- `docs/security.md`: reviewing a consumer repository — secrets by value, pipeline posture and GitLab specifics.
- The per-stack project rules in the Node.js, Python, Go, Java and chart module guides; the SemVer requirement and changelog heading rule in `docs/modules/common.md`; `.betterleaksignore` baselines in `docs/modules/secret-scanning.md`.

### Changed

- `docs/docker.md`: PID 1 is always `ENTRYPOINT ["/usr/bin/dumb-init", "--"]` with the process or start script in `CMD`; `# renovate:` annotations are required only for public-registry image versions held in an `ARG`; comments are one line saying why; runtime-writable paths are chart mounts; never `ARG` a secret; the stack examples follow these rules, and the SPA example no longer copies `nginx.conf` into the image.

### Fixed

- `Terraform:Check:README` runs in the `check` workflow instead of `lint`, like every other drift check (new `.terraform-check-rules`).
- `argocd_server` / `ARGOCD_SERVER` take the Argo CD host without a scheme, as `argocd --server` expects: the input description, the `common/` example and the GitOps guide no longer show `https://`, and the sync-failure log prints a full link.
- `docs/pipeline-lifecycle.md`: the stage diagram and table follow the order `common/.gitlab-ci.yml` declares (`check` runs after `lint`) and list each job in the stage it runs in, including `Image:Promote` and `Chart:Promote`.
- `docs/configuration.md` documents `TRIVY_IGNORED_LICENSE_CLASSIFICATIONS` instead of the unused `TRIVY_IGNORED_LICENSES`.
- `docs/docker.md` numbers its rules continuously; the Python examples expose port 8080 and run under `dumb-init`.

## [1.8.2] - 2026-10-01

### Fixed

- `Deploy:ArgoCD:<env>` and `Deploy:Komodo:<env>` edit the GitOps file in place. Only the text of the
  value being set changes, and blank lines, spacing, comments and quoting are left as they were.
  Previously `yq -i` rewrote the whole file and dropped blank lines and extra spaces. A new key, or a
  value that cannot be edited in place, still goes through `yq`, applied as a patch that keeps blank
  lines where possible.

## [1.8.1] - 2026-09-30

### Added

- `gitops_repo_username` and `gitops_repo_token` inputs on the ArgoCD and Komodo GitOps components
  (defaults `GITOPS_REPO_USERNAME` / `GITOPS_REPO_TOKEN`) to clone and push the GitOps repository with
  a custom credential. `CI_JOB_TOKEN` stays the fallback; it can push to another project only from
  GitLab 19.

### Fixed

- `Deploy:ArgoCD:Validate:Image:<env>` now runs for every ArgoCD deploy, including chart-only
  deploys; it previously ran only when an image values file, image yq path or manifest file was set.
  A new `validate_image` input (default `true`) turns it off.
- `Deploy:ArgoCD:Validate:Image:<env>` applies the `Common:Init` registry defaults
  (`IMAGE_REGISTRY` from `CI_REGISTRY`, `IMAGE_REPOSITORY` from `CI_PROJECT_PATH`), which were
  missing for `WORKFLOW=deploy`.
- `Deploy:ArgoCD:<env>` writes `.chart.repoURL` for the channel that holds `TARGET_VERSION`
  (GitLab Helm `dev` for candidates, `stable` for releases, `HELM_CHANNEL` when set) instead of
  always `stable`, and resolves the OCI candidate path from `TARGET_VERSION` for `WORKFLOW=deploy`.
- `Deploy:ArgoCD:Validate:Chart:<env>` verifies the chart in that same GitLab Helm channel instead
  of in any channel.
- Documentation caught up with earlier releases: `.Java:Build`,
  `Common:Check:Library:Pin` run conditions, `SONAR_SCANNER_CLI_IMAGE_*` / `MD_LINT_IMAGE_*`,
  Python lint `.venv`/`.uv` exclusions, and removal of the non-existent `deploy/gitlab` component
  section.
- Documentation no longer hard-codes versions: include examples use a `<version>` placeholder and
  default image names and tags are referenced by variable (defaults live in `common/.gitlab-ci.yml`).
  The ArgoCD example shows the `WORKFLOW=deploy`, `DEPLOY_TARGET` and `TARGET_VERSION` setup.

## [1.8.0] - 2026-09-30

### Changed

- Updated sonarqube cli and mdl to use different image for running jobs instead of toolkit

## [1.7.0] - 2026-09-30

### Changed

- Bumped the Java 25 micro base image to `micro-java-25:1.2.0`, which adds `libstdc++` so JNI
  libraries linked against the C++ runtime (for example RocksDB) load at runtime.

## [1.6.0] - 2026-09-30

### Added

- Java build job

## [1.5.0] - 2026-09-29

### Changed

- Bumped micro python base iamge to `1.1.2`
- change mvn dep download command for verbose output

## [1.4.0] - 2026-09-25

### Changed

- Excluded `RELEASE_MIGRATION.md` from package registry uploads in `Release:Upload`; preserved as a job artifact for release notes.
- Removed remote registry `buildcache` layer pushes and pulls (`--cache-from` and `--cache-to`) from BuildKit image builds.
- Restricted `Common:Check:Library:Pin` to PRs/MRs, `check`, and `full-pipeline` workflows (excluded from single-purpose image build/scan jobs).
- Cleaned up orphan Python unit test suite in favor of repository self-linting.
- Bumped default container base and builder images in `common/.gitlab-ci.yml` to latest stable releases (`micro-root:1.1.0`, `micro-nginx:1.1.1`, `micro-python-3-12:1.1.1`, `micro-java-25:1.1.1`, `micro-node-24:1.1.1`, `toolkit:1.1.0`).
- Pinned repository CI reusable workflow callers to `@1.3.1`.

### Fixed

- Propagate `/etc/hosts` and Docker authentication credentials (`config.json`) to the BuildKit container.
- Safeguard Dependency Proxy docker login with conditional credential check and graceful fallback.

## [1.3.0] - 2026-09-25

### Fixed

- Exclude `.venv` and `.uv` directories across Python linting jobs (`ruff`, `mypy`, `isort`, `pycodestyle`).
- Authenticate GitLab Dependency Proxy when present during container image builds.

## [1.2.0] - 2026-09-23

### Changed

- Use `tests` as the default mock consumer chart directory for `.Chart:UnitTest` and
  explicitly select its nested suite files.
- Split the README into a task index with focused module, configuration and integration guides.
- Restore stack-scoped dependency download examples and use the shared `PROJECT_CACHE_KEY` for cache handoff into image builds.
- Refresh the Python microservice example with the tested BuildKit `.uv` bind mount and application layout.
- Clarify that Python and Java CI anchors use build images, not production micro images, and document the Docker build path arguments.
- Preserve complete examples while reducing the documentation loaded for a single task.
- Describe each module's purpose in the module index.
- Select OCI publishing when `CHART_REGISTRY` is configured; otherwise use the current project's GitLab Helm Package Registry.
- Support independent private-dependency authentication without changing the publishing backend.

### Fixed

- Define chart helper anchors under hidden-job `script` fields so GitLab schema validation accepts them.
- Clear the Python runtime entrypoint so GitLab Runner can launch its shell instead of Bash reading a shell binary as a script.
- Make the required initialization and release-upload dependencies explicit with `optional: false`.
- Fail chart checks and promotion on registry/API errors instead of interpreting them as absent candidates.
- Scan dependencies from the pulled chart and keep Docker Hub candidate/release charts in one repository.

## [1.1.0] - 2026-09-22

### Changed

- Pinned the repository's GitHub Actions audit workflows to `github-ci-library` 1.0.0.
- Refreshed release metadata and documentation.

## [1.0.0] - 2026-09-19

### Added

- Initial public release.
