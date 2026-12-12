# Novera Game Profiles

**Document version:** 0.1  
**Status:** Proposed specification; per-game profiles are required by the approved gaming principles, while matching and persistence behavior require review.

## Purpose

Allow users to select a distinct, bounded Gaming Mode configuration for an individual game without altering that game's files or granting it system-level privileges.

## Architecture and functionality

Profiles are per-user configuration consumed by the Novera Gaming Service. A profile may select only controls supported by the Gaming Mode service and detected hardware. The approved requirements call for per-game profiles; profile fields, game identification, automatic activation, conflict precedence, and sharing/export are undecided. Automatic matching should be disabled until a stable identification method and user confirmation policy are approved. Unknown games use the default profile rather than guessed settings.

## Dependencies and integrations

Integrates with Gaming Mode, Novera System API, per-user settings, and supported game/session identification. It does not replace game launchers, Proton, or package management.

## Security and performance

Treat game metadata and imported profile data as untrusted. Validate and bound all values; never accept arbitrary commands or scripts in a profile. Do not allow a profile to disable thermal safeguards or request overclocking/voltage changes. Profile lookup should not add noticeable launch delay.

## Testing requirements

Test default and per-game selection, ambiguous or missing identifiers, invalid profile values, user isolation, profile deletion, service failure, and safe fallback with unsupported hardware.

## Implementation stages

1. Approve profile schema and game-identification behavior.
2. Store and validate per-user profiles.
3. Connect profiles to explicit Gaming Mode requests.
4. Add automatic matching only after security and UX review.