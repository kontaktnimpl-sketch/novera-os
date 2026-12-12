# Novera Recovery System

**Document version:** 0.1  
**Status:** Proposed specification aligned with approved snapshot and recovery principles; recovery media and workflow require review.

## Purpose

Provide documented, safe recovery paths for update failures, filesystem issues, and boot problems without overstating what a snapshot can restore.

## Architecture and functionality

Recovery may use Btrfs snapshots where available and provide diagnostic guidance for other supported configurations, including ext4. The architecture explicitly warns that snapshots do not guarantee complete rollback of bootloader, EFI, or every system change. Recovery must identify the snapshot and system state, explain affected data, and require explicit approval before destructive or rollback operations. The recovery environment, snapshot-selection policy, boot integration, and whether automatic snapshot creation is enabled remain open decisions. Recovery is not a substitute for user backups.

## Dependencies and integrations

Integrates with Btrfs snapshot tooling when selected, system update history, systemd-boot/UEFI repair procedures, installation media, and user-data protection guidance. ext4 installations need a separately defined recovery path rather than a false snapshot claim.

## Security and performance

Protect snapshots and recovery tools from unauthorized modification. Never silently roll back user data or overwrite files. Verify recovery media and packages; use least privilege and clearly disclose limitations. Snapshot creation and retention must have bounded storage impact.

## Testing requirements

Test successful and failed update recovery, absent/corrupt snapshots, EFI and bootloader mismatch, ext4 recovery guidance, full storage, interrupted rollback, user-data preservation, and recovery authorization.

## Implementation stages

1. Approve recovery media, snapshot policy, retention, and supported scenarios.
2. Document the boundary between system rollback and user backup.
3. Implement recovery status and explicit user-controlled actions.
4. Exercise failure scenarios on disposable Btrfs and ext4 systems.