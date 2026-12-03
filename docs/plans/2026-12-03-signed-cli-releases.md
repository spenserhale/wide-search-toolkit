---
title: "Plan: Signed standalone Wide Search CLI"
description: Build and test signed CLI artifacts on GitHub-hosted runners.
status: approved
date: 2026-12-03
size: bounded
specs: ["wide-search"]
---

## Intent

Give users a standalone Wide Search CLI on GitHub Releases and apply Developer ID signing to the macOS builds. The source install remains available.

## Acceptance criteria

- A version tag produces one CLI binary and checksum per supported platform. The macOS assets have Developer ID signatures and accepted notarization.
- A mismatched version tag fails before packaging. A signing-test tag builds the same artifacts and skips the publication job.
- The Linux build runs offline and verifies that Bun ignores a project preload and automatic dotenv files. The downloaded Apple Silicon CLI starts with the keychain disabled.

## Design

Run the existing lint and tests before compiling CLI binaries with Bun on GitHub-hosted Linux. Sign both Mach-O binaries on GitHub-hosted macOS with the same pinned action the other toolkits use. Publish final artifacts only after both notarizations finish. Release credentials are scoped to the `macos-release` environment. The main branch is allowed for manual builds of a specified tag.

## Spec delta

- `docs/specs/wide-search.md`: Add support for standalone CLI downloads with checksums on GitHub Releases. macOS releases carry Developer ID signatures and Apple notarization for Apple Silicon and Intel.

## Docs impact

- Link a release guide from the README and AGENTS.md. Record standalone CLI downloads under Unreleased.

## Decisions

- [0008: Release a signed standalone CLI on GitHub](../decisions/0008-release-a-signed-standalone-cli.md)

## Tasks

1. Add the Release workflow and document it. Keep the existing CLI version source and source installer. Confirm with `bun run lint`, `bun test`, and `actionlint`.
2. Push a signing-test tag. Check the Apple notarization results, downloaded signatures and checksums, and skip state for the publish job before moving the workflow to main.

## Rulings

- Publish standalone CLI assets for the same macOS, Linux, and Windows targets as the other toolkits. The SDK and MCP server retain their source distribution.
