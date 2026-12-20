# Major Version Tag GitHub Action

This repository provides a reusable GitHub Action for updating a repo's major version tag. For example, when triggered
for a new tag `v1.2.3`, this will create or update the `v1` tag to point to `v1.2.3`. The primary intended use case
is GitHub Action repos, to align with the
[versioning recommendations](https://github.com/actions/toolkit/blob/master/docs/action-versioning.md#recommendations).

## Installation

### Requirements

- The workflow job needs the `contents: write` permission, because the action pushes the major version tag.
- The repository must be checked out in an earlier step (for example with `actions/checkout`).
- The workflow must run for a tag ref. Tags must start with `v` followed by a number (for example `v1.2.3`); the
  major version tag is derived from that prefix. For other refs the action cancels the run.

### Install

No installation is needed. Reference the action in a workflow step:

```yaml
uses: minvws/action-major-version-tag@v1
```

## Configuration

This action has no inputs.

## Usage

To use the action, add it to a workflow in your repository:

```yaml
name: Major version tag

on:
  workflow_dispatch:
  push:
    tags: ["v[0-9]+.*"]

jobs:
  major-version-tag:
    name: Major version tag
    permissions:
      contents: write
    runs-on: ubuntu-24.04
    steps:
      - name: Checkout repository
        uses: actions/checkout@v5

      - name: Create or update major version tag
        uses: minvws/action-major-version-tag@v1
```

Please note that this action requires the `contents: write` permission.

In this basic example, the workflow is executed automatically whenever a `v[0-9]+.*` tag is pushed. And thanks to the
`workflow_dispatch` trigger it can also be executed manually from the repository's Actions tab (select a tag as the
ref; for branch refs the action exits early).

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull request on the
[GitHub repository](https://github.com/minvws/action-major-version-tag).
For non-trivial changes, we recommend opening an issue first so we can discuss your planned changes.
This increases the chance that your pull request will be accepted.

Git commits must be signed. Please check the
[Signing commits documentation on GitHub](https://docs.github.com/en/github/authenticating-to-github/signing-commits).

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
