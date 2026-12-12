Novera OS — System API

Document version: 0.1
Status: Architecture specification

1. Purpose

Novera System API is a shared software interface connecting native Novera applications with operating system services.

Its purpose is to provide consistent, documented and secure access to system functionality.

It is not intended to replace Linux system interfaces. It provides a unified abstraction over existing technologies.

2. Core Responsibilities

The API provides access to:

* System information
* Hardware information
* User accounts
* Session information
* Notifications
* Network status
* Audio devices and volume
* Battery and power information
* Display configuration
* Storage devices
* Application information
* Package management
* System updates
* Gaming Mode
* System settings

3. Architecture

The API should be divided into independent modules.

3.1 System Information

Provides:

* OS version
* Kernel version
* System uptime
* Hostname
* CPU information
* Memory information
* Storage information

3.2 Hardware

Provides:

* CPU identification
* GPU identification
* RAM information
* Display information
* Audio hardware
* Network adapters
* Battery availability
* Hardware capabilities

3.3 User and Session

Provides:

* Current user information
* Account role
* Active session information
* Session state
* Available user accounts

Account administration requires appropriate authorization.

3.4 Notifications

Provides a common notification interface.

Features:

* Create notifications
* Update notification state
* Dismiss notifications
* Notification priorities
* Application identification

3.5 Network

Provides:

* Connection status
* Available network interfaces
* Wi-Fi status
* Ethernet status
* Network connection information

Network credentials must never be exposed to unauthorized applications.

3.6 Audio

Provides:

* Audio output devices
* Audio input devices
* Default device selection
* Volume information
* Mute state

PipeWire remains responsible for actual audio processing.

3.7 Power Management

Provides:

* Battery status
* Charging status
* Power source
* Available power profiles
* Active power profile

Must respect hardware and firmware limitations.

3.8 Storage

Provides:

* Available storage devices
* Mount status
* Filesystem information
* Available space
* Storage operation status

Privileged storage operations require authorization.

3.9 Applications and Packages

Provides:

* Installed application information
* Application metadata
* Package information
* Update availability
* Installation status

Package operations must use the system package management backend.

3.10 Gaming and Performance

Provides:

* Gaming Mode state
* Active game profile
* Supported performance controls
* CPU and GPU information
* Resource monitoring
* Performance status

All hardware changes must be supported and reversible.

4. Communication

Preferred technologies:

* D-Bus for communication with system services.
* Qt 6 / QML integration for native applications.
* Standard Linux interfaces for hardware information.
* Documented internal interfaces for Novera-specific functionality.

The API should support asynchronous operations where appropriate.

5. Security

* Applications run without root privileges by default.
* Privileged operations require Polkit authorization.
* Sensitive information must be protected.
* API access must follow least-privilege principles.
* Validate all inputs.
* Do not expose secrets through logs or notifications.

6. Reliability

The API should:

* Handle unavailable services.
* Return meaningful errors.
* Avoid blocking the graphical interface.
* Detect service disconnections.
* Support safe reconnection.
* Provide consistent status information.

7. Versioning

The API must use explicit versions.

Breaking changes require documentation and a compatibility plan.

Applications should be able to detect unsupported API versions.

8. Implementation Strategy

Implementation should happen progressively:

1. Define interfaces and data structures.
2. Implement system information.
3. Implement hardware information.
4. Implement notifications.
5. Implement network and audio integration.
6. Implement power and storage integration.
7. Implement account and session integration.
8. Implement package and update integration.
9. Implement gaming and performance integration.
10. Add tests and documentation.

Do not implement every module as one large service.

9. Design Principle

Novera System API should be modular, secure, predictable and independent of individual application interfaces.

It should make system integration easier without introducing unnecessary complexity.
