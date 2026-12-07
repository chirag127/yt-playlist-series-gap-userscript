---
type: Architecture
description: Structure and data flow of yt-playlist-series-gap.user.js.
tags: [userscript, youtube, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One file: `yt-playlist-series-gap.user.js` (v1.0.2). It needs `yt-core-lib-1.4.0.js` through `@require`. It exits if `Ytk` is missing or the `seriesGap` feature is off.

## Flow

1. `mount()` adds one **Series gaps** button with `Ytk.mountToolbar` on a playlist page or a watch page with a playlist panel. It retries on `yt-navigate-finish` and `yt-page-data-updated`.
2. `titles()` reads loaded rows (`yt-lockup-view-model`, `ytd-playlist-video-renderer`, `ytd-playlist-panel-video-renderer`). It uses `Ytk.lockupToItem` or the title link.
3. `analyse()` calls `Ytk.parseEpisode` on each title. It groups by season (or one pool), then finds missing numbers between the observed min and max and any duplicate numbers.
4. `seriesGap()` renders the result with `Ytk.panel`, `Ytk.kv` and `Ytk.note`.

## Settings

Stored under the core `settings` key via `Ytk.storeGet` and `Ytk.storeSet`:
`seriesGapMinTitles` (default 3, clamped 2-50), `seriesGapBySeason` (default on), `seriesGapShowUnnumbered` (default off).
The single menu command `Settings…` opens `Ytk.openSettings`.
