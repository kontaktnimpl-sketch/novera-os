# Novera Build System

**Document version:** 0.1  
**Status:** Proposed specification; Arch Linux packaging is approved, while build tooling and repository pipeline require review.

## Purpose

Define a maintainable way to build, validate, and package Novera OS components against the approved Arch-based x86_64 platform.

## Architecture and functionality

Build outputs should be separated by component and packaged for pacman-compatible installation. The system should document source inputs, build dependencies, version identifiers, and artifact provenance. This document does not select a CI provider, build image, repository hosting, package signing service, or release cadence. Use a clean, controlled build environment and the established Arch packaging model; a specific helper such as makepkg is a candidate, not an approved requirement. Build results must not be presented as reproducible until repeatability is measured.

## Dependencies and integrations

Integrates with the chosen source-control workflow, Arch-compatible package tooling, Novera package repositories, package verification, and the approved release process. System components should have explicit dependency metadata.

## Security and performance

Do not embed secrets in build definitions. Restrict signing keys to release authority, validate dependency sources, and avoid executing untrusted build scripts. Cache only verified inputs; keep builds isolated and resource-bounded where practical.

## Testing requirements

Test clean builds, dependency resolution, artifact metadata, signature verification, rebuild behavior, and installation in disposable x86_64 environments. Record tool versions and build failures.

## Implementation stages

1. Approve build tooling, isolation, artifact, and signing policies.
2. Define package boundaries and metadata.
3. Implement a minimal repeatable build path.
4. Validate artifacts and document reproducibility limits.