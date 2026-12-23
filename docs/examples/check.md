# 10. Standalone Release Prerequisites & Conflict Check (`WORKFLOW: check`)

Pre-flight dry-run guard to verify release availability, tag uniqueness, container image/chart conflicts, README documentation sync, and dependency rules before merging code:

```yaml
# .gitlab-ci.yml
variables:
  RELEASE_VERSION: 1.0.0
  IMAGE_REPOSITORY: myorg/web-app
  CHART_REPOSITORY: myorg/helm

include:
  - remote: 'https://raw.githubusercontent.com/grootan-devops/gitlab-ci-library/<version>/common/.gitlab-ci.yml'
  - remote: 'https://raw.githubusercontent.com/grootan-devops/gitlab-ci-library/<version>/chart/.gitlab-ci.yml'
  - remote: 'https://raw.githubusercontent.com/grootan-devops/gitlab-ci-library/<version>/image/.docker.gitlab-ci.yml'
  - remote: 'https://raw.githubusercontent.com/grootan-devops/gitlab-ci-library/<version>/image/.gitlab-ci.yml'
  - remote: 'https://raw.githubusercontent.com/grootan-devops/gitlab-ci-library/<version>/nodejs/.gitlab-ci.yml'

Project:Version:Init:
  extends: .Node:Project:Version:Init
```

> **Trigger via GitLab UI / API / Rules**:
>
> - Manual Web Dispatch: Set variable `WORKFLOW = "check"`
> - **Executed Stages & Jobs**:
>   1. `.pre`: `Project:Version:Init`
>   2. `init`: `Common:Init`
>   3. `check`:
>      - `Tag:Tag Existence` (asserts that no GitLab Release exists for the tag)
>      - `Image:Check Existence` (asserts remote image tag is available)
>      - `Chart:Check Existence` (asserts availability in configured OCI, or GitLab packages when `CHART_REGISTRY` is empty)
>      - `Chart:Check:README` (verifies committed README.md matches helm-docs)
>      - `Chart:Check:Dependency` (ensures no dev registry dependencies exist)
>      - `Common:Check:Library:Pin` (rejects includes that pin a branch, a commit or a pre-release)

[Documentation index](../../README.md)
