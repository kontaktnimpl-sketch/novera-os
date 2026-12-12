# User Data Protection

**Document version:** 0.1  
**Status:** Proposed specification aligned with approved storage and security principles; retention and encryption defaults require review.

## Purpose

Protect user files, configuration, credentials, and application data across normal operation, updates, recovery, and device loss.

## Architecture and functionality

Keep user data and per-user settings distinct from system-wide configuration, following the approved configuration model. Btrfs is the default filesystem and ext4 is an alternative; proposed Btrfs subvolumes and snapshots are described in the architecture overview. Snapshots can assist recovery but do not guarantee complete rollback of EFI, bootloader, or every system change and are not a substitute for backups. Optional LUKS encryption is in the approved architecture, but whether it is enabled by default and how keys are managed require a decision. Define data retention and backup behavior before promising recovery.

## Dependencies and integrations

Integrates with Linux filesystem permissions, user/session management, Btrfs or ext4, optional LUKS, the update and recovery systems, and application-specific data storage. Avoid application access to other users' private data.

## Security considerations

Use restrictive file permissions and avoid logging or exporting credentials. Explain encryption limitations and recovery-key responsibilities. Require explicit approval for destructive data operations; updates must not silently overwrite user data.

## Performance considerations

Keep snapshot policy bounded and measure storage overhead. Do not run costly scans or copies in the foreground without user feedback. Encryption overhead should be measured on supported hardware without weakening security.

## Testing requirements

Test user isolation, permissions, backup/restore expectations, snapshot limits, encryption and recovery paths where enabled, failed updates, disk-full behavior, and preservation of personal settings.

## Implementation stages

1. Approve encryption defaults, key handling, retention, and backup scope.
2. Define data locations and access ownership.
3. Integrate snapshot/recovery behavior with documented limits.
4. Test normal and failure recovery before release.