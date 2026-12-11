# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2026-12-11

### Added

- Allow `container-image-build.yaml` and `java-build.yaml` to build refs that do not have the workflow file (CIS-3961)
- Allow `container-image-build.yaml` to override more `docker/metadata-action` inputs (CIS-3961)
- Add an input to `new-image-notification.yaml` and `update-manifests.yaml` to support underscore tags for existing releases (CIS-3961)
- Add logic to `update-manifests.yaml` to create `release/` branches for underscore releases instead of clobbering `main` (CIS-3961)
- Add `rebuild-java-image.yaml` workflow with common rebuild logic (CIS-3961)

### Fixed

- Handle race condition in code push in `update-manifests.yaml` (CIS-3961)
- Add optional secrets to `update-manifests.yaml` to fix issue with creating new release branches (CIS-3961)

## [1.0.0] - 2026-12-03

### Added

- Initial commit
- Add workflow that runs Node.js tests
- Add infrastructure for container image builds (RFS-256)
- Add a workflow that builds the Maven project without publishing (CIS-3773)
- Added a workflow to audit and fix Node.js dependencies (CIS-3816)
- Added a workflow to release Node.js projects (CIS-3818)
- Add new workflows to automate manifest updates when images are pushed (CIS-3850)
- Allow overriding container image tag configuration in `container-image-build.yaml`
- Add workflow that runs Playwright for Java e2e test (CIS-3948)
- Add workflow to release this repository and maintain major version tags (CIS-3961)

### Changed

- Handle self-contained image builds without artifacts (RFS-256)
- Output image digest from image build workflows to facilitate GitOps workflows (CIS-3818)
- Remove redundant branch checks from workflows that build images
- Updated parameter names for deprecated `server-user` and `server-password` in `java-build.yaml`
- Updated Java workflows to prioritize pulling from GitHub Packages before Maven Central (CIS-3960)
- Cache Maven repo with `actions/cache` so the most recent default-branch cache is restored and only changed dependencies in `pom.xml` are downloaded (CIS-3962)
- Build `github.ref_name` after Java releases to support Gitflow branching strategy (OPEN-483)

### Fixed

- Fixed an issue where the next development version after release was set to the release version
- Fixed a bug in the `new-image-notification.yaml` workflow where the normalized version wasn't used (CIS-3850)
- Use `MAVEN_ARGS` in java-build.yaml to circumvent an issue with Maven Publications until next release of setup-java action (CIS-3914)
- Resolves issue with Maven Publication, removing the `MAVEN_ARGS` temporary fix in favor of a new parameter to `setup-java` (CIS-3922)
- Fixed issue related to `server-id` values defined in `mvn-server-repository-origins`

### Dependencies

- Bumps [actions/checkout](https://github.com/actions/checkout) from 6 to 7
- Bumps [actions/download-artifact](https://github.com/actions/download-artifact) from 7 to 8
- Bumps [stefanzweifel/git-auto-commit-action](https://github.com/stefanzweifel/git-auto-commit-action) from 7.1.0 to 7.2.0
- Bumps [actions/setup-node](https://github.com/actions/setup-node) from 6 to 7
- Bumps [docker/login-action](https://github.com/docker/login-action) from 4 to 4.5.2
- Bumps [actions/setup-java](https://github.com/actions/setup-java) from 5 to 5.6.0
- Bumps [actions/setup-java] from 5.6.0 to 6.1.0 (CIS-3922)

### Removed

- Remove obsolete `update_manifests` parameter from `java-release.yaml`
- Remove `java-image-build.yaml` workflow replaced by `container-image-build.yaml`

[unreleased]: https://github.com/OHSU-OCTRI/shared-workflows/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/OHSU-OCTRI/shared-workflows/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/OHSU-OCTRI/shared-workflows/compare/1e9b4c1e8b170f6d118e667ed74c1f5645652925...v1.0.0
