# Novera Notification Center

**Document version:** 0.1  
**Status:** Proposed specification; notifications are in the approved Shell baseline, while presentation and retention details require review.

## Purpose

Offer a unified place to review and dismiss desktop notifications while keeping notification delivery with the existing desktop/system interfaces.

## Architecture and functionality

The Notification Center is a Qt 6/QML Novera Shell view backed by the Novera Notification Service and System API notification interface. The baseline calls for application identification, history, dismissal, priorities, and Do Not Disturb integration. This proposal presents notifications by application and priority and provides individual and bulk dismissal; history limits, grouping, and which notification types persist require approval. Do Not Disturb suppresses eligible presentation without silently changing the source application's notification state.

## Dependencies and integrations

Integrates with Novera Shell, Top Bar, Quick Settings, Novera Notification Service, and the System API. Applications remain responsible for submitting notifications through supported interfaces.

## Security and performance

Display only notification data delivered to the active user's session. Avoid exposing notification contents on a locked session unless an explicit privacy policy permits it. Bound retained history and avoid duplicate polling; exact retention limits are open decisions.

## Testing requirements

Test delivery, application attribution, priorities, dismissal, Do Not Disturb, service disconnection/reconnection, multi-user isolation, locked-session privacy, accessibility, and bounded history behavior.

## Implementation stages

1. Confirm notification lifecycle and retention policy.
2. Implement the view against the service interface.
3. Integrate dismissal and Do Not Disturb state.
4. Validate privacy, failure handling, accessibility, and load behavior.