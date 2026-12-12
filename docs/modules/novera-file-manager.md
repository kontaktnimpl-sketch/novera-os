# Novera File Manager

**Document version:** 0.1  
**Status:** Proposed specification; Novera File Manager is named in the approved application baseline, while detailed behavior requires review.

## Purpose

Provide a native graphical interface for users to browse and manage files using ordinary filesystem permissions and established desktop integrations.

## Architecture and functionality

The application is planned as a Qt 6/QML native application. The initial scope should focus on browsing locations available to the current user, basic navigation, and explicit file operations. Archive handling, remote locations, previews, tabs, and bulk operations are not confirmed features and require separate decisions. The application must report operation progress and errors accurately; it must not silently overwrite or delete data.

## Dependencies and integrations

Integrates with the desktop session, standard filesystem interfaces, Novera System API where system/device information is needed, and XDG Portals for supported sandboxed application interactions. Mount and storage operations remain with UDisks2 and appropriate authorization.

## Security and performance

Do not run with elevated privileges. Treat file names, metadata, previews, and removable media as untrusted. Require clear user intent for overwrite and destructive operations. Avoid loading large directories or file contents synchronously; bound preview resources.

## Testing requirements

Test permission errors, symbolic links, removable-media removal, concurrent changes, large directories, overwrite/delete confirmation, malformed files, accessibility, and portal behavior where applicable.

## Implementation stages

1. Define supported locations and operation semantics.
2. Implement safe browsing and navigation.
3. Add approved file operations with explicit error reporting.
4. Add optional integrations only after threat and performance review.