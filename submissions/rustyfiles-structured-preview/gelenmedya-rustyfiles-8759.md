---
title: DirectLook shows KDL, SDL and CentrMark files
repository: gelenmedya/rustyfiles
pull_number: 8759
url: https://github.com/gelenmedya/rustyfiles/pull/8759
submitted: 2026-12-31
status: submitted
media: raw_github
---

**What was wrong and why**

A `.kdl`, `.sdl` / `.sdlang` or `.cmk` file opened as raw text in DirectLook and in the preview pane. Those formats are trees or documents, so the raw lines hide the structure. Add-ons cannot draw inside DirectLook or the pane, so this belongs in the app.

**What this changes**

- DirectLook (Space) and the preview pane show a KDL or SDL file as a nested list of names, values and attributes.
- A CentrMark file shows its SDL frontmatter as properties, then the page: headings, quotes, warnings, checklists and language islands.
- A file the parser cannot follow still opens as its source.
- No new dependency.

**How I tried it**

Windows 11 (build 26300), a debug build of this branch with its own settings. DirectLook opened `help.kdl`, a small `.sdl` file and `markdown-basics.cmk`.

![DirectLook showing a KDL file as a nested list](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/rustyfiles-structured-preview/directlook-kdl.png)

![DirectLook showing an SDL file as a nested list](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/rustyfiles-structured-preview/directlook-sdl.png)

![DirectLook showing a CentrMark file as a page](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/rustyfiles-structured-preview/directlook-centrmark.png)

`.\scripts\cargo-guard.cmd test -p rf-app --lib look::structured` and the viewer and preview-pane tests for these extensions passed.

**Leak check**

Not needed. The preview reads the file once and keeps nothing extra after the window closes.

**What I did not try**

The preview pane itself, hover peek, Linux, ARM64, and a full KDL 2 or sdlang conformance suite. The parsers cover the files people keep on disk for a preview, not every corner of those formats.

**For the update notes**

DirectLook and the preview pane show KDL, SDL and CentrMark files as a list or a page.
