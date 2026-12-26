---
title: Installers never start extend watch, so shim folders leave PATH index 0
repository: dev-centr/pathman
issue_number: 2
url: https://github.com/dev-centr/pathman/issues/2
submitted: 2026-12-25
status: submitted
media: none
---

The Pathman installers put the shim folders at the front of User PATH once, then never keep them there. Later installers prepend their own folders, and nothing is running to put the shims back.
