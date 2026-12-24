# python

Python service lifecycle management powered by `uv`, Ruff, and MyPy.

Consumers define `Python:Dependency:Download` by extending `.Python:12` and
`.Python:Dependency:Download`. This stack-scoped job warms the `.uv` cache under
`PROJECT_CACHE_KEY`; give `Image:Build` a `cache:` block with the same key and path for
offline dependency installation in the Dockerfile. See the [complete Python example](../examples/python.md).

A Python 3.14 project extends `.Python:14` instead, in every job, and builds its image from
`${PYTHON_314_MICRO_BASE_IMAGE}`. The anchor sets `UV_PYTHON: "3.14"`, which wins over `.python-version`, so `uv`
uses the toolkit's Python 3.14 and downloads none.

The `.Python:12` CI anchor uses the toolkit's Python 3.12 build image (not the production
micro image) and clears its container entrypoint with `entrypoint: [""]`.
GitLab Runner supplies the shell command; do not override this with `["/bin/bash"]`,
which can cause Bash to interpret Runner's shell executable as a script and fail with
`cannot execute binary file`. Consumers extending `.Python:12` inherit this setting.
The production `${PYTHON_312_MICRO_BASE_IMAGE}` is used by the Dockerfile only.

```mermaid
flowchart LR
    PVI[".Python:Project:Version:Init<br/>[stage: .pre]"] --> CI["Common:Init<br/>[stage: init]"]
    CI --> PDD[".Python:Dependency:Download<br/>[stage: prepare]"]
    PDD --> PLR["Python:Lint:Ruff<br/>[stage: lint]"]
    PDD --> PLM["Python:Lint:MyPy<br/>[stage: lint]"]
    PDD --> PTU[".Python:Test:Unit<br/>[stage: test]"]
    PDD --> PB[".Python:Build<br/>[stage: build]"]
```

| Job / Template | Type | Stage | Description |
| --- | --- | --- | --- |
| `.Python:12` | Template | — | Python 3.12 CI build image + `.uv` cache; entrypoint is cleared for GitLab Runner. |
| `.Python:14` | Template | — | The same for Python 3.14, with `UV_PYTHON` set to `3.14`. |
| `.Python:Project:Version:Init` | Template | `.pre` | Extracts version from `pyproject.toml`. |
| `.Python:Dependency:Download` | Template | `prepare` | Warms `.uv` cache via `uv sync --frozen --no-install-project --no-install-workspace`. |
| `.Python:Build` | Template | `build` | Compiles wheel/sdist archives to `dist/` via `uv build --offline`. |
| `Python:Lint:Ruff` | Job | `lint` | `ruff check`: linting, import order and code style. |
| `Python:Lint:MyPy` | Job | `lint` | `mypy`: static type checking. |
| `.Python:Test:Unit` | Template | `test` | Unit test execution base with JUnit report collection. |

Both `Python:Lint:*` jobs skip the `.venv` and `.uv` directories.

## Project rules

- Install from the lockfile — `uv sync --frozen` or `pip install --require-hashes` — so CI
  cannot resolve a different tree than the one reviewed.
- A containerised service has no build job: dependencies, then tests.
- The linters come from the toolkit image and see no installed packages: set
  `ignore_missing_imports = true` for MyPy, or its missing imports fail the job.
- The linters run on Python 3.12. For a 3.14 project set `python_version = "3.14"` for MyPy and
  `target-version = "py314"` for Ruff.
- Ruff also sorts imports and checks style: select its `I`, `E` and `W` rules in `pyproject.toml`. Its default
  selection leaves most of `E` and `W` out.

[Documentation index](../../README.md)
