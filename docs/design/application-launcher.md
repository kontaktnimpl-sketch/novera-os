# Novera Application Launcher

**Document version:** 0.1  
**Status:** Proposed specification; the launcher is part of the approved Novera Shell baseline, while the behavior below requires review.

## Purpose

Provide a keyboard- and pointer-accessible entry point to installed applications without duplicating package installation or desktop-session responsibilities.

## Architecture and functionality

The launcher is a Novera Shell component built with Qt 6/QML. Its proposed initial view searches installed application metadata and presents categories, favorites, recently used applications, and icons, consistent with the Shell overview. Selecting an entry requests launch through the desktop application integration already available to the session. Search results must distinguish unavailable or invalid launch entries rather than implying they can run. Ranking, history retention, and category rules remain open decisions.

## Dependencies and integrations

Integrates with Novera Shell, Novera System API application information, and the desktop's standard application-launch mechanism. It must not act as an App Center or package manager.

## Security and performance

Treat application metadata as untrusted display data; launch only registered desktop entries through the session mechanism. Do not execute search text as a command. Keep recent-use data per user. Search should be asynchronous, avoid polling, and remain responsive with a large installed-app list.

## Testing requirements

Test search, category/favorite/recent views, keyboard navigation, empty results, unavailable entries, launch failures, accessibility, and responsiveness with representative catalog sizes. Verify metadata cannot inject executable commands.

## Implementation stages

1. Define application metadata and launch interfaces.
2. Implement the searchable accessible view.
3. Add categories and per-user favorites/recent state after retention behavior is approved.
4. Test failure handling, accessibility, and resource use.