Novera OS — Top Bar

Document version: 0.1
Status: Approved design specification

1. Overview

Novera Top Bar is a slim, full-width desktop panel located at the top edge of the screen.

It provides quick access to system information, active application context and essential desktop controls.

2. Layout

The Top Bar is divided into three horizontal sections.

Left Section

Contains:

* Novera OS logo and system menu
* Active application name

The system menu provides access to essential system actions.

The active application name should update when the focused application changes.

Center Section

Empty by default.

It may support optional extensions in the future, but must not contain permanent default elements.

Right Section

Contains:

* Wi-Fi status
* Bluetooth status
* Audio status
* Battery status
* Clock
* Notifications
* Control Center button

System indicators should reflect actual system state.

3. Appearance

* Slim horizontal design
* Full screen width
* Subtle Novera Acrylic transparency
* Light and dark theme adaptation
* Consistent icon sizing
* Balanced spacing
* Clear visual hierarchy

Avoid excessive blur, transparency and decorative effects.

4. Interactions

System Menu

Provides access to:

* Application launcher
* Novera Settings
* System Monitor
* Lock Screen
* Log Out
* Restart
* Shut Down

Destructive or session-ending actions should require appropriate confirmation.

Network Indicator

Displays network connection status.

Clicking it opens the relevant Quick Settings controls.

Bluetooth Indicator

Displays Bluetooth status.

Clicking it opens Bluetooth controls.

Audio Indicator

Displays current audio status.

Clicking it provides access to volume and output controls.

Battery Indicator

Displays battery level and charging status when supported.

Clicking it opens power information and available power profiles.

Clock

Displays the current system time.

Clicking it may open the calendar.

Notifications

Provides access to the Notification Center.

Control Center

Opens the Quick Settings panel.

5. Behavior

* Indicators update when system state changes.
* Avoid excessive polling.
* Use existing system services through approved interfaces.
* Do not duplicate system functionality.
* Unavailable hardware indicators should be hidden or shown as unavailable appropriately.
* The panel must remain responsive.

6. Accessibility

* Keyboard navigation
* Clear focus indicators
* Accessible labels
* High contrast support
* Scalable interface elements

7. Technical Integration

The Top Bar integrates with:

* Novera System API
* Novera Notification Service
* NetworkManager
* BlueZ
* PipeWire
* UPower
* Novera Shell

8. Performance

The Top Bar should have minimal idle resource usage.

Use event-driven updates whenever possible.

Avoid unnecessary animations and background processing.

9. Design Principle

Novera Top Bar should remain simple, useful and visually unobtrusive while providing immediate access to important system functions.
