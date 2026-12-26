---
title: Pathman issue 2 follow-up with Python Launcher prepend and current shim order
repository: dev-centr/pathman
issue_number: 2
url: https://github.com/dev-centr/pathman/issues/2#issuecomment-8084923275
submitted: 2026-12-25
status: submitted
media: none
---

A later read of this PC adds the prepend that moved the shims. Python Launcher 3.15.3150.0 installed on 2026-12-25. After `pathman shim ensure-path`, User PATH starts with `.local\bin` and `.local\bin\auto`. `pathman extend watch` is still not running.
