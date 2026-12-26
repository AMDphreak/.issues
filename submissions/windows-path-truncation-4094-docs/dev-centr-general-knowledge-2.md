---
title: Windows PATH truncation page still describes Explorer as a 2047-character cliff
repository: dev-centr/general-knowledge
issue_number: 2
url: https://github.com/dev-centr/general-knowledge/issues/2
submitted: 2026-12-25
status: submitted
media: none
---

The published Windows PATH truncation page still tells readers that Explorer truncates or drops User PATH around 2,047 characters. Pathman and Explorer PATH Fix now treat 4,094 as the combined Machine+User Explorer cliff, 2,047 as the per-value Environment Variables dialog limit, and 1,024 as the `setx` write limit.
