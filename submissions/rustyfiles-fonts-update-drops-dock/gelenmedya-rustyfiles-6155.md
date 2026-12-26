---
title: A Fonts start no longer applies a waiting update
repository: gelenmedya/rustyfiles
pull_number: 6155
url: https://github.com/gelenmedya/rustyfiles/pull/6155
submitted: 2026-12-25
status: submitted
media: none
---

Opening Fonts while an update was waiting applied that update, then started rustyfiles again with the Fonts argument. That process handed Fonts to Explorer and exited, so the Dock did not come back. This PR skips auto-apply on shell-place starts.
