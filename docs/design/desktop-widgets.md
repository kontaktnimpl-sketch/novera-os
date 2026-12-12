# Novera Desktop Widgets

**Document version:** 0.1  
**Status:** Proposed specification; optional desktop widgets are in the approved Shell baseline, while widget capabilities and distribution require review.

## Purpose

Allow optional, user-controlled information or shortcut surfaces on the desktop without making widgets mandatory or adding unnecessary idle work.

## Architecture and functionality

Widgets are optional Novera Shell desktop components using Qt 6/QML. The approved baseline permits customizable widgets but does not define a widget API, catalog, third-party code model, placement rules, or lifecycle. This proposal limits initial widgets to built-in, explicitly selected components and leaves third-party extensibility for a separate decision. Users should be able to add, remove, and position supported widgets; persistence and multi-monitor placement details require design approval.

## Dependencies and integrations

Integrates with Novera Shell, per-user desktop configuration, and only the System API interfaces needed by an enabled widget. Widgets must not implement parallel privileged services.

## Security and performance

Widgets run with the user's ordinary permissions. Do not load downloaded scripts or grant ambient access to files, accounts, or network credentials. Require explicit permission design before any widget accesses sensitive data. Disable or suspend inactive polling and bound CPU, memory, and update frequency.

## Testing requirements

Test add/remove/placement persistence, unavailable data sources, malformed configuration, user isolation, permission boundaries, accessibility, and resource use with multiple enabled widgets.

## Implementation stages

1. Approve widget scope, API, and trust model.
2. Implement built-in widget lifecycle and per-user layout.
3. Add only reviewed integrations.
4. Test isolation, recovery, accessibility, and idle performance.