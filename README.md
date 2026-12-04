# workflows
Shared GitHub workflows

## Docker Publish

Builds a Docker image and pushes it to `ghcr.io`. See [docker-publish.yml](.github/workflows/docker-publish.yml) for the available inputs and outputs.

### Basic example

```yaml
name: Publish
on:
  push:
    branches: [main]
    tags: ["v*"]

jobs:
  docker:
    uses: ktb-soft/workflows/.github/workflows/docker-publish.yml@main
    permissions:
      contents: read
      packages: write
```

### Full example

Every input set explicitly, with the outputs consumed by a follow-up job. Pull requests build without pushing.

```yaml
name: Publish
on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:

jobs:
  docker:
    uses: ktb-soft/workflows/.github/workflows/docker-publish.yml@main
    permissions:
      contents: read
      packages: write
    with:
      # Image name without the registry. Default: the calling repository.
      image-name: ktb-soft/my-app
      # Build context path. Default: "."
      context: ./app
      # Path to the Dockerfile. Default: "<context>/Dockerfile"
      dockerfile: ./app/Dockerfile.prod
      # Comma-separated target platforms. Default: "linux/amd64"
      platforms: linux/amd64,linux/arm64
      # Newline-separated build args. Default: none
      build-args: |
        NODE_VERSION=22
        GIT_SHA=${{ github.sha }}
      # Push the image. Default: true
      push: ${{ github.event_name != 'pull_request' }}
      # Runner label. Default: "ubuntu-latest"
      runs-on: ubuntu-latest

  summary:
    needs: docker
    if: github.event_name != 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - name: Report published image
        env:
          IMAGE: ${{ needs.docker.outputs.image }}
          DIGEST: ${{ needs.docker.outputs.digest }}
          TAGS: ${{ needs.docker.outputs.tags }}
        run: |
          {
            echo "### Published \`$IMAGE@$DIGEST\`"
            echo '```'
            echo "$TAGS"
            echo '```'
          } >> "$GITHUB_STEP_SUMMARY"
```

### Trigger on release

Publishes when a GitHub release is published. The image version comes from the release's tag, so a release tagged `v1.2.3` is published as `1.2.3`, `1.2`, `1` and `latest`. Don't combine this with a tag push trigger, or the image is built twice.

```yaml
name: Publish
on:
  release:
    types: [published]

jobs:
  docker:
    uses: ktb-soft/workflows/.github/workflows/docker-publish.yml@main
    permissions:
      contents: read
      packages: write
```

### Trigger on tag

Publishes when a semver git tag is pushed. Pushing `v1.2.3` publishes the image as `1.2.3`, `1.2`, `1` and `latest`.

```yaml
name: Publish
on:
  push:
    tags: ["v*.*.*"]

jobs:
  docker:
    uses: ktb-soft/workflows/.github/workflows/docker-publish.yml@main
    permissions:
      contents: read
      packages: write
```
