# Novera Themes and Appearance

**Document version:** 0.1  
**Status:** Proposed specification; system-wide visual styling and light/dark adaptation are in the approved design baseline, while customization behavior requires review.

## Purpose

Define a consistent appearance model shared by Novera Shell and native applications, without imposing a new toolkit or replacing application-specific accessibility settings.

## Architecture and functionality

A shared Qt 6/QML style layer may expose approved design tokens for color, typography, spacing, icons, and restrained motion. Light and dark appearance are baseline requirements. User-selectable theme catalogs, accent colors, automatic switching, and third-party themes are proposals, not approved commitments. Settings should apply consistently to Shell surfaces and Novera applications that opt into the shared style; document exceptions rather than forcing unsupported applications to comply.

## Dependencies and integrations

Integrates with Novera Shell, Novera Settings, Qt 6/QML components, and per-user configuration. Accessibility preferences such as text scaling, high contrast, and reduced motion must remain available as specified by Shell design.

## Security and performance

Do not load executable theme code or unrestricted external assets as part of theming. Validate and bound imported visual data if custom themes are later approved. Avoid expensive blur, continuous effects, and repeated full-interface reloads.

## Testing requirements

Test light/dark consistency, contrast, text scaling, high contrast, reduced motion, persistence, missing assets, invalid settings, and rendering cost across supported displays.

## Implementation stages

1. Approve shared visual tokens and accessibility precedence.
2. Implement the built-in style and light/dark support.
3. Connect per-user appearance settings.
4. Validate contrast, scaling, and rendering before considering extensions.