# Novera Gaming Mode

**Document version:** 0.1  
**Status:** Proposed specification; a system-wide gaming profile is an approved project requirement, while exact controls require review.

## Purpose

Coordinate supported and reversible system performance settings for a gaming session without compromising hardware safety or system stability.

## Architecture and functionality

Gaming Mode is requested by the user or a supported game integration and managed by a Novera Gaming Service. The service may coordinate supported power, CPU, GPU, and background-process settings. Existing documentation lists Feral GameMode, CPU energy policy controls, and cgroups v2 among planned integrations, not as confirmed implementations. On entry, record the previous supported state; on exit, restore it. If a control cannot be read, applied, or restored, report the limitation and retain a safe state. No automatic overclocking or voltage changes are permitted.

## Dependencies and integrations

Integrates with Novera System API, Quick Settings, per-game profiles, system power services, and only hardware-supported controls. Optional technologies remain optional pending selection.

## Security and performance

Run the coordinator with least privilege; mediate privileged changes through an authorized service. Never disable thermal or electrical protections. Avoid persistent polling and unnecessary background processes. Do not promise performance gains without measurements.

## Testing requirements

Test supported and unsupported controls, partial activation, cancellation, service failure, game exit, stale saved state, restore after crash/reboot policy, thermal-limit preservation, and performance overhead on representative hardware.

## Implementation stages

1. Approve supported controls and state-restore semantics.
2. Implement capability detection and read-only status.
3. Add authorized reversible changes one at a time.
4. Validate restoration and hardware-safety invariants.