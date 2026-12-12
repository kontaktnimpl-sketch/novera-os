Novera OS — System Components

Document version: 0.1

1. Architecture Layers

Novera OS is divided into six logical layers.

Layer 1 — Hardware

Physical computer components:

* CPU
* GPU
* RAM
* Storage devices
* Network adapters
* Audio devices
* Input devices
* Displays
* Battery and power hardware

Layer 2 — Linux Base

Responsible for hardware access and fundamental operating system functionality.

Components:

* Linux LTS kernel
* Kernel modules
* Firmware
* systemd
* Device management
* Filesystem support
* Hardware drivers

Layer 3 — Core Services

Provides shared operating system functionality.

Components:

* NetworkManager
* PipeWire
* BlueZ
* UPower
* D-Bus
* Polkit
* UDisks2
* XDG Portals

Layer 4 — Novera System Platform

Provides common interfaces for the desktop and applications.

Components:

* Novera System API
* Session management
* User account integration
* Notification service
* Settings backend
* Package management integration
* Update service
* Power management integration
* Hardware information service

Layer 5 — Desktop Environment

Provides the graphical user experience.

Components:

* Novera Shell
* Top Bar
* Quick Settings
* Desktop
* Application launcher
* Window management integration
* Notifications UI
* Widgets
* Novera Settings

Layer 6 — Applications

User-facing software:

* File Manager
* App Center
* Terminal
* Text Editor
* Photos
* Media Player
* Calendar
* Calculator
* Capture
* System Monitor

2. Component Communication

Components should communicate through established system interfaces.

Preferred mechanisms:

* D-Bus for system and desktop service communication.
* Qt signals and slots for communication within Qt applications.
* Documented APIs for shared Novera functionality.
* Standard Linux interfaces for hardware and system information.

Avoid unnecessary direct dependencies between unrelated applications.

3. Privilege Separation

Applications should run with normal user permissions whenever possible.

Privileged operations must use approved system services and Polkit authorization.

The graphical interface must never receive unrestricted root privileges.

4. Configuration Management

Configuration should be separated into:

* System-wide configuration
* Per-user configuration
* Application-specific configuration
* Hardware-specific configuration

Users should not lose their personal settings during normal system updates.

5. Service Management

System services should:

* Start only when needed where practical.
* Have clearly defined responsibilities.
* Recover from expected failures.
* Log important errors.
* Avoid unnecessary resource consumption.

Do not disable services blindly to improve performance.

6. Hardware Adaptation

Novera OS should detect available hardware and enable only appropriate components.

Hardware support should account for:

* Intel GPUs
* AMD GPUs
* NVIDIA GPUs
* Audio devices
* Wireless adapters
* Bluetooth devices
* Battery and power capabilities

Do not install every available driver by default.

7. Failure Isolation

A failure in an ordinary desktop application should not crash unrelated applications or essential system services.

Core services should be isolated according to their responsibilities.

The system must provide useful diagnostic information when failures occur.

8. Architectural Rule

Every component must have:

* A defined responsibility.
* Documented interfaces.
* Clear dependencies.
* Appropriate permissions.
* Testable behavior.

Avoid duplicated functionality across components.
