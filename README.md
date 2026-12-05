# Shared GitHub Actions Workflows

This repository contains reusable GitHub Actions workflows for OCTRI repositories.

## Usage

Reference these workflows from a caller workflow using `workflow_call`:

```yaml
jobs:
  build:
    uses: OHSU-OCTRI/shared-workflows/.github/workflows/java-build.yaml@main
    with:
      java_version: "21"
    secrets: inherit
```

### Java dependency resolution

The Java workflows (`java-build.yaml`, `java-test-build.yaml`, `java-playwright.yaml` and `java-release.yaml`) configure Maven to resolve dependencies from the organization's GitHub Packages registry (`https://maven.pkg.github.com/OHSU-OCTRI/*`) before Maven Central. The repository is added through the `mvn-repositories` input to `setup-java`, and do not require any changes to `pom.xml`.

Access to GitHub Packages is managed by the automatically-provided `GITHUB_TOKEN` credential. Caller workflows that set explicit `permissions` must grant at least `packages: read`.

### Java dependency caching

The Java workflows cache `~/.m2/repository` with `actions/cache`. When `pom.xml` changes, the most recent cache is restored, so only changed dependencies are downloaded. The cache is saved only by `java-build.yaml` on the default branch when no `ref` input is given; the other Java workflows, other branches and PRs restore it. Unused caches expire after 7 days.

## Workflows

### `container-image-build.yaml`

Builds a container image and pushes to GitHub Container Registry. Optionally downloads a named artifact for use in the build, such as that created by `java-build.yaml`.

**Inputs:**
| Input | Type | Required | Description |
|-------|------|----------|-------------|
| `platforms` | string | no | Comma-separated string of platforms to include in the image (default: linux/amd64,linux/arm64). |
| `artifact_name` | string | no | Optional artifact to download and use in the build, as created by `actions/upload-artifact`. |
| `artifact_path` | string | no | Optional destination path for the downloaded artifact. |
| `image_tags` | string | no | Optional newline-separated tag specification, as accepted by docker/metadata-action. By default, releases are tagged with the application version extracted from the git tag, and merges to the default branch are tagged `latest`. |
| `image_flavor` | string | no | Optional newline-separated flavor specification, as accepted by docker/metadata-action. |
| `image_labels` | string | no | Optional newline-separated labels, as accepted by docker/metadata-action. |
| `ref` | string | no | Optional commit, branch, or tag to build. Defaults to the caller's commit. |

**Outputs:**
| Output | Type | Description |
|--------|------|-------------|
| `digest` | string | Digest of the image in `sha256:HASH_VALUE` format |

**Trigger:** `workflow_call`

**Required secrets/vars:** `GITHUB_TOKEN`, `IMAGE_NAME` (repository variable)

An `IMAGE_NAME` repository variable is required to push the image to the registry. This should be set to the full `ghcr.io/OHSU-OCTRI/...` image name.

---

### `dependabot-changelog-update.yaml`

Automatically appends Dependabot dependency updates to `CHANGELOG.md` when a PR is labeled `dependencies`.

**Trigger:** `workflow_call`

---

### `java-build.yaml`

Builds, tests, and publishes a Maven project to GitHub Packages.

See `java-test-build.yaml` for a similar workflow that does not publish the build artifacts.

**Trigger:** `workflow_call`

**Inputs:**
| Input | Type | Required | Description |
|-------|------|----------|-------------|
| `java_version` | string | yes | Java version for `setup-java` |
| `publish_to_github_packages` | boolean | no | Whether to publish build to GitHub packages. Defaults to false. |
| `publish_to_maven_central` | boolean | no | Whether to publish to Maven Central. Defaults to false. |
| `ref` | string | no | Commit, branch, or tag to build. Defaults to the caller's commit. Builds of an explicit ref don't save the Maven cache, so rebuilding old releases can't evict the default branch's entries. |

**Required secrets:** `MAVEN_GPG_PRIVATE_KEY`, `MAVEN_GPG_PASSPHRASE`, `MAVEN_USERNAME`, `MAVEN_PASSWORD`

**Required permissions:** `contents: read`, `packages: write`

If the optional `APP_JAR_NAME` repository variable is defined, the specified JAR file in the `target` directory is uploaded for use by the `container-image-build.yaml` workflow.

---

### `java-playwright.yaml`

Runs end-to-end tests for a Maven project using [Playwright for Java](https://playwright.dev/java/).

Playwright traces and Failsafe reports from `target/playwright-java/` and `target/failsafe-reports/` are uploaded as the `playwright-report` artifact (retained for 14 days) unless the run is cancelled.

The project must:

- Declare the Playwright dependency with `test` scope.
- Define an `e2e` Maven profile that configures `maven-failsafe-plugin` to run the end-to-end `*IT` test classes during the `verify` phase.
- Manage its own test database instance, if one is needed (for example, using [Testcontainers](https://testcontainers.com/)).
- Manage the creation and authentication of test accounts.

**Trigger:** `workflow_call`

**Inputs:**
| Input | Type | Required | Description |
|-------|------|----------|-------------|
| `java_version` | string | yes | Java version for `setup-java` |

**Required secrets:** None

**Required permissions:** `contents: read`, `packages: read`

---

### `java-release.yaml`

Performs a full Maven release: updates the changelog, cuts a Git tag, publishes a GitHub Release, and triggers artifact builds.

**Trigger:** `workflow_call`

**Inputs:**
| Input | Type | Required | Description |
|-------|------|----------|-------------|
| `version` | string | yes | Version to release (e.g. `1.2.3`) |
| `development_version` | string | yes | Next development version (e.g. `1.3.0`; `-SNAPSHOT` is appended automatically) |
| `java_version` | string | yes | Java version for `setup-java` |

**Required secrets/vars:** `GITHUB_TOKEN`, `IMAGE_NAME` (repository variable)

**Required permissions:** `actions: write`, `contents: write`, `packages: write`

---

### `java-test-build.yaml`

Builds and tests a Maven project for pull requests (without requiring access to any secrets).

See `java-build.yaml` for a similar workflow that publishes the build artifacts to GitHub Packages and Maven Central.

**Trigger:** `workflow_call`

**Inputs:**
| Input | Type | Required | Description |
|-------|------|----------|-------------|
| `java_version` | string | yes | Java version for `setup-java` |

**Required permissions:** `contents: read`, `packages: write`

---

### `new-image-notification.yaml`

Uses `repository_dispatch` to notify another repository when an image is pushed.

**Trigger:** `workflow_call`

**Inputs:**
| Input | Type | Required | Description |
|-------|------|----------|-------------|
| `notify_repo` | string | yes | The repository to notify of the new image |
| `image_name` | string | yes | The name of the image updated |
| `image_digest` | string | yes | The new image's sha256 digest, as output by container-image-build.yaml.yaml |
| `version_tag` | string | no | Optional image version tag (e.g. for a release) |
| `build_identifier` | string | no | Optional build identifier, passed through in the dispatch payload (e.g. for `update-manifests.yaml`) |

**Required secrets:** `dispatch_token`, which must be a personal access token with `contents: write` permission on `notify_repo`.
---

### `node-audit.yaml`

Fixes security vulnerabilities in Node.js dependencies and creates a PR using a new branch. Output produced by `audit-step` is included in the PR body, and may indicate potential issues regarding breaking changes or dependency conflicts.

Most likely causes of failure include:

- Permission issues related to `PR_AUTOMATION_TOKEN`, or
- Errors caused by `git`/`gh` due to unexpected state of branches and PRs

**Trigger:** `workflow_call`

**Inputs:**
| Input | Type | Required | Description |
|-------|------|----------|-------------|
| `node_version` | string | yes | Node.js version for `setup-node` |
| `branch_name` | string | yes | Name for the PR HEAD branch. |
| `commit_title` | string | no | Title for the git commit. |

**Required secrets:** `PR_AUTOMATION_TOKEN` (organization PAT, requires read/write permissions for contents and pull requests)

---

### `node-release.yaml`

Performs a Node.js release: updates the changelog, tags a new version, and publishes a GitHub Release. Optionally force-updates a major version tag, useful for GitHub Actions.

**Trigger:** `workflow_call`

**Inputs:**
| Input | Type | Required | Description |
|-------|------|----------|-------------|
| `version` | string | yes | Version to release |
| `node_version` | string | yes | Node.js version to use with the `setup-node` action |
| `update_major_version_tag` | boolean | no | Force update major version tag (e.g. for actions). Defaults to false. |

**Required secrets:** `GITHUB_TOKEN`

---

### `node-test.yaml`

Runs Node.js tests. Your `package.json` file must have a script named `test:ci` that runs your test suite.

**Trigger:** `workflow_call`

**Inputs:**
| Input | Type | Required | Description |
|-------|------|----------|-------------|
| `node_version` | string | yes | Node.js version for `setup-node` |
| `run_type_checks` | boolean | no | Whether to run type checks. Defaults to false. Requires a script named `test:types`. |

**Required secrets:** None

---

### `rebuild-java-image.yaml`

Rebuilds an application's container image for an existing release tag, then notifies `DEVOPS_REPO` with `new-image-notification.yaml`. Without `version`, it builds the caller's ref with `container-image-build.yaml`'s default tags (only on the default branch or a tag).

For a release tag, the jar is downloaded from GitHub Packages using the coordinates in `pom.xml`, or built from the tag with `java-build.yaml` if the package isn't found. The image is tagged only with the release version (`latest` is not moved), and a UTC timestamp build identifier is sent so `update-manifests.yaml` creates a unique tag.

**Trigger:** `workflow_call`

**Inputs:**
| Input | Type | Required | Description |
|-------|------|----------|-------------|
| `version` | string | no | Release tag to rebuild (e.g. `v0.4.0`). Defaults to building the caller's ref. |
| `java_version` | string | no | Java version for building the jar. Defaults to the version in `pom.xml`, then the `JAVA_VERSION` repository variable, then `21`. |

**Required secrets/vars:** `GITHUB_TOKEN`, `REPO_DISPATCH_TOKEN` (see `new-image-notification.yaml`), the secrets required by `java-build.yaml` if the jar is built, and `APP_JAR_NAME`, `IMAGE_NAME`, `DEVOPS_REPO` (repository variables). Callers must pass `secrets: inherit`.

**Required permissions:** `contents: read`, `packages: write`

---

### `update-manifests.yaml`

Updates the Kubernetes manifests in a repository in response to a new image being pushed. Updates the image digests in the named YAML files, commits the changes, and makes a tag if `version_tag` is set. Changes are then pushed back to the repository.

The tag is named `v<version_tag>`, or `v<version_tag>_<build_identifier>` if `build_identifier` is set. The workflow fails if the tag already exists, so rebuilds of a released version must supply a unique `build_identifier`.

Updates to an already-tagged version (rebuilds) are committed to a `release/<version_tag>` branch, created from the version's latest tag if needed, so the release keeps its own manifests. Other updates are pushed to the default branch. If a push is rejected because of a concurrent update, the workflow rebases and retries up to 5 times.

**Trigger:** `workflow_call`

**Inputs:**
| Input | Type | Required | Description |
|-------|------|----------|-------------|
| `image_name` | string | yes | Name of the image to update (e.g. ghcr.io/ohsu-octri/example) |
| `image_digest` | string | yes | New image digest to set in manifests (as output by container-image-build.yaml) |
| `yaml_files` | string | yes | List of YAML files to update. Comma or newline separated list of paths. |
| `version_tag` | string | no | Optional version tag to set in manifests (e.g. for staging/production) |
| `build_identifier` | string | no | Optional build identifier to append to the git tag (`v<version_tag>_<build_identifier>`) |

**Required secrets:** `GITHUB_TOKEN`

**Optional secrets:**
| Secret | Description |
|--------|-------------|
| `push_app_id` | ID of a GitHub App with Contents and Workflows write access, used to push instead of `GITHUB_TOKEN` |
| `push_app_private_key` | Private key for `push_app_id` |

`GITHUB_TOKEN` can't be granted the `workflows` permission, which GitHub requires to push a release branch whose workflow files differ from the default branch's. Pass both `push_app_id` and `push_app_private_key` to create such branches; otherwise the push fails with an error explaining that the permission is needed.