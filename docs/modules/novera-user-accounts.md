# Novera User Accounts

**Document version:** 0.1  
**Status:** Proposed specification; local accounts and Administrator/Standard roles are in the approved security baseline, while management workflows require review.

## Purpose

Define how Novera applications display account and session information and request authorized account administration through established system components.

## Architecture and functionality

The System API may expose current-user, role, session, and available-account information as described in its baseline. Account administration should use the existing Linux account mechanisms through a narrowly scoped privileged service, rather than application-side direct writes to system account files. This specification does not decide which users can administer accounts, required authentication rules, or the exact account-management features.

## Dependencies and integrations

Integrates with system account databases and session management, Novera System API, D-Bus, and Polkit for privileged operations. Authentication and account provisioning mechanisms remain owned by established system components.

## Security and performance

Never expose password hashes, authentication secrets, or sensitive account fields through the API or logs. Validate identifiers and requested changes. Require explicit authorization for administrative actions, use least privilege, and avoid revealing other users' data to unprivileged sessions. No background polling is needed for static account fields.

## Testing requirements

Test role and session reporting, authorized and denied operations, invalid identifiers, concurrent changes, sensitive-field redaction, service failure, and multi-user isolation using disposable test accounts.

## Implementation stages

1. Approve account-management scope and authorization policy.
2. Define read-only identity/session interfaces.
3. Design a narrowly scoped privileged operation interface.
4. Test denial paths, data minimization, and recovery.