# Reusable github workflows

- [Go CI](.github/workflows/go-ci.yaml)

_This workflow is indended for Go libraries, ie. projects that don't produce binaries_

in caller repo

```yaml
name: CI
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
    types:
      - opened
      - synchronize
      - reopened
  workflow_dispatch:

permissions:
  contents: read

jobs:
  ci:
    uses: rkosegi/github-workflows/.github/workflows/go-ci.yaml@6b051e22fcf9056ff77e553d6307a6d9b361b438 # v0.0.7
    secrets:
      CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}
```

Used by [tuya-proto](https://github.com/rkosegi/tuya-proto/actions/workflows/ci.yaml)

- [Go CodeQL](.github/workflows/go-codeql.yaml)

_This workflow perform codeQL scan of Go code + gh actions in caller project._

in caller repo

```yaml
name: CodeQL Advanced
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
  schedule:
    - cron: 36 2 * * 4
permissions:
  contents: read

jobs:
  analyze:
    permissions:
      security-events: write
      packages: read
      actions: read
      contents: read
    uses: rkosegi/github-workflows/.github/workflows/go-codeql.yaml@4e72bf6923cf6736289dba967759304e0a6d67f3 # v0.0.10

```

Used by [go-korek](https://github.com/rkosegi/go-korek/actions/workflows/go-codeql.yaml)


- [Dependency review](.github/workflows/dependency-review.yaml)

_This workflow scans project dependencies on PR event_

in caller repo

```yaml
name: Dependency Review
on:
  pull_request:

permissions:
  contents: read

jobs:
  dependency-review:
    uses: rkosegi/github-workflows/.github/workflows/dependency-review.yaml@6b051e22fcf9056ff77e553d6307a6d9b361b438 # v0.0.7
```

Used by [yaml-pipeline](https://github.com/rkosegi/yaml-pipeline/actions/workflows/dependency-review.yaml)

- [GH pages](.github/workflows/gh-pages.yaml)

_Use this workflow to publish content, such as documentation to the GitHub pages_.

in caller repo

```yaml
name: Deploy docs to gh pages
on:
  push:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read

jobs:
  pages:
    permissions:
      contents: read
      pages: write
      pull-requests: write
      issues: write
      id-token: write
    uses: rkosegi/github-workflows/.github/workflows/gh-pages.yaml@6b051e22fcf9056ff77e553d6307a6d9b361b438 # v0.0.7
```

- [labeler](.github/workflows/labeler.yaml)

_This workflow adds labels to the PR, based on configuration in caller repository._

in caller repo

```yaml
name: Pull Request Labeler
on:
  pull_request_target:
    types:
      - opened
      - synchronize

permissions:
  contents: read

jobs:
  label-pr:
    permissions:
      pull-requests: write
      issues: write
    uses: rkosegi/github-workflows/.github/workflows/labeler.yaml@6b051e22fcf9056ff77e553d6307a6d9b361b438 # v0.0.7
    secrets:
      token: ${{ secrets.GITHUB_TOKEN }}
```

Used by [yaml-pipeline](https://github.com/rkosegi/yaml-pipeline/actions/workflows/labeler.yaml)

- [release on tag](.github/workflows/release-on-tag.yaml)

_This workflow creates release, whenever tag with pattern `v*` is pushed to git._

in caller repo

```yaml
name: Create release on tag push
on:
  push:
    tags:
      - v*

permissions:
  contents: read

jobs:
  release:
    permissions:
      contents: write
    uses: rkosegi/github-workflows/.github/workflows/release-on-tag.yaml@6b051e22fcf9056ff77e553d6307a6d9b361b438 # v0.0.7
```

Used by [slog-config](https://github.com/rkosegi/slog-config/actions/workflows/release-on-tag.yaml)

- [stale](.github/workflows/stale.yaml)

_This workflow checks for stale issues or pull requests in caller repo._

in caller repo

```yaml
name: Close inactive issues
on:
  schedule:
    - cron: 30 2 * * 1
  workflow_dispatch:
permissions:
  contents: read
jobs:
  check:
    permissions:
      issues: write
      pull-requests: write
    uses: rkosegi/github-workflows/.github/workflows/stale.yaml@3f94b45bdf0a73674977a47fb1c268edbb276f4b # v0.0.21
```

Used by
  - [k8s-footprint-exporter](https://github.com/rkosegi/k8s-footprint-exporter/actions/workflows/stale.yaml)
  - [netflow-collector](https://github.com/rkosegi/netflow-collector/actions/workflows/stale.yaml)
  - [jdownloader-go](https://github.com/rkosegi/jdownloader-go/actions/workflows/stale.yaml)
