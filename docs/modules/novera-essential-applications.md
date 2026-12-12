# Novera Essential Applications

**Document version:** 0.1  
**Status:** Proposed specification; the initial application list is approved at architecture level, but inclusion in a default installation and the meaning of “essential” require review.

## Purpose

Set principles for selecting and integrating Novera's initial native applications without duplicating their individual product specifications.

## Architecture and functionality

The approved architecture names File Manager, App Center, Terminal, Text Editor, Photos, Media Player, Calendar, Calculator, Capture, System Monitor, and Settings as initial native applications. This list does not itself approve default installation, release readiness, or feature completeness. Each application should have a defined responsibility, documented interfaces, consistent Qt 6/QML design where appropriate, and a separately reviewed specification. The base system should remain minimal, and no application may be represented as complete before implementation and testing.

## Dependencies and integrations

Applications share Novera System API and desktop integration where relevant, while using established services for system capabilities. Avoid cross-application dependencies unless a documented interface is necessary.

## Security and performance

Default applications run unprivileged. Any package, storage, account, capture, or system-monitoring operation must respect its designated service and authorization boundary. Default installation must be justified against the project's minimal-system goal; startup services and background activity should be minimized.

## Testing requirements

For each candidate, verify installation metadata, launch behavior, relevant accessibility, API compatibility, permission boundaries, resource use, and graceful failure when optional services are unavailable.

## Implementation stages

1. Define “essential” and approve the default application set.
2. Assign an owner and focused specification to each application.
3. Implement and test applications independently against shared interfaces.
4. Review the installed footprint and remove unsupported default claims.