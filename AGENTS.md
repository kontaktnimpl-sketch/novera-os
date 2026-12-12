Novera OS — Agent Instructions

1. Project Overview

Novera OS is a lightweight, modern Linux distribution based on Arch Linux. It aims to provide its own desktop environment, integrated system applications, system services, and gaming optimizations.

The project is currently in the planning and early development stage.

2. Core Architecture

The following decisions are approved and must not be changed without explicit project approval:

* Base distribution: Arch Linux
* Architecture: x86_64
* Default kernel: Linux LTS
* Init system: systemd
* Package manager: pacman
* Default filesystem: Btrfs
* Alternative filesystem: ext4
* Bootloader: systemd-boot
* Default boot mode: UEFI
* Display protocol: Wayland with XWayland support
* Main UI framework: Qt 6 / QML
* Desktop environment: custom Novera Shell
* System services: NetworkManager, PipeWire, BlueZ, UPower, Polkit, UDisks2 and XDG Portals

Do not create a custom Wayland compositor from scratch. Use a proven existing solution initially.

3. Development Principles

* Keep the system lightweight and efficient.
* Avoid unnecessary background services and preinstalled applications.
* Prefer mature, maintained technologies.
* Do not reinvent existing system components without a strong reason.
* Keep the architecture modular.
* Document important technical decisions.
* Maintain consistency across all Novera applications.
* Never claim that a feature works unless it has been implemented and tested.

4. Coding Rules

* Write readable, maintainable and documented code.
* Use clear naming conventions.
* Avoid unnecessary dependencies.
* Handle errors explicitly.
* Validate external input.
* Never hardcode passwords, API keys, tokens or other secrets.
* Do not silently overwrite user data.
* Do not introduce breaking changes without documenting them.

5. Security and System Safety

* Preserve hardware thermal and electrical safety limits.
* Never disable security protections to improve performance.
* Verify package signatures and integrity.
* Use least-privilege permissions.
* Require explicit approval for destructive operations.
* Do not execute downloaded scripts blindly.
* Treat external repositories and AUR packages as less trusted sources.

6. Gaming and Performance

Gaming Mode must work as a system-wide performance profile.

It may coordinate supported power, CPU, GPU and background-process settings.

It must:

* Respect hardware capabilities.
* Avoid automatic overclocking and voltage changes.
* Never disable thermal protections.
* Restore previous settings when Gaming Mode ends.
* Support per-game profiles.

7. Testing Requirements

* Test every implemented feature.
* Do not use mock functionality as a substitute for real implementation.
* Test installation, boot, updates and recovery.
* Test failure scenarios where practical.
* Document known limitations.
* Do not mark unfinished components as complete.

8. Collaboration Rules

Before implementing a major feature:

1. Inspect the existing project.
2. Explain the proposed implementation.
3. Identify dependencies and risks.
4. Prepare an implementation plan.
5. Wait for approval when the change affects approved architecture or user data.

Work in small, understandable stages.

9. Documentation

Keep documentation updated whenever architecture, dependencies, configuration or behavior changes.

Record important decisions and explain why they were made.

10. Final Principle

Build a real, reliable and bootable operating system — not merely a visual prototype.

Correctness, maintainability, security and stability take priority over rushing development.
