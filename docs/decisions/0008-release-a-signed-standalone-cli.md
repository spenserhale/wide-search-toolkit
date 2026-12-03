---
title: "0008: Release a signed standalone CLI on GitHub"
description: Use the existing hosted signing action for standalone Wide Search downloads.
status: accepted
date: 2026-12-03
decision-makers: "agent (unattended run)"
---

## Context

Wide Search ships a source installer. The toolkit signing rollout needs a standalone macOS executable that GitHub can distribute with an Apple Developer ID signature.

## Options considered

1. Publish compiled CLI assets with GitHub Actions and use the shared macOS signing action. This gives users a release download and supports signing when the maintainer's Mac is offline.
2. Build and sign on the maintainer's Mac. This keeps the signing key on that Mac and requires it to be available for each release.

## Decision

Compile Linux, macOS, and Windows CLI binaries with Bun in GitHub Actions. Sign and notarize the macOS binaries before publishing. Scope credentials to the release environment and protect the version and signing-test tags.

## Consequences

The standalone CLI runs without a separate Bun installation. A macOS signing or notarization failure prevents the workflow from publishing release assets.

## Revisit when

Revisit the build targets when the project adds a new supported CPU architecture or standalone MCP distribution.

## Links

- [Release workflow plan](../plans/2026-12-03-signed-cli-releases.md)
