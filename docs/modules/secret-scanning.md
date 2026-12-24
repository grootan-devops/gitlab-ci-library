# secret-scanning

```mermaid
flowchart LR
    CI["Common:Init<br/>[stage: init]"] --> GSS["Git:Secret:Scan<br/>[stage: security]"]
```

`Git:Secret:Scan` (stage `security`): Betterleaks secret detection over the commits of the merge request, and over the complete history in manual runs. Detected secrets are masked from job logs.

A repository with findings already in its history — typically a fork — keeps the job and
commits a `.betterleaksignore` at its root instead of disabling the scan. Each entry is the
SHA-256 fingerprint of one reviewed value (`betterleaks fingerprint`), and it suppresses that
value wherever it appears. List only values that were revoked or are not secrets. Inline
`gitleaks:allow` comments are ignored (`--no-allow-signatures`), and `.gitleaksignore` is not
read.

Exceptions for whole paths or rules go into `.betterleaks.toml` (or `.gitleaks.toml`) at the root, as `prefilter` and `filter`
expressions of [Betterleaks 2](https://github.com/betterleaks/betterleaks/blob/v2.0.3/docs/config.md#filtering). Keep
`useDefault = true` under `[extend]`, or no built-in rule runs. Found secrets are never tried against their provider.

[Documentation index](../../README.md)
