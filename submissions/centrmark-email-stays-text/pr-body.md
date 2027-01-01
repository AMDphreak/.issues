## Summary

`Write to me@example.com` was parsed as the text `Write to me`, a directive named `example`, and the text `.com`.

This keeps an address as text:

- An `@` that follows a letter, a digit, or `.`, `_`, `-`, or `+` is ordinary text.
- `@mention` after a space is still a directive.
- The informal specification and the changelog say the same rule.

## How I tried it

`dub test` in `dlang/centrmark` passed, including a new check that `me@example.com` stays one text node and that `@mention` is still a directive.

The rebuilt CLI parsed `Write to me@example.com` as one text node, and `Hi @mention[user="rjamd"]` still produced the mention directive.

## What I did not try

The website build, and other parsers besides the D reference parser.
