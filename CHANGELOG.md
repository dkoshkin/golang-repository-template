# Changelog

## 0.3.0 (2026-12-25)

<!-- Release notes generated using configuration in .github/release.yaml at main -->

## What's Changed
### Exciting New Features 🎉
* feat(ci): add scheduled agent to consolidate blocked Dependabot PRs by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/178
### Fixes 🔧
* fix(ci): grant id-token: write to the dependabot-consolidate job by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/179
* fix(docs): build with Dart Sass and docsy v0.17.0 by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/192
### Other Changes
* build: update Go to 1.25.6 by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/85
* docs: fix command to push 0.0.1 commit by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/86
* build: run e2e in parallel with build by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/88
* build: update workflow permissions by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/87
* docs: more setup instructions in README.md by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/90
* build: only build Linux images during snapshots by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/91
* build: stop shadowing go in flake by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/92
* fix: revert pre-commit devbox update by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/93
* build: update dependencies to fix reported vulnerabilities  by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/102
* build: update Go to 1.25.8 by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/107
* build: various Makefile and build fixes by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/152
* build: add automation to update Go version by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/156
* build: update Go to 1.27.4 and bump deps to fix CVEs by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/191
* ci(dependabot): group security updates and k8s lockstep modules by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/190
* ci: sign commits made by the Dependabot agent by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/204


**Full Changelog**: https://github.com/dkoshkin/golang-repository-template/compare/v0.2.3...v0.3.0

## 0.2.3 (2026-01-19)

<!-- Release notes generated using configuration in .github/release.yaml at main -->

## What's Changed
### Fixes 🔧
* fix: correctly tag additional modules on release by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/78


**Full Changelog**: https://github.com/dkoshkin/golang-repository-template/compare/v0.2.2...v0.2.3

## 0.2.2 (2026-01-19)

<!-- Release notes generated using configuration in .github/release.yaml at main -->

## What's Changed
### Fixes 🔧
* fix: tag additional modules on release by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/72
* fix: kubebuilder targets with go mod tidy by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/76
### Other Changes
* build: update license year to 2026 by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/77


**Full Changelog**: https://github.com/dkoshkin/golang-repository-template/compare/v0.2.1...v0.2.2

## 0.2.1 (2026-01-15)

<!-- Release notes generated using configuration in .github/release.yaml at main -->

## What's Changed
### Fixes 🔧
* fix: release workflow for docs by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/70


**Full Changelog**: https://github.com/dkoshkin/golang-repository-template/compare/v0.2.0...v0.2.1

## 0.2.0 (2026-01-15)

<!-- Release notes generated using configuration in .github/release.yaml at main -->

## What's Changed
### Exciting New Features 🎉
* feat: initialize a kubebuilder project by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/58
* feat: use a separate module for api/ by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/68
### Fixes 🔧
* fix: update license file location and fix pre-commit by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/28
* fix: schema-chart make target by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/34
* fix: make targets by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/41
* fix: helm lint by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/52
* fix: remove scaffold directives in main.go by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/61
### Other Changes
* build: fix update devbox packages by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/25
* build: use a PAT for release-please-action by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/27
* build: set go 1.25 in go.mod by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/29
* build: use latest version of hugo by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/31
* refactor: rename GHA files to yaml by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/30
* docs: update README with more details by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/32
* docs: update README by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/33
* build: use a PAT for devbox-dependencies-update.yaml by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/43
* build: remove author and commiter from devbox-dependencies-update.yaml by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/45
* build: sign commits in devbox-dependencies-update.yaml by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/48
* build: push signed commits by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/49
* docs: more hints in the README.md by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/53
* build: allow an ai commit by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/55
* build: install yamlfmt with sane config by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/54
* build: relax depguard rules by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/56
* build: update Go to 1.25.5 to fix a CVE by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/57
* ci: simplify running e2e tests by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/59
* docs: edit the README.md about kubebuilder by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/60
* build: remove unnecessary nolint directive by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/62
* build: remove Go flake by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/64
* docs: update README.md some more by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/65
* build: use default token for release-please-action by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/69


**Full Changelog**: https://github.com/dkoshkin/golang-repository-template/compare/v0.1.1...v0.2.0

## 0.1.1 (2025-08-14)

<!-- Release notes generated using configuration in .github/release.yaml at main -->

## What's Changed
### Fixes 🔧
* fix: Add permissions to conventional-label by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/12
* fix: backport.yml if condition by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/15
### Other Changes
* fix: Better README.md by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/11
* build: Fix release-please manifest by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/13
* refactor: Cleanup workflow files by @dkoshkin in https://github.com/dkoshkin/golang-repository-template/pull/14


**Full Changelog**: https://github.com/dkoshkin/golang-repository-template/compare/v0.1.0...v0.1.1
