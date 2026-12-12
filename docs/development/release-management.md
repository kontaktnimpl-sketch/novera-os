# Novera Release Management

**Document version:** 0.1  
**Status:** Proposed specification; release policy is not yet established.

## Purpose

Define how reviewed source and packages become identifiable, verified Novera releases, with clear compatibility and recovery information.

## Architecture and functionality

A release should identify its source revision, package versions, supported architecture, release notes, known limitations, and verification metadata. Candidate artifacts should pass the approved build and test requirements before publication. This document does not approve versioning rules, release cadence, support duration, channel names, signing-key ownership, or a release platform. Releases must distinguish planned, candidate, and published states and must not describe unimplemented features as complete.

## Dependencies and integrations

Integrates with the build system, package-signature policy, Novera repositories, update service, and testing strategy. Release artifacts must remain compatible with pacman and the approved x86_64 Arch-based platform.

## Security and performance

Protect release signing keys and limit publication rights. Verify artifact signatures and provenance before promotion. Do not publish credentials or private user data in logs or release notes. Do not rush releases by disabling tests or security controls.

## Testing requirements

Verify artifact identity, signatures, package metadata, upgrade path, installation/boot, update and recovery behavior, and release-note accuracy. Record failed or skipped checks and unresolved risks.

## Implementation stages

1. Approve versioning, cadence, channels, signing ownership, and support policy.
2. Define candidate and publication gates.
3. Connect verified build artifacts to release records.
4. Exercise upgrade and recovery paths before publication.