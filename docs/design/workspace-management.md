# Novera Workspace Management

**Document version:** 0.1  
**Status:** Proposed specification; workspace management is in the approved Shell baseline, but compositor-specific behavior requires review.

## Purpose

Provide a consistent Novera Shell interface for viewing and switching workspaces while delegating window and workspace operations to the selected proven Wayland compositor.

## Architecture and functionality

The Shell should present the workspaces and active-workspace state exposed by the compositor/session integration. Users should be able to switch workspaces through the Shell and supported keyboard shortcuts. Window movement, workspace creation/removal, naming, persistence, and animation behavior are proposals requiring confirmation against the selected compositor. Novera will not implement a compositor or claim unsupported operations.

## Dependencies and integrations

Integrates with Novera Shell, the selected Wayland compositor, Wayland/XWayland sessions, and existing session/window-management interfaces. The compositor choice and supported protocol extensions are not established in the inspected documentation.

## Security and performance

Operate only within the current user's graphical session; do not request elevated privileges. Prefer compositor events over polling. Keep workspace previews optional and avoid continuous thumbnail capture when inactive.

## Testing requirements

Test switching, active-state synchronization, unsupported compositor capabilities, compositor restart/disconnection, keyboard access, multiple displays, XWayland windows, and idle resource use on each supported compositor.

## Implementation stages

1. Select and document compositor integration capabilities.
2. Define a capability-aware workspace interface.
3. Implement state display and switching.
4. Add only approved operations and verify multi-display behavior.