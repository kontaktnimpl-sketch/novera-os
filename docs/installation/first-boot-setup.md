# Novera First Boot Setup (OOBE)

**Document version:** 0.1  
**Status:** Proposed specification; first-boot behavior is not detailed in the approved architecture and requires review.

## Purpose

Guide a user through necessary initial configuration after installation without duplicating the installer or silently changing system policy.

## Architecture and functionality

OOBE is a first-session Qt 6/QML workflow that may collect only the choices required to make the installation usable. Candidate topics include account/session readiness, locale, time zone, network status, and initial privacy or update preferences; this candidate list is a proposal, not approved scope. Account creation, administrator assignment, mandatory versus skippable steps, and whether setup resumes after interruption are open decisions. OOBE should distinguish system configuration from per-user preferences and report each result.

## Dependencies and integrations

Integrates with local account/session mechanisms, Novera System API, NetworkManager, system locale/time facilities, and Novera Settings where appropriate. Privileged account or system changes must use approved services and Polkit authorization.

## Security and performance

Never collect or log account passwords beyond the established authentication flow. Validate input, protect personal information, and require explicit confirmation for persistent system changes. Keep setup local and responsive; do not require a network connection unless an approved step truly needs it.

## Testing requirements

Test fresh installs, skipped and resumed steps, unavailable network, invalid locale/time settings, authorization denial, existing accounts, interrupted setup, privacy of stored values, and keyboard/accessibility behavior.

## Implementation stages

1. Approve required setup tasks and account policy.
2. Define persistence and interruption semantics.
3. Implement only required configuration flows through supported services.
4. Test offline, failure, and accessibility paths.