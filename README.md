# Image build with retry

A GitHub Action that builds a container image with Buildx and either pushes
it by digest for a later multi-platform assembly, pushes it with tags, or
loads it into the local Docker engine. It wraps the steps every build job in
this account's image repositories repeats:

- sets up QEMU when asked, for platforms the runner can't execute natively
- pre-pulls the buildkit image with retries (Docker Hub pulls intermittently
  fail with a transient 5xx during builder bootstrap) and sets up Buildx;
  both happen once per job, later calls reuse the builder; with `buildx`
  off it builds with the Docker engine's default builder instead
- logs in to the registry, retrying a failed login once after the same pause
  as a failed build
- builds, and retries a failed build once after a pause, since a transient
  registry error (e.g. a GHCR auth timeout while resolving the base image)
  otherwise fails the whole job
- in digest mode, uploads the digest as an artifact for
  [its-me/action.image.assemble](https://github.com/its-me/action.image.assemble)

Together with action.image.assemble and
[its-me/action.image.mirror](https://github.com/its-me/action.image.mirror)
it covers the build, assemble and mirror stages of a multi-platform image
pipeline.

## Usage

### Digest mode (multi-platform builds)

Each matrix job pushes its platform image by digest and uploads the digest
as `<prefix>-<platform with / replaced by ->`:

```yaml
build:
  runs-on: ${{ matrix.runner }}
  permissions:
    contents: read
    packages: write
  strategy:
    matrix:
      include:
        - { platform: linux/amd64, runner: ubuntu-latest }
        - { platform: linux/arm64, runner: ubuntu-24.04-arm }
        - { platform: linux/riscv64, runner: ubuntu-latest, qemu: true }
  steps:
    - uses: actions/checkout@v7

    - uses: its-me/action.image.build@v0
      with:
        image: ghcr.io/its-me/workflow
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
        platform: ${{ matrix.platform }}
        qemu: ${{ matrix.qemu }}
        prefix: digest
        build-args: VERSION=1.2.3

assemble:
  needs: build
  runs-on: ubuntu-slim
  permissions:
    contents: read
    packages: write
  steps:
    - uses: its-me/action.image.assemble@v1
      with:
        image: ghcr.io/its-me/workflow
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
        pattern: digest-*
        tags: 1.2.3 latest
```

### Tags mode

```yaml
    - uses: its-me/action.image.build@v0
      with:
        image: ghcr.io/its-me/workflow
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
        file: Dockerfile.simple
        tags: simple-1.2.3 simple
```

### Load mode

Builds into the local Docker engine, e.g. to inspect the image before the
real build. `registry` is set because the local image name doesn't name one
but the Dockerfile's base image needs a login:

```yaml
    - uses: its-me/action.image.build@v0
      with:
        image: my-image
        load: true
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}

    - run: docker run --rm my-image cat /etc/os-release
```

### Without a Buildx builder

With `buildx: false` the image is built by the Docker engine's own `default`
builder, as `docker/build-push-action` does when no builder has been set up:
no buildkit image is pulled and the pushed image is a plain single-platform
manifest without provenance attestations. Digest mode isn't available then.

```yaml
    - uses: its-me/action.image.build@v0
      with:
        image: ghcr.io/its-me/android-sdk
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
        buildx: false
        tags: tools-1.2.3 tools
```

## Inputs

| Name          | Description | Default |
| ------------- | ----------- | ------- |
| `image`       | Image repository, e.g. `ghcr.io/its-me/workflow`. Plain tag names in `tags` are pushed to it, and in digest mode the image is pushed to it by digest. In load mode it is the local image name. | _(none)_ |
| `prefix`      | Digest mode: push by digest and upload the digest as an artifact named `<prefix>-<platform with / replaced by ->`. Requires `platform`. Set either `prefix` or `tags`/`load`. | `''` |
| `tags`        | Tags mode: whitespace-separated list of tags to push. A plain tag name (no `:` or `/`) is pushed to `image`; anything else is used as a full image reference. | `''` |
| `load`        | Load mode: load the image into the local Docker engine instead of pushing it, tagged with `tags` (default `latest`). | `false` |
| `platform`    | Platform to build for, e.g. `linux/arm64`. | runner's platform |
| `qemu`        | Set up QEMU first, for platforms the runner can't execute natively. | `false` |
| `buildx`      | Set up a Buildx builder (docker-container driver). `false` builds with the Docker engine's default builder: no buildkit pull and no provenance attestations, but no digest mode. | `true` |
| `context`     | Build context. | `.` |
| `file`        | Path to the Dockerfile. | `Dockerfile` in the context |
| `build-args`  | Newline-separated list of build arguments (`NAME=value`). | `''` |
| `secrets`     | Newline-separated list of build secrets (`id=value`), mounted with `RUN --mount=type=secret,id=<id>`; unlike build arguments they don't end up in the image or its build history. | `''` |
| `registry`    | Registry to log in to. Defaults to the one derived from `image`: its first path segment when that contains a `.` or `:` or is `localhost`, otherwise Docker Hub. | derived |
| `username`    | Username for logging in to the registry. No login happens when empty. | `''` |
| `password`    | Password or token for logging in to the registry. | `''` |
| `retry-delay` | Seconds to wait before retrying a failed login or build. | `30` |

## Outputs

| Name      | Description |
| --------- | ----------- |
| `digest`  | Digest of the built image. |
| `imageid` | Image ID of the built image. |

## License

[MIT](LICENSE)
