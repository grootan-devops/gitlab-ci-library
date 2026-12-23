# mono

- **Root Pipeline (`mono/.gitlab-ci.yml`)**: Sets the `trigger` stage and the pipeline name. The project declares the trigger job of each child, with its `rules: changes:`.
- **Child Pipeline (`common/.mono.gitlab-ci.yml`)**: Sets the pipeline name and `when: always` for parent-triggered runs. Include it next to `common/.gitlab-ci.yml` and the modules the child needs.

[Documentation index](../../README.md)
