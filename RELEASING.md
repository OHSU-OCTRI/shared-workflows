# Releasing

Releases of this repository are created by the [Release](.github/workflows/release.yaml) workflow. Version numbers follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Before releasing

1. Make sure every change included in the release is listed under `## [Unreleased]` in [CHANGELOG.md](CHANGELOG.md). The release notes are taken from this section.
2. Choose the new version number:
   - **Major** (`2.0.0`): breaking changes to a workflow's inputs, outputs, secrets or behavior that require callers to change.
   - **Minor** (`1.3.0`): new workflows, or new optional inputs or features that don't break existing callers.
   - **Patch** (`1.2.4`): bug fixes and dependency updates.

## Running the release

1. In GitHub, open **Actions** → **Release** → **Run workflow**.
2. Choose the branch to release from (usually `main`).
3. Enter the version without a leading `v` (for example, `1.2.3`) and click **Run workflow**.

The workflow will:

1. Move the `[Unreleased]` entries in `CHANGELOG.md` into a new section for the version and commit the change to the selected branch.
2. Create and push the `vX.Y.Z` tag.
3. Create a GitHub Release using the changelog entries as release notes.
4. Create or move the `vX` major version tag so it points to the new release.

## Major version tags

Callers should reference workflows by major version tag so they automatically receive compatible updates:

```yaml
jobs:
  build:
    uses: OHSU-OCTRI/shared-workflows/.github/workflows/java-build.yaml@v1
```

Each minor or patch release moves the `vX` tag to the latest release for that major version. Releasing a new major version creates a new `vX` tag and leaves the previous major version tags unchanged, so existing callers are not affected by breaking changes until they update their reference.

To pin to an exact release instead, reference the full tag (for example, `@v1.2.3`).

## Troubleshooting

- **The workflow fails validation:** the version must be in the form `MAJOR.MINOR.PATCH`, and the workflow must be run from a branch rather than a tag.
- **Pushing the changelog commit fails:** branch protection rules may be blocking pushes from GitHub Actions. Allow the `github-actions[bot]` to bypass the rules, or release from a branch without push restrictions.
- **The tag already exists:** a release with that version has already been made. Choose a new version number.
