<p align="center">
  <img src="https://raw.githubusercontent.com/actionplatform/action-platform/master/docs/assets/icon.svg" alt="Action Platform" width="120">
</p>

<h1 align="center">ci-bitbucket</h1>

<p align="center">
  <strong>The reference Bitbucket Pipelines for check, release, publish and git-flow — one file, one image per language.</strong>
</p>

<p align="center">
  <a href="https://github.com/actionplatform/ci-bitbucket/releases"><img alt="release" src="https://img.shields.io/github/v/release/actionplatform/ci-bitbucket?style=flat-square&logo=github&label=release&color=2ea44f"></a>
  <a href="https://github.com/actionplatform/ci-bitbucket/actions/workflows/test.yml"><img alt="test" src="https://img.shields.io/github/actions/workflow/status/actionplatform/ci-bitbucket/test.yml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=test"></a>
</p>

---

Bitbucket Pipelines cannot include a remote file, so every project ends up carrying its own pipeline and its own drift. **ci-bitbucket** is the reference `bitbucket-pipelines.yml`: five named steps, one image per language, and no logic of its own. The logic lives in [ci-scripts](https://github.com/actionplatform/ci-scripts), which each step fetches at `v1`; fix it once, move the tag, and every project picks it up.

## What you get

Each project carries [`bitbucket-pipelines.yml`](bitbucket-pipelines.yml) with the image for its language.

| Step | Does | Runs on |
|------|------|---------|
| `ap-check` | setup + lint + format + tests | every pull request |
| `ap-conventional-commit` | Conventional Commits since the destination branch | every pull request |
| `ap-gitflow` | branch name and merge target follow git-flow | every pull request |
| `ap-publish` | build + publish a library for the registry (repository variables hold the credentials) | custom pipeline `publish` with `AP_VERSION`, `AP_REGISTRY` |
| `ap-release` | version bump on `vX.Y.Z` tags (needs the repository variable `CI_PUSH_TOKEN`, an access token with write on the repository) | tags `v*` |

## Quickstart

1. Copy [`bitbucket-pipelines.yml`](bitbucket-pipelines.yml) into the repository and set `image:` to the one for your language (table below).
2. Enable Pipelines once under Repository settings → Pipelines → Settings.
3. Open a pull request: `gitflow`, `conventional-commit` and `Check` run in parallel.

The platform requires the checks `gitflow` and `conventional-commit` on pull requests into `main`, `master` and `develop`; the steps are named exactly that (`ap-gitflow` and `ap-conventional-commit` are the YAML anchors). Keep the step names when copying the file.

Variables Pipelines provides: `BITBUCKET_BRANCH`, `BITBUCKET_PR_DESTINATION_BRANCH`, `BITBUCKET_TAG`, `BITBUCKET_REPO_FULL_NAME`. Set `AP_DEFAULT_BRANCH` when the default branch is not `main`.

## Publish

`ap-publish` runs ci-scripts `publish.sh`; each registry reads its repository variable: `PYPI_TOKEN`, `NODE_AUTH_TOKEN`, `CARGO_REGISTRY_TOKEN`, `GEM_HOST_API_KEY`, `NUGET_API_KEY`, `HEX_API_KEY`, the sbt-ci-release `SONATYPE_*` / `PGP_*`, or the build's own Maven / Gradle settings (PyPI and npm do not accept Bitbucket OIDC for trusted publishing). Swift has no registry; go and php need no upload.

## Images per language

Each one runs setup and check in the `Test` workflow of this repository.

| Language | Image |
|----------|-------|
| `python` | `python:3.14` |
| `node` | `node:26` |
| `go` | `golang:1.27` |
| `php` | `composer:2` (its PHP, 8.5 today) or `php:<version>-cli` for a newer version pinned in `.php-version` / composer.json (setup installs Composer, git and unzip) |
| `java` | `maven:3-eclipse-temurin-25`; Gradle builds `gradle:9-jdk25` |
| `kotlin` | `gradle:9-jdk25`; Maven builds `maven:3-eclipse-temurin-25` |
| `rust` | `rust:1` |
| `ruby` | `ruby:4.0` |
| `csharp` | `mcr.microsoft.com/dotnet/sdk:10.0` |
| `elixir` | `elixir:1.20` |
| `swift` | `swift:6.4` (no curl; the templates install it when missing) |


## How it fits in Action Platform

[Action Platform](https://github.com/actionplatform/action-platform) generates projects from [templates](https://github.com/actionplatform/templates); with `ci = "bitbucket"` their `bitbucket-pipelines.yml` is this file with the language's image. Siblings for other CI systems share the same [ci-scripts](https://github.com/actionplatform/ci-scripts): [ci-github](https://github.com/actionplatform/ci-github), [ci-gitlab](https://github.com/actionplatform/ci-gitlab), [ci-jenkins](https://github.com/actionplatform/ci-jenkins).

Tag `vX.Y.Z`; `v1` floats to the latest.


