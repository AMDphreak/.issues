---
title: An email address stays text
repository: dev-centr/centrmark
pull_number: 3
url: https://github.com/dev-centr/centrmark/pull/3
submitted: 2027-01-01
status: submitted
---

**What was wrong and why**

The reference parser treated every `@` followed by a name as an inline directive. `Write to me@example.com` became the text `Write to me`, a directive named `example`, and the text `.com`.

**What this changes**

- An `@` that follows a letter, a digit, or `.`, `_`, `-`, or `+` is ordinary text.
- `@mention` after a space is still a directive.
- The informal specification and the changelog say the same rule.

**How I tried it**

`dub test` in `dlang/centrmark` passed. The rebuilt CLI parsed `Write to me@example.com` as one text node, and `Hi @mention[user="rjamd"]` still produced the mention directive.

**What I did not try**

The website build, and other parsers besides the D reference parser.
