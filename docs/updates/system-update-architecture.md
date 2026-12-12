# Novera System Update Architecture

**Document version:** 0.1  
**Status:** Proposed specification aligned with the approved update baseline; transaction policy requires review.

## Purpose

Coordinate system package, driver, security, and native application updates while preserving system integrity and user control.

## Architecture and functionality

Novera System Updates coordinates pacman-compatible package operations through a dedicated backend. The approved architecture includes package, driver, native application, security update status, history, and recovery assistance. Package signature verification is mandatory. Btrfs snapshots should be created before appropriate system and driver updates; they are not a guarantee of complete rollback. The service must not force an unexpected restart. Scheduling, update cadence, automatic download/install policy, transaction grouping, and Flatpak handling are undecided. The UI must report actual transaction state and require appropriate approval for privileged changes.

## Dependencies and integrations

Integrates with pacman, approved repositories, package verification, Novera App Center, Polkit, Btrfs snapshot support when available, and systemd for service lifecycle. External repositories and AUR remain less trusted and optional.

## Security and performance

Verify signatures and integrity before system changes. Serialize package transactions and handle interruption without reporting false success. Do not expose credentials in logs. Keep checks bounded and avoid unnecessary background activity.

## Testing requirements

Test valid and invalid signatures, dependency conflicts, authorization denial, interrupted transactions, snapshot failure, unavailable repositories, update history, user cancellation, and reboot behavior. Verify that no restart occurs without explicit user intent.

## Implementation stages

1. Approve update sources, policy, transaction boundaries, and restart behavior.
2. Define the backend state machine and error reporting.
3. Integrate verification and snapshots for eligible transactions.
4. Test recovery and update failures on disposable systems.