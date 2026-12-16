# Releases and container registries

The [Release workflow](https://github.com/kinouzero/scoretrackrr/blob/master/.github/workflows/ci.yml) publishes a GitHub release and pushes the web and GranBoard relay images to both GitHub Container Registry (GHCR) and Docker Hub. Platforms are `linux/amd64` and `linux/arm64`.

## Publication conditions

Only pushing a stable version tag such as `v1.2.3` starts the release workflow. The tag must point to a commit contained in the remote `master` history, and its version must exactly match `package.json`. Lightweight and annotated tags both work. Tags on unmerged branches, prerelease/build suffixes, leading-zero versions and other events are rejected. An older commit still contained in `master` is eligible; the tag does not have to point at the current tip.

The workflow refreshes `origin/master` and verifies the tag/event/checkout commit before testing, then repeats the gate before publishing. The [quality job](https://github.com/kinouzero/scoretrackrr/blob/master/.github/workflows/ci.yml) must pass its type, documentation, lint, unit, build and Chromium/WebKit checks. Branch pushes and pull requests only run quality checks; they do not publish. A manual run normally performs verification. A maintainer can provide a published stable tag on a manual run from master to backfill its relay image. This builds the tagged relay source and uses the same relay build step. The web image and GitHub release are skipped by this run.

## Workflow conventions

The single `CI` workflow shares Canabicultarr's immutable action revisions, per-ref concurrency, seven-day diagnostic artifacts and fixed Ubuntu 24.04 release runner. Branch runs supersede an older run for the same ref; version-tag runs are never canceled automatically. Container publication includes provenance and an SBOM. Each job grants only its required permissions.

Application checks run Chromium and WebKit on Ubuntu 24.04. Local macOS runs can validate WebKit closer to Safari. Scoretrackrr uses its pinned pnpm toolchain and its own source coverage gates; it has no PHP backend or database services to copy from Canabicultarr.

## Repository configuration

In GitHub **Settings → Secrets and variables → Actions**, configure:

| Kind | Name | Value |
| --- | --- | --- |
| Variable or secret | `DOCKERHUB_USERNAME` | Docker Hub account that owns the `scoretrackrr` image repository (variable takes precedence) |
| Secret | `DOCKERHUB_TOKEN` | Docker Hub access token with write permission for that repository |

Create the Docker Hub `scoretrackrr` repository under that account and choose its visibility there. GHCR uses the workflow's `GITHUB_TOKEN`, with `packages: write`; the GitHub release uses `contents: write`. No separate GitHub token is needed. Repository/organization policies must permit these permissions. If a GHCR package already exists, grant this GitHub repository Actions write access to it. Make the package public in GitHub Packages settings if anonymous downloads are intended; publishing alone does not guarantee public visibility.

Protect `master` and version tags through repository rulesets if publication access needs to be restricted. Never commit credentials. See the official [Docker multi-registry guide](https://docs.docker.com/build/ci/github-actions/push-multi-registries/) and [GitHub release CLI reference](https://cli.github.com/manual/gh_release_create).

## Create a release

1. Change `package.json` to the desired stable version, for example `1.2.3`. Set the default GHCR image to that version in `compose.yaml` and the default relay image to `granboard-1.2.3` in `compose.granboard.yaml`. Merge the tested change into `master`.
2. Fetch and check out the desired `master` commit, then create and push only the version tag:

```sh
git switch master
git pull --ff-only origin master
git tag -a v1.2.3 -m 'Release v1.2.3'
git push origin v1.2.3
```

Use the version actually committed in `package.json`; these commands are examples, not part of local validation. Do not move published version tags. The web image receives `1.2.3` and `v1.2.3` tags. The relay receives a dedicated `granboard-1.2.3` tag in each registry.

- `ghcr.io/kinouzero/scoretrackrr:1.2.3`
- `docker.io/<DOCKERHUB_USERNAME>/scoretrackrr:1.2.3`
- `ghcr.io/kinouzero/scoretrackrr:granboard-1.2.3`
- `docker.io/<DOCKERHUB_USERNAME>/scoretrackrr:granboard-1.2.3`

There is no mutable `latest`, major or minor alias, so publishing an older maintenance version cannot move such an alias backward. GHCR follows the GitHub repository's lowercase name; Docker Hub follows the configured account. Before publishing, the workflow extracts the Compose bundle and checks the resolved services and image tags. It pushes each image to both registries, then creates the GitHub release with generated change notes, image references, and digests. The bundle contains the two root Compose files and the GranBoard environment template. The web image includes the proxy fragment. GitHub also provides the standard tagged-source archives.

Publication to two registries and GitHub is not one atomic transaction. If a registry fails, an image may already exist in the other registry; the release creation step is skipped. Fix the failure and rerun the failed workflow for the same unchanged tag. An existing GitHub release is left intact on a rerun. Build retries can create a different digest because build timestamps and base-image tags are not byte-reproducible; pin the successful digest for exact image identity.

## Run a published image

For example, after the first successful publication:

```sh
docker run -d --name scoretrackrr \
  --read-only --tmpfs /tmp:rw,size=64m,mode=1777 \
  --cap-drop ALL --security-opt no-new-privileges:true \
  -p 127.0.0.1:8090:8080 \
  ghcr.io/kinouzero/scoretrackrr:1.2.3
```

To build from the checkout, set `SCORETRACKRR_IMAGE=scoretrackrr:local` and `GRANBOARD_IMAGE=scoretrackrr-granboard:local`, then run the Compose command with `--build`. Both use the same static runtime and browser-local data. Put a trusted HTTPS proxy in front of the image for phone installation; publishing a release or image does not deploy a website or activate an installed PWA update. See [hosting and updates](https://github.com/kinouzero/scoretrackrr/wiki/Install-and-Update).

## Validation limits

Local tests exercise eligibility with real temporary Git histories; `actionlint` checks workflow syntax and shell scripts. A real GitHub runner, registry permissions, multi-platform publication and release creation can only be accepted after the workflow runs on a deliberately pushed valid version tag. Local checks do not establish those hosted outcomes.
