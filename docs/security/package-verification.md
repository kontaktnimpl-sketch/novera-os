# Package Verification

**Document version:** 0.1  
**Status:** Proposed specification; signature and integrity verification are approved requirements, while repository/key policy requires review.

## Purpose

Ensure package installation and update flows verify package authenticity and integrity before changing the system.

## Architecture and functionality

Novera uses pacman and compatible Arch packages. The package backend—not the App Center UI—must enforce configured repository signature policy and integrity checks before installation. Failures must stop the transaction and clearly identify the source of the failure; there is no success-shaped fallback for unsigned or unverifiable data. Planned repositories include Novera Core, Novera Apps, and Arch Linux; optional Flatpak and AUR support is not enabled by default in the approved architecture. Key ownership, rotation, repository metadata, and treatment of optional sources need approval.

## Dependencies and integrations

Integrates with pacman, repository metadata, trusted keyring management, the Novera App Center, and the system update service. Do not duplicate verification logic in each UI client.

## Security considerations

Protect signing keys and keyring update paths. Do not automatically trust a new key solely because a package requests it. Treat AUR and external repositories as less trusted, and do not execute downloaded scripts blindly. Preserve audit-relevant transaction results without recording secrets.

## Performance considerations

Use package-manager verification and cache metadata where safe; never skip or weaken verification for speed. Report verification progress without blocking the interface.

## Testing requirements

Test valid packages, invalid signatures, missing/revoked keys, corrupted metadata, unavailable mirrors, repository mismatch, interrupted keyring updates, and transaction cancellation in isolated repositories.

## Implementation stages

1. Approve source, signing, key rotation, and optional-source policies.
2. Configure and test package-manager enforcement.
3. Connect backend verification status to user-facing clients.
4. Validate failure handling and release procedures.