Novera OS — Service Communication

Document version: 0.1

1. Purpose

This document defines how Novera OS services, applications and desktop components communicate.

The communication architecture should be secure, modular, efficient and maintainable.

2. Main Communication Technologies

D-Bus

D-Bus is the primary communication mechanism between system services and desktop components.

It is used for:

* Network status
* Audio status
* Bluetooth status
* Power information
* Storage events
* Session information
* Notifications
* System service integration

Qt Signals and Slots

Qt signals and slots are used for communication inside Qt applications and related UI components.

Standard Linux Interfaces

Existing Linux interfaces should be preferred for hardware and system information whenever possible.

Novera System API

Novera System API provides a consistent abstraction for native Novera applications.

It should not unnecessarily duplicate existing Linux functionality.

3. Service Separation

Services should have clearly defined responsibilities.

Examples:

* Novera Update Service — update coordination.
* Novera Notification Service — notification integration.
* Novera Gaming Service — gaming profiles and supported performance controls.
* Novera Account Integration — account and session integration.
* Novera Settings Backend — settings storage and configuration.

Existing services such as NetworkManager and PipeWire remain responsible for their respective system functions.

4. Communication Rules

* Use asynchronous communication when appropriate.
* Avoid blocking the graphical interface.
* Validate incoming data.
* Handle service disconnections.
* Return meaningful errors.
* Avoid unnecessary polling.
* Use events and signals where practical.
* Prevent circular dependencies between services.

5. Permissions

Communication must respect user and system permissions.

* Ordinary applications must not receive unrestricted system access.
* Privileged actions require appropriate authorization.
* D-Bus policies must restrict access where necessary.
* Sensitive data must not be broadcast unnecessarily.

6. Failure Handling

If a service becomes unavailable:

1. Detect the failure.
2. Inform dependent components.
3. Preserve the current safe state.
4. Retry only when appropriate.
5. Display a useful error if user action is required.
6. Record relevant diagnostic information.

A failure in an optional service should not unnecessarily crash the desktop.

7. Startup and Dependencies

Services should start according to their actual dependencies.

Avoid starting every optional component during boot.

Use systemd dependency management where appropriate.

8. Logging

Services should use structured logging through journald.

Logs should contain useful diagnostic information without exposing passwords, tokens or other secrets.

9. Performance

* Avoid unnecessary background communication.
* Avoid excessive polling.
* Prefer event-driven updates.
* Keep service memory usage low.
* Avoid duplicate monitoring of the same resource.

10. Testing

Test:

* Service availability
* D-Bus permissions
* Reconnection after service failure
* Invalid input handling
* Permission denial
* Communication between applications
* Startup dependencies
* Resource consumption

11. Design Principle

Communication between Novera OS components must remain predictable, secure and loosely coupled.

Each service should have one clearly defined primary responsibility.
