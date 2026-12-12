# Novera Settings

**Document version:** 0.1  
**Status:** Proposed specification; Novera Settings is in the approved application baseline, while the organization and detailed behavior below require review.

## Purpose

Provide a native interface for user- and system-level configuration while delegating each setting to its responsible service or supported system interface.

## Architecture and functionality

Novera Settings is a Qt 6/QML application integrated with Novera System API. It should group supported configuration by domain, present the current effective value, validate input, and report apply failures. The architecture distinguishes system-wide, per-user, application-specific, and hardware-specific configuration. The initial page set, configuration ownership, and which options are writable are open decisions. Settings must not claim that a change took effect until its responsible component confirms it.

## Dependencies and integrations

Integrates with Novera System API and established services including NetworkManager, PipeWire, BlueZ, UPower, UDisks2, and Polkit only for relevant settings. Avoid duplicating service controls or creating a second package/update manager.

## Security and performance

Run as the user; use service authorization and Polkit for privileged changes. Validate values and preserve existing configuration on failed writes. Apply changes asynchronously and avoid polling inactive pages.

## Testing requirements

Test supported values, invalid input, authorization granted/denied, service unavailable, persistence and user/system scope, rollback after failed application, accessibility, and responsiveness.

## Implementation stages

1. Inventory setting domains and designate authoritative owners.
2. Define System API contracts and authorization boundaries.
3. Implement read-only status and then approved write operations.
4. Test failure recovery, persistence, and compatibility.