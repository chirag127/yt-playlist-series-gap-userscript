---
type: Playbook
description: Verification commands for the userscript, with healthy output.
tags: [userscript, verification]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no package.json, build or test suite. Checks were run on 2026-12-07.

```bash
node --check yt-playlist-series-gap.user.js
```

Healthy output: nothing, exit code 0.

```bash
grep -c "GM_registerMenuCommand(" yt-playlist-series-gap.user.js
```

Healthy output: `1`.

```bash
grep -c "innerHTML" yt-playlist-series-gap.user.js
```

Healthy output: `0`.

Static checks are not a live test. Also run the script on a series playlist with known gaps.
