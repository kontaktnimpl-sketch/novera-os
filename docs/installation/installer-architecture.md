# Novera Installer Architecture

**Document version:** 0.1  
**Status:** Proposed specification aligned with the approved platform baseline; installer technology and workflow require review.

## Purpose

Describe the responsibilities and safety boundaries of an installer for a bootable Novera OS system.

## Architecture and functionality

The installer must produce the approved x86_64, UEFI system based on Arch Linux, using systemd-boot, Linux LTS by default, pacman, and Btrfs by default with ext4 as an alternative. The initial display stack is Wayland with XWayland support. This specification does not select an installer framework, partitioning interface, default partition layout, encryption default, network requirement, or image/build format. Installation should separate environment detection, explicit storage choices, package deployment, boot configuration, and validation, with each stage reporting failure rather than claiming success prematurely.

## Dependencies and integrations

Integrates with the selected boot media/build process, pacman repositories and package verification, UEFI firmware, systemd-boot, filesystem tools, and first-boot setup. Optional Secure Boot and LUKS require separate approved policies.

## Security and performance

Clearly disclose destructive disk operations and require explicit confirmation before modifying existing data. Verify installation packages and image integrity. Do not execute untrusted downloaded scripts. Minimize installer privileges to what installation requires and avoid storing credentials in logs.

## Testing requirements

Test supported UEFI hardware, Btrfs and ext4 paths, installation cancellation, disk-selection mistakes, insufficient storage, package/signature failure, interrupted installation, boot entry creation, and preservation of unrelated disks.

## Implementation stages

1. Approve media format, installer technology, partitioning, and encryption defaults.
2. Define a testable installation state machine and data-loss safeguards.
3. Implement deployment and boot setup against the approved target.
4. Test failure recovery and boot on representative hardware.