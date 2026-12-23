# Pipeline lifecycle

## Pipeline Stages & Lifecycle

Every pipeline follows the stage sequence `common/.gitlab-ci.yml` declares:

```mermaid
flowchart LR
    pre[".pre"] --> init["init"] --> prepare["prepare"] --> lint["lint"] --> check["check"] --> test["test"] --> build["build"] --> push["push"] --> security["security"] --> qa["qa"] --> report["report"] --> deploy["deploy"] --> release["release"] --> notify["notify"] --> trigger["trigger"] --> destroy["destroy"] --> post[".post"]
```

| Stage | Purpose | Typical Jobs |
| --- | --- | --- |
| `.pre` | Pre-flight variable validation & version discovery | `Workflow:Validate:Variables` *(gatekeeper)*, `Project:Version:Init` (extends `.Node:`, `.Python:` or `.Java:Project:Version:Init`) |
| `init` | Environment initialization & metadata resolution | `Common:Init`, `Terraform:Init` |
| `prepare` | Warm package manager caches (with dev dependencies) and the Trivy database | `Node:Dependency:Download`, `Python:Dependency:Download`, `Java:Dependency:Download` (project wrappers), `Go:Dependency:Download`, `Trivy:Cache:Warm` |
| `lint` | Code style, syntax, YAML, Hadolint linting | `Node:Lint`, `Python:Lint:*`, `Go:Fmt`, `Go:Vet`, `Go:Lint`, `Go:Security:Scan`, `Docker:Lint`, `Chart:Lint`, `Chart:Values:Lint`, `Terraform:Validate`, `Terraform:Lint`, `Migration:Lint` |
| `check` | Release prerequisites, documentation drift and deployment pre-flight | `Tag:Tag Existence`, `Changelog:Check Existence`, `Changelog:Lint`, `Common:Check:Library:Pin`, `Image:Check Existence`, `Chart:Check Existence`, `Chart:Check:README`, `Chart:Check:Dependency`, `Terraform:Check:README`, `Migration:Check Existence`, `Deploy:*:Validate:*` |
| `test` | Unit testing & code coverage reports | `Project:Unit:Test` (`.Node:Test:Unit`, `.Python:Test:Unit`, `.Go:Test:Unit`, `.Java:Test:Unit`), `Chart:UnitTest` (opt-in) |
| `build` | Compile code, package container images, package Helm charts | `Project:Build` (`.Node:Build`, `.Python:Build`, `.Java:Build`), `Image:Build`, `Chart:Build`, `SBOM:Generate` |
| `push` | Publish candidate artifacts to dev registries | `Image:Push`, `Chart:Push` |
| `security` | Trivy vulnerability, misconfiguration, license, secret scans | `Image:Scan`, `Chart:Scan`, `SBOM:Scan`, `Terraform:Scan`, `License:Scan`, `Git:Secret:Scan` |
| `qa` | Quality gates, SonarQube analysis, container verification | `Sonarqube`, `Terraform:Module:Test`, `.Image:Test` |
| `report` | Candidate manifest for the release | `Candidate:Register` |
| `deploy` | GitOps repository updates & sync | `Deploy:Komodo:<env>`, `Deploy:ArgoCD:<env>` |
| `release` | GitLab Release creation, Package Registry upload, artifact promotion | `Release:Prepare`, `Release:Transaction`. The child pipeline it starts has stages of its own, with `Release:Verify`, `Image:Promote`, `Chart:Promote`, `Release:Packages:Promote`, `Release:Upload`, `Release` and `Release:Notification:Teams` |
| `notify` | Webhook notifications (Microsoft Teams Adaptive Cards) | `Release:Notification:Teams`, in the release child pipeline |
| `trigger` | Child pipeline orchestration for monorepos | Sub-project trigger jobs |
| `destroy` | Infrastructure cleanup on pipeline failure | `Terraform:Module:Test:Destroy` |
| `.post` | Final pipeline cleanup | Reserved |

### Job responsibilities

An application pipeline separates dependency preparation, build and test. Jobs that exchange a
dependency cache share one cache identity and path.

| Job | Responsibility | Must not |
| --- | --- | --- |
| dependency download | Populate the dependency cache | compile, test or lint |
| `Project:Build` | Compile or bundle; emit the artifact later jobs consume | install ad hoc, run tests |
| `Project:Unit:Test` | Unit tests against the source tree | rebuild for packaging |

- Interpreted stacks with nothing to compile go dependencies → test; leave out the build job
  rather than adding a no-op.
- Linters that can run standalone do not depend on the dependency job, or a lint-only
  pipeline waits on, or fails without, a job it never needed.
- Key a cache on something only a reviewed change moves (a lockfile or a fixed stack key),
  never a branch name or other mutable ref that whoever can push it can poison.

---

## Execution Model & Trigger Strategy

### The Two-Tier Release Model

The library implements an enterprise **Two-Tier Release Model** designed for maximum developer velocity, zero redundant builds, and complete supply-chain compliance:

```mermaid
flowchart TD
    subgraph Tier1 ["Tier 1: Merge Request to Protected Master"]
        A["Developer opens MR to master"] --> B["🔍 Full Verification Suite"]
        B --> C["• Multi-linter suite & Unit tests<br/>• Candidate container image & Helm chart builds<br/>• Full Trivy CVE, Secret, License & SBOM Scans<br/>• SonarQube Quality Gate"]
    end

    subgraph Tier2 ["Tier 2: Merge into Protected Master"]
        D["MR Merged to master"] --> E["🚀 Pure Release Stamping & Direct Promotion (~15s)"]
        E --> F["• Extracts semantic version (.pre & init)<br/>• Fetches MR verification artifacts once via API ($CI_JOB_TOKEN)<br/>• Uploads 5 release packages to Generic Package Registry<br/>• Layerless OCI promotion with Crane & Helm (dev -> prod)<br/>• Creates official GitLab Release page & Git tag<br/>• Alerts Microsoft Teams"]
    end

    Tier1 --> Tier2
```

- **Silenced Feature Branches**: Direct pushes to developer branches (`dev`, `feature/*`) and MRs between non-master branches produce **0 pipelines**, eliminating wasteful runner consumption.
- **Master Branch Protection (Manual Triggers)**: Start manual workflows from a branch other than `master` or a protected `*/master`. There, `.verify-rules` leaves out every build, test, scan and push job, so only `deploy` and `release` do anything and a stable artifact cannot be overwritten.
- **Dual Deployment Integration**:
  - **`WORKFLOW: full-pipeline`**: Deployment jobs (`Deploy:Komodo:<env>` and `Deploy:ArgoCD:<env>`) appear directly in `stage: deploy` with manual 1-click play buttons (`when: manual`, `allow_failure: true`) that automatically pick up `APP_PUSH_VERSION` / `CHART_PUSH_VERSION` / `TAG` from `Common:Init`.
  - **`WORKFLOW: deploy`**: Targeted on-demand deploy running automatically (`when: on_success`) for the specified `$DEPLOY_TARGET` after validating inputs in `stage: .pre` and verifying existing images/charts in `stage: check`.
- **Most upstream `needs:` dependencies** are configured with `optional: true`, and only an upstream whose output a job cannot do without is not, so single-focus workflows run independently without waiting on skipped stages.

---

### Available Manual Workflows (`WORKFLOW`)

Triggered on demand via GitLab **Web UI (Run pipeline)** or **API triggers** using the `WORKFLOW` variable:

| `WORKFLOW` Value | Dynamic Pipeline Title | Description | Key Inputs |
| --- | --- | --- | --- |
| `full-pipeline` *(default)* | `▶️ Manual Full Pipeline Run` | Runs the complete end-to-end build, test, scan, package and push flow, with manual deploy buttons. | `TARGET_VERSION` *(optional)* |
| `build` | `▶️ Build & Unit Test` | Fast-track verification: resolves version, downloads dependencies, builds project, and executes unit tests without packaging images/charts. | — |
| `check` | `▶️ Release & Artifact Conflict Checks` | Standalone pre-flight guard: validates git tag availability, image tag, chart version in registry, chart docs, and dependencies without building. | — |
| `deploy` | `▶️ Deploy to <TARGET>` | Triggers targeted GitOps deployment to a specified platform & environment without building. | `DEPLOY_TARGET` *(required)*, `TARGET_VERSION` *(required)* |
| `image-build-and-push` | `▶️ Container Image Build & Push` | Builds Dockerfile/Buildah, publishes image tags to registry, and runs CVE scan. | — |
| `image-scan` | `▶️ Container Image Vulnerability Scan` | Authenticates and scans an existing remote image tag (stable `x.y.z` from prod, pre-release from dev). | `TARGET_VERSION` *(required)* |
| `chart-build-and-push` | `▶️ Helm Chart Package & Push` | Runs `helm lint`, packages and publishes to configured OCI or, with no `CHART_REGISTRY`, GitLab packages (`dev` for candidates, `stable` for releases). Runs a config scan. Values linting and dependency checks are **excluded** — use `lint` / `check` for those. | — |
| `chart-scan` | `▶️ Helm Chart Security & Config Scan` | Renders and scans local chart files, or pulls `TARGET_VERSION` from the selected OCI/GitLab package backend. | `TARGET_VERSION` *(optional)*, `HELM_TEST_VALUES` *(optional)* |
| `license-scanning` | `▶️ License Compliance Scan` | Audits local repository dependencies against open-source license compliance rules (always local). | — |
| `sbom-scanning` | `▶️ SBOM Generation & Security Scan` | Generates CycloneDX `sbom.cdx.json` from local repository and scans component packages for CVEs. | `SBOM_FILE` *(optional)* |
| `secret-scanning` | `▶️ Secret Scanning Security Audit` | Scans entire git history with Betterleaks for exposed API keys, secrets, and credentials (always local). | — |
| `release` | — | Runs the release once more, on `master` or a protected `*/master` only. | — |
| `sonarqube` | `▶️ SonarQube Code Quality Scan` | Runs `sonar-scanner` and checks quality gate metrics against SonarQube server. | — |
| `lint` | `▶️ Code & Config Linting` | Executes language linters (Biome, Ruff, Hadolint, yamllint, etc.) on local workspace. | — |

### Declaring `WORKFLOW` in a project

A project declares only the workflows it can run. An option whose providing module is not
included produces a pipeline with no jobs — a dead button in the Run-pipeline form — and a
module whose options are not declared hides working jobs. So every declared option needs its
module in `include:`, and every included module's options are declared. Inherit the full enum
from `common/` only when every module is included.

| Project shape | `WORKFLOW` options |
| --- | --- |
| Chart only (library or umbrella chart) | `full-pipeline`, `check`, `lint`, `chart-build-and-push`, `secret-scanning`; `chart-scan` only when remote scans by `TARGET_VERSION` are used; `CHART_DIR: '.'` when `Chart.yaml` is at the root |
| Application, no image or chart | `full-pipeline`, `build`, `check`, `lint`, `secret-scanning`, `sonarqube` |
| Application with an image, no chart | the above plus `image-build-and-push`, `image-scan` |
| Full service (application, image, chart, GitOps) | every module is included, so no local `WORKFLOW` block |
| Terraform module repository | `full-pipeline`, `check`, `lint`, `secret-scanning`; not `build`, where no Terraform job runs |

Each workflow admits one class of work:

| Workflow | Admits | Must not admit |
| --- | --- | --- |
| `check` | existence and drift checks: `Tag:Tag Existence`, `Common:Check:Library:Pin`, `Migration:Check Existence`, `Chart:Check Existence`, `Chart:Check:README`, `Chart:Check:Dependency`, `Image:Check Existence`, `Terraform:Check:README` | builds, pushes, scans, linters |
| `lint` | linters only | existence or drift checks, dependency downloads, builds |
| `build` | dependency download → `Project:Build` → `Project:Unit:Test` | image or chart packaging, pushes |
| `image-build-and-push` | `build` plus `Image:Build`, `Image:Push`, `.Image:Test`, `Image:Scan` | chart jobs |
| `chart-build-and-push` | `Chart:Lint`, `Chart:Check Existence`, `Chart:Check:README`, `Chart:Build`, `Chart:Push`, `Chart:Scan` | `Chart:Values:Lint`, `Chart:Check:Dependency`, application or image jobs |
| `image-scan` / `chart-scan` | the matching `*:Scan` and `*:Check Existence` | builds |
| `sonarqube`, `secret-scanning`, `license-scanning`, `sbom-scanning` | their own jobs only, and `Trivy:Cache:Warm` for the last two | everything else |
| `deploy` | `Workflow:Validate:Variables`, `Validate:*`, `Deploy:*` | builds, scans |

When a module must be included but one of its jobs does not apply, disable that job in the
project file instead of forking the template — for example `Trivy:Cache:Warm` in a repository
with no Trivy-backed scan:

```yaml
Trivy:Cache:Warm:
  rules:
    - when: never
```

---

### Comprehensive Execution Matrix

| # | Workflow / Trigger Mode | Trigger Source | Automatic? | Stage Count | Job Count | Scope & Primary Purpose |
| --- | --- | --- | :---: | :---: | :---: | --- |
| **1** | **MR to Protected Master** | `merge_request_event` to `master` / `*/master` (protected) | ✅ **Yes** | 11 | ~30 | **Full Verification Suite**: Linters, unit tests, candidate container image & chart builds, CVE security scans, and SonarQube quality gate. |
| **2** | **Production Release (Multi-Master)** | `push` / merge to `default_branch` (`master`) or protected `*/master` | ✅ **Yes** | 3, then 5 in the child pipeline | 4, then 7 | **Lightweight Release Tagging & OCI Promotion**: Stamped on merge (~15s). Restores verification artifacts from MR, promotes candidate image/chart to prod via Crane & Helm, creates GitLab release, stamps Git tag, and alerts Teams. Zero builds/tests/scans. |
| **3** | **Branch Push & Non-Master MR** | `push` to `dev` / `feature/*` or MR to `dev` | ❌ **No** | 0 | 0 | **Silenced / No Pipeline**: Prevents wasteful runner minute consumption on developer branch commits. |
| **4** | **Deploy (Komodo / ArgoCD)** | `web` / `api` (`WORKFLOW: deploy`) | 🔘 **Manual** | 3 | 3 | **Targeted GitOps Deployment**: Validates target in `.pre`, verifies image/chart existence in `check`, and deploys directly without rebuilding. |
| **5** | **Container Image Scan** | `web` / `api` (`WORKFLOW: image-scan`) | 🔘 **Manual** | 4 | 4 | **Remote Image Scan**: Validates `TARGET_VERSION` in `.pre`, checks existence in registry (`check`), and executes Trivy scan (`security`). |
| **6** | **Helm Chart Scan** | `web` / `api` (`WORKFLOW: chart-scan`) | 🔘 **Manual** | 4 | 4 | **Helm Security Scan**: Validates chart target in `.pre`, checks existence (`check`), renders templates, and runs Trivy scan (`security`). |
| **7** | **Git Secret Scan** | `web` / `api` (`WORKFLOW: secret-scanning`) | 🔘 **Manual** | 1 | 1 | **Secret Audit**: Scans full git commit history for credentials and leaked tokens (isolated, zero `.pre` / `init` overhead). |
| **8** | **License Compliance Scan** | `web` / `api` (`WORKFLOW: license-scanning`) | 🔘 **Manual** | 2 | 2 | **Open Source Audit**: Validates dependency licenses against compliance policies (isolated, zero `.pre` / `init` overhead). |
| **9** | **SBOM Generation & Scan** | `web` / `api` (`WORKFLOW: sbom-scanning`) | 🔘 **Manual** | 3 | 3 | **SBOM Audit**: Generates CycloneDX SBOM and scans component inventory for vulnerabilities (isolated, zero `.pre` / `init` overhead). |
| **10** | **SonarQube Analysis** | `web` / `api` (`WORKFLOW: sonarqube`) | 🔘 **Manual** | 1 | 1 | **Code Quality Gate**: Runs SonarScanner and checks coverage & quality gates (isolated, zero `.pre` / `init` overhead). |
| **11** | **Multi-Linter Suite** | `web` / `api` (`WORKFLOW: lint`) | 🔘 **Manual** | 2 | 5 | **Unified Linting**: Executes Biome, Docker Hadolint, Helm lint, values lint, and changelog linters (isolated, zero `.pre` / `init` overhead). |
| **12** | **Image Build & Push** | `web` / `api` (`WORKFLOW: image-build-and-push`) | 🔘 **Manual** | 7 | 9 | **Isolated Image Pipeline**: Builds container image, executes unit tests, scans, and pushes to registry. |
| **13** | **Chart Build & Push** | `web` / `api` (`WORKFLOW: chart-build-and-push`) | 🔘 **Manual** | 7 | 8 | **Isolated Chart Pipeline**: Lints, packages, scans and publishes to the selected chart backend. Jobs: `Common:Init`, `Trivy:Cache:Warm`, `Chart:Lint`, `Chart:Check Existence`, `Chart:Check:README`, `Chart:Build`, `Chart:Push`, `Chart:Scan`. |
| **14** | **Manual Full Pipeline** | `web` / `api` (`WORKFLOW: full-pipeline`) | 🔘 **Manual** | 10 | 26+ | **Manual End-to-End Run**: Full pipeline executed on demand with 1-click manual deploy buttons (`when: manual`) for instant GitOps deployment. |
| **15** | **Build & Unit Test** | `web` / `api` (`WORKFLOW: build`) | 🔘 **Manual** | 5 | 5 | **Isolated Build**: Version resolution, dependency installation, project build, and unit tests without container/chart builds. |
| **16** | **Release Prerequisites Check** | `web` / `api` (`WORKFLOW: check`) | 🔘 **Manual** | 3 | 8 | **Pre-flight Release Verification**: Verifies tag, library pins, remote image, remote chart, README sync, and dependency rules. |

---

## End-to-End Workflow DAGs & Architecture

### 1. Automatic Merge Request Verification (`🔍 MR Verification`)

> **Trigger:** Merge Request targeting protected `master` or protected `*/master`.  
> **Purpose:** Verifies 100% of code quality, unit tests, container builds, Helm packaging, CVE scans, and SonarQube quality gates prior to merging.

```mermaid
flowchart TD
    subgraph Pre_And_Init [Stage: .pre & init]
        PVI["Project:Version:Init"] --> CI["Common:Init"]
    end

    subgraph Lint_Stage [Stage: lint]
        CI --> DL["Docker:Lint"]
        CI --> CL["Chart:Lint"]
        CI --> CVL["Chart:Values:Lint"]
        CI --> NL["Node:Lint"]
    end

    subgraph Prepare_Stage [Stage: prepare]
        CI --> NDD["Node:Dependency:Download"]
    end

    subgraph Build_And_Test [Stage: build & test]
        NDD --> PB["Project:Build"]
        NDD --> PUT["Project:Unit:Test"]
        PB --> IB["Image:Build"]
        CL --> CB["Chart:Build"]
        CI --> SG["SBOM:Generate"]
    end

    subgraph Security_And_QA [Stage: security & qa]
        IB --> IS["Image:Scan"]
        CL --> CS["Chart:Scan"]
        SG --> SS["SBOM:Scan"]
        CI --> GSS["Git:Secret:Scan"]
        CI --> LS["License:Scan"]
        PB & PUT --> SQ["Sonarqube"]
    end

    subgraph Pre_Release_Checks [Stage: check]
        CI --> CLNT["Changelog:Lint"]
        CI --> TTE["Tag:Tag Existence"]
        CI --> ICE["Image:Check Existence"]
        CI --> CCE["Chart:Check Existence"]
        CI --> CCD["Chart:Check:Dependency"]
        CI --> CCR["Chart:Check:README"]
    end
```

---

### 2. Fast-Track Production Release Tagging & OCI Promotion (`🚀 Production Release`)

> **Trigger:** Merge Request merged into `default_branch` (`master`) or protected `*/master`.  
> **Philosophy:** Pure lightweight release stamping (~15 seconds) with zero redundant compilation, unit testing, or re-scanning.  
> **Candidate Resolution & Serialized Promotion (1.13.0+):**
>
> 1. `Common:Init` on `master` authoritatively queries the GitLab API (`/projects/:id/repository/commits/:sha/merge_requests`) and commit ancestry to verify the merged MR and its latest head pipeline `#<UPSTREAM_PIPELINE_ID>`. Direct pushes to release branches without a merged MR are rejected immediately.
> 2. `Release:Prepare` downloads the immutable `candidate.json` manifest published by `Candidate:Register` during MR verification and renders the downstream `release-pipeline.yml` specification.
> 3. `Release:Transaction` holds `resource_group: production-release` with `strategy: depend`, atomically executing all release operations in an isolated child pipeline.
> 4. `Release:Verify` validates the candidate manifest, confirms all source artifacts and digests exist, and guards against version collisions.
> 5. `Image:Promote` uses **Crane** for layerless OCI copy: copies candidate directly from dev to production preserving source digest without label mutation, and applies SemVer-aware alias tags (`latest`, `MAJOR`, `MINOR`).
> 6. `Chart:Promote` pulls the candidate from the dev repository, verifies its SHA256 against `candidate.json`, and publishes to the production repository without fallback repackaging.
> 7. `Release:Packages:Promote` promotes all declared packages in `.gitlab/release-packages.yml` to stable Generic Packages with SHA256 verification and idempotency.
> 8. `Release:Upload` restores the release notes and verification reports from exact producing job IDs recorded in `candidate.json` and publishes release assets idempotently.
> 9. `Release` creates the official GitLab Release page and Git tag `${TAG}`.
> 10. `Release:Notification:Teams` sends an Adaptive Card release summary to Microsoft Teams.

```mermaid
flowchart LR
    subgraph Pre_And_Init ["Stage: .pre & init"]
        PVI["Project:Version:Init"] --> CI["Common:Init<br/><i>(Authoritatively resolves MR & candidate)</i>"]
    end

    subgraph Master_Orchestrator ["Stage: release"]
        CI --> RP["Release:Prepare<br/><i>(Validates candidate.json & generates child pipeline)</i>"]
        RP --> RT["Release:Transaction<br/><i>(Holds resource_group: production-release)</i>"]
    end

    subgraph Child_Release ["Downstream Child Pipeline (Locked)"]
        RV["Release:Verify"] --> IP["Image:Promote<br/><i>(crane copy, SemVer aliases)</i>"]
        RV --> CP["Chart:Promote<br/><i>(Verified SHA256)</i>"]
        RV --> PK["Release:Packages:Promote<br/><i>(Declarative Packages)</i>"]
        IP & CP & PK --> RU["Release:Upload<br/><i>(Restores reports & uploads assets)</i>"]
        RU --> REL["Release<br/><i>(GitLab Release & Tag)</i>"]
        REL --> TEAMS["Release:Notification:Teams"]
    end

    RT -->|trigger depend| Child_Release
```

---

### 3. GitOps Targeted Deployment (`WORKFLOW: deploy`)

```mermaid
flowchart LR
    subgraph Komodo [Komodo Flow]
        WVV_K["Workflow:Validate:Variables<br/>[.pre]"] --> DKV["Deploy:Komodo:Validate:Image<br/>[check]"]
        DKV --> DK["Deploy:Komodo<br/>[deploy]"]
    end

    subgraph ArgoCD [ArgoCD Flow]
        WVV_A["Workflow:Validate:Variables<br/>[.pre]"] --> DAVC["Deploy:ArgoCD:Validate:Chart<br/>[check]"]
        WVV_A --> DAVI["Deploy:ArgoCD:Validate:Image<br/>[check]"]
        DAVC & DAVI --> DA["Deploy:ArgoCD<br/>[deploy]"]
    end
```

---

### 4. Standalone Quality & Security Audits

```mermaid
flowchart LR
    subgraph Image_Scan ["WORKFLOW: image-scan"]
        WVV1["Workflow:Validate:Variables<br/>[.pre]"] --> ICE1["Image:Check Existence<br/>[check]"]
        TCW1["Trivy:Cache:Warm<br/>[prepare]"] --> IS1["Image:Scan (Trivy Remote)<br/>[security]"]
    end

    subgraph Chart_Scan ["WORKFLOW: chart-scan"]
        WVV2["Workflow:Validate:Variables<br/>[.pre]"] --> CCE1["Chart:Check Existence<br/>[check]"]
        TCW2["Trivy:Cache:Warm<br/>[prepare]"] --> CS1["Chart:Scan (Trivy Config)<br/>[security]"]
    end

    subgraph Secret_Scan ["WORKFLOW: secret-scanning"]
        GSS1["Git:Secret:Scan (Betterleaks)<br/>[security]"]
    end

    subgraph License_Scan ["WORKFLOW: license-scanning"]
        LS1["License:Scan (Trivy License)<br/>[security]"]
    end

    subgraph SBOM_Scan ["WORKFLOW: sbom-scanning"]
        SG1["SBOM:Generate<br/>[build]"] --> SS1["SBOM:Scan<br/>[security]"]
    end

    subgraph Sonar_Scan ["WORKFLOW: sonarqube"]
        SQ1["Sonarqube (SAST & Quality)<br/>[qa]"]
    end

    subgraph Lint_Scan ["WORKFLOW: lint"]
        LNT1["Chart & Docker & Code Linters<br/>[lint]"]
    end
```

[Documentation index](../README.md)
