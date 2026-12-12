# Novera Terminal

**Document version:** 0.1  
**Status:** Proposed specification; Novera Terminal is named in the approved application baseline, while detailed behavior requires review.

## Purpose

Provide a graphical terminal emulator for interactive user shells without adding an alternate system administration or privilege mechanism.

## Architecture and functionality

Novera Terminal is a Qt 6/QML application hosting a user-selected or system-configured shell through standard pseudo-terminal facilities. Shell selection, profiles, tabs, split panes, and terminal-specific settings are implementation proposals, not approved feature commitments. The terminal must preserve normal shell semantics and expose process exit and terminal errors accurately.

## Dependencies and integrations

Integrates with the graphical session, system-installed shell, pseudo-terminal facilities, and per-user settings. It is not a replacement for systemd service management, package backends, or Polkit.

## Security and performance

Run as the logged-in user and never elevate automatically. Treat pasted commands and terminal output as untrusted; do not execute commands on paste without a clear, separately approved interaction. Avoid logging terminal contents or secrets. Bound scrollback and rendering work for large output streams.

## Testing requirements

Test input/output correctness, resize and Unicode handling, child-process cleanup, shell exit, large output, malformed escape sequences, copy/paste confirmation behavior, accessibility, and memory use.

## Implementation stages

1. Select the terminal rendering and PTY integration approach.
2. Implement a minimal interactive terminal with user permissions.
3. Add approved session and appearance settings.
4. Test process lifecycle, untrusted output, and performance.