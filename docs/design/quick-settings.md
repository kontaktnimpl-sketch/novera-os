Novera OS — Quick Settings

Document version: 0.1
Status: Approved design specification

1. Overview

Novera Quick Settings is a centralized control panel integrated into Novera Shell.

It provides quick access to frequently used system settings without requiring users to open the full Settings application.

The visual direction is inspired by the macOS Control Center, while maintaining an independent Novera design identity.

2. Appearance

* Floating panel
* Rounded corners
* Subtle Novera Acrylic background
* Light and dark theme adaptation
* Consistent spacing and typography
* Smooth, restrained animations
* Clear separation between modules

The panel should avoid excessive transparency and visual clutter.

3. Default Modules

Initial available modules:

* Wi-Fi
* Bluetooth
* Audio
* Brightness
* Battery and Power
* Gaming Mode
* Do Not Disturb
* Night Light
* VPN status
* Media Controls

Modules should appear only when their functionality is supported.

4. Module Customization

Users can customize the panel.

Supported actions:

* Add modules
* Remove modules
* Reorder modules
* Resize modules
* Restore default layout

An Edit Modules button must remain visible on the panel background.

5. Module Sizes

Each module supports three sizes:

Small

Compact presentation with essential information and basic controls.

Medium

Provides additional information and more controls.

Large

Provides expanded controls and detailed information where appropriate.

Each module can be resized independently.

6. Module Behavior

Wi-Fi

* Display connection status.
* Enable or disable Wi-Fi.
* Display available networks.
* Open network settings.

Bluetooth

* Display Bluetooth status.
* Enable or disable Bluetooth.
* Display connected devices.
* Open Bluetooth settings.

Audio

* Volume control.
* Mute control.
* Output device selection.
* Input device selection where appropriate.

Brightness

* Display brightness level.
* Adjust screen brightness.
* Support available displays.

Battery and Power

* Display battery level.
* Display charging status.
* Show active power profile.
* Allow supported power profile changes.

Gaming Mode

* Enable or disable Gaming Mode.
* Display active gaming profile.
* Provide access to per-game profile settings.

Do Not Disturb

* Enable or disable Do Not Disturb.
* Display current state.
* Provide access to notification preferences.

Night Light

* Enable or disable Night Light.
* Adjust color temperature.
* Support scheduling.

VPN

* Display connection status.
* Provide access to available VPN connections.
* Do not expose credentials.

Media Controls

* Display current media information.
* Play and pause.
* Skip tracks where supported.
* Control playback through compatible media interfaces.

7. Editing Experience

When Edit Modules is activated:

* Available modules become visible.
* Users can add or remove modules.
* Modules can be reordered.
* Module sizes can be changed.
* Changes can be previewed.
* Users can restore the default layout.

Changes should be saved automatically or through a clear confirmation action.

8. Persistence

Customization must be stored per user account.

Settings should survive:

* Logout
* Restart
* Normal system updates

Different users should have independent layouts.

9. Integration

Quick Settings integrates with:

* Novera Shell
* Novera System API
* NetworkManager
* BlueZ
* PipeWire
* UPower
* Novera Gaming Service
* Novera Notification Service

Use existing system services instead of implementing duplicate functionality.

10. Performance

* Load modules only when needed.
* Avoid excessive polling.
* Use event-driven updates.
* Keep animations lightweight.
* Avoid unnecessary background processes.

11. Accessibility

* Keyboard navigation
* Accessible labels
* Clear focus indicators
* High contrast support
* Adjustable interface scaling

12. Design Principle

Quick Settings should be customizable, informative and fast to use.

It should provide useful system controls without becoming a second full Settings application.
