Novera OS — System Architecture

Document version: 0.1
Project: Novera OS
Status: Approved architecture baseline

1. Overview

Novera OS is a lightweight Linux distribution based on Arch Linux.

The system is designed around a modular architecture consisting of:

* Linux kernel and hardware support
* Core system services
* Novera System API
* Novera Shell
* Novera Settings
* Native system applications
* Package and update management
* Gaming and performance services

Components should remain modular while sharing consistent system interfaces.

2. Base System

Component	Technology
Distribution base	Arch Linux
Architecture	x86_64
Kernel	Linux LTS by default
Init system	systemd
Package manager	pacman
Default filesystem	Btrfs
Alternative filesystem	ext4
Bootloader	systemd-boot
Boot mode	UEFI
Display protocol	Wayland
X11 compatibility	XWayland

The default installation should contain only necessary components.

3. Desktop Architecture

3.1 Novera Shell

Novera Shell is the main desktop environment and user interface.

It includes:

* Desktop and workspace management
* Top Bar
* Quick Settings
* Notifications
* Application launcher
* Window management integration
* Desktop widgets
* System-wide visual styling

3.2 UI Technology

* Qt 6
* QML
* Wayland
* XWayland compatibility

The initial implementation should use a proven Wayland compositor rather than creating a new compositor from scratch.

4. Core System Services

The system uses established Linux components:

Service	Responsibility
systemd	Service and boot management
D-Bus	Inter-process communication
NetworkManager	Network connectivity
PipeWire	Audio and multimedia
BlueZ	Bluetooth
UPower	Battery and power information
Polkit	Privilege authorization
UDisks2	Storage device management
XDG Portals	Secure desktop application integration

5. Novera System API

Novera System API provides a shared interface between native Novera applications and system services.

Responsibilities include:

* System information
* Hardware information
* User and session information
* Notifications
* Application integration
* Update status
* Power management
* Permissions and authorization
* System configuration

Applications should not independently implement privileged system operations.

6. Applications

Native applications should share common design guidelines and system integration.

Initial applications:

* Novera File Manager
* Novera App Center
* Novera Terminal
* Novera Text Editor
* Novera Photos
* Novera Media Player
* Novera Calendar
* Novera Calculator
* Novera Capture
* Novera System Monitor
* Novera Settings

7. Package Management

Novera OS uses pacman and compatible Arch Linux packages.

Planned package sources:

* Novera Core
* Novera Apps
* Arch Linux repositories
* Optional Flatpak support
* Optional AUR support, disabled by default

System updates should use controlled and tested package sets.

8. Storage and Recovery

Btrfs is the default filesystem.

Proposed subvolumes:

* @ — root filesystem
* @home — user data
* @snapshots — system snapshots
* @var_log — system logs
* @var_cache — cache data

Snapshots provide recovery assistance but do not guarantee complete rollback of bootloader, EFI or every system change.

Recovery procedures must account for these limitations.

9. Security

Security architecture includes:

* Local user accounts
* Administrator and Standard roles
* Polkit authorization
* Package signature verification
* Optional Secure Boot
* Optional LUKS disk encryption
* Flatpak sandboxing where applicable
* Least-privilege permissions

Security mechanisms must not be disabled for performance optimization.

10. Gaming and Performance

Novera Gaming & Performance provides system-wide gaming optimization.

Planned technologies and integrations:

* Feral GameMode
* CPU frequency and energy policy controls
* cgroups v2
* Pressure Stall Information (PSI)
* Gamescope as an optional component
* Mesa and Vulkan drivers
* Proton compatibility
* DXVK and VKD3D-Proton
* Optional MangoHud

All optimizations must respect hardware capabilities and thermal limits.

11. Updates and Reliability

Novera System Updates manages:

* System packages
* Drivers
* Native applications
* Security updates
* Update history
* Recovery assistance

Btrfs snapshots should be created before appropriate system and driver updates.

The update system must never force an unexpected restart.

12. Design Principles

Novera OS should prioritize:

1. Reliability
2. Security
3. Performance
4. Maintainability
5. Consistency
6. Ease of use

13. Development Status

This document defines the approved architectural baseline.

Individual components require their own detailed specifications, implementation plans and tests.

The architecture may evolve through documented and explicitly approved decisions.
