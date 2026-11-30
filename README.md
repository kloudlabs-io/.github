# kloudlabs-io/.github

Shared GitHub configuration for [KloudLabs](https://kloudlabs.io) repositories.

## Reusable workflows

### `terraform-module.yml`

CI for Terraform module repositories, such as those created from [`terraform-aws-module-template`](https://github.com/kloudlabs-io/terraform-aws-module-template).

| Job          | What it checks                                                                                |
| ------------ | --------------------------------------------------------------------------------------------- |
| `pre-commit` | Runs the repository's own `.pre-commit-config.yaml` on all files                              |
| `gitleaks`   | Scans the full Git history for secrets; the local hook only sees staged changes               |
| `test`       | Runs `terraform test`; tests use mock providers, so no cloud credentials are needed           |
| `pr-title`   | Checks that the PR title follows [Conventional Commits](https://www.conventionalcommits.org/) |
| `checks`     | Passes only when the jobs above pass; make it the one required status check                   |

The `pre-commit` job installs the tools the hooks call but don't install themselves: Terraform, TFLint, terraform-docs and Trivy.
It skips the `gitleaks` hook, which the `gitleaks` job replaces, and `no-commit-to-branch`, which would fail on every push to `main`.
All tool versions are pinned in the workflow and kept current by Renovate.

Call it from a module repository, pinned to a release of this repository:

```yaml
name: ci

on:
  pull_request:
  push:
    branches: [main]

permissions: {}

jobs:
  ci:
    uses: kloudlabs-io/.github/.github/workflows/terraform-module.yml@<commit SHA> # vX.Y.Z
    permissions:
      contents: read
      pull-requests: read
```

The required status check is then named `ci / checks`.

| Input               | Default          | Description                                    |
| ------------------- | ---------------- | ---------------------------------------------- |
| `terraform-version` | A pinned release | Terraform version for pre-commit and the tests |

## Releases

Tag a release (`vX.Y.Z`) after changing a reusable workflow.
Renovate then updates the pinned commit in each caller.

## License

[MIT](LICENSE)
