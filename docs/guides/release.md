---
title: Standalone CLI releases
description: Download a signed CLI or publish a release with GitHub Actions.
---

## Download the CLI

Choose an executable and its `.sha256` file from [GitHub Releases](https://github.com/spenserhale/wide-search-toolkit/releases).

- Apple Silicon macOS uses `wide-search-darwin-arm64`. Intel macOS uses `wide-search-darwin-x64`. Both also have notarized ZIP archives.
- Linux uses `wide-search-linux-arm64` or `wide-search-linux-x64`.
- Windows x64 uses `wide-search-windows-x64.exe`.

On macOS or Linux, run `shasum -a 256 -c <asset>.sha256` from the download directory and then mark the executable with `chmod +x <asset>`.

## Publish a version

Keep the package versions, `packages/cli/src/version.ts`, and the changelog in sync. Commit the version change, then push a matching `vX.Y.Z` tag. GitHub Actions tests and compiles the CLI, signs the macOS binaries using the `macos-release` environment, and uploads the release assets after notarization.

Push a `macos-signing-test-*` tag to exercise signing without publishing a release. For an existing tag, run `gh workflow run release.yml -f tag=vX.Y.Z` from the default branch.
