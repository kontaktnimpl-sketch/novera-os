# Novera App Center

**Document version:** 0.1  
**Status:** Proposed specification; Novera App Center is in the approved application baseline, but package-source and transaction details require review.

## Purpose

Offer a discoverable interface for supported application installation, removal, and update status without replacing pacman or weakening package trust.

## Architecture and functionality

The App Center is a Qt 6/QML client of a privileged package-management backend; the GUI must never perform package operations as unrestricted root. Novera OS uses pacman and compatible Arch packages. Planned sources include Novera Core, Novera Apps, Arch repositories, optional Flatpak, and optional AUR disabled by default. This document does not approve enabling any optional source or define catalog policy. The UI should show source, transaction state, and actionable errors, and must not describe a package as installed or updated before confirmation.

## Dependencies and integrations

Integrates with Novera System API, package/update services, pacman, package signatures, Polkit authorization, and the agreed repository configuration. Update coordination remains with the update service.

## Security and performance

Verify signatures and integrity. Treat external repositories and AUR packages as less trusted, and do not execute downloaded scripts blindly. Require authorization for privileged transactions, serialize conflicting package operations, and avoid blocking the UI during metadata refresh or install.

## Testing requirements

Test signature failures, unavailable repositories, dependency conflicts, authorization denial, interrupted transactions, concurrent requests, stale metadata, and reporting of actual package state. Use isolated test repositories for transaction tests.

## Implementation stages

1. Approve package sources, catalog metadata, and trust policy.
2. Define the backend transaction and authorization contract.
3. Implement search and status views.
4. Add approved transactions with recovery and failure tests.