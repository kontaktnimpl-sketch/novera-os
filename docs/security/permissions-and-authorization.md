# Permissions and Authorization

**Document version:** 0.1  
**Status:** Proposed specification; least privilege and Polkit authorization are approved principles, while action-specific policy requires review.

## Purpose

Define how applications request sensitive operations and how authorization decisions are enforced independently of the graphical interface.

## Architecture and functionality

Applications run as the logged-in user. A privileged operation is exposed through a narrowly scoped system service, which validates the request and delegates the decision to Polkit or the responsible established service. The UI may explain an operation but is never itself an authorization boundary. Administrator and Standard roles appear in the approved baseline; their precise mapping to local system policy and which actions require authentication remain decisions. Authorization should fail closed when the policy service is unavailable.

## Dependencies and integrations

Integrates with Polkit, D-Bus policy, systemd-managed service identities, Novera System API, and service-specific permissions. Avoid granting a general-purpose root interface to desktop applications.

## Security considerations

Authorize each operation, not merely application launch. Validate caller identity and all request parameters; prevent confused-deputy behavior; avoid logging credentials or authorization secrets. Destructive operations require explicit user approval as required by project instructions.

## Performance considerations

Authorization is event-driven and should not be polled. Keep interfaces asynchronous for potentially slow authentication prompts and report cancellation distinctly from failure.

## Testing requirements

Test authorized, denied, cancelled, unauthenticated, malformed, replayed, and service-unavailable requests; verify D-Bus policy and that a UI bypass cannot invoke privileged functionality.

## Implementation stages

1. Inventory privileged actions and identify their owning services.
2. Define caller, policy, and error contracts for each action.
3. Implement narrow service interfaces and policy rules.
4. Test denial and cancellation paths before exposing controls.