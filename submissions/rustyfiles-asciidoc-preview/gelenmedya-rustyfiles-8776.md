---
title: DirectLook and the preview pane show AsciiDoc as a page
repository: gelenmedya/rustyfiles
pull_number: 8776
url: https://github.com/gelenmedya/rustyfiles/pull/8776
submitted: 2027-01-01
status: submitted
media: raw_github
---

**What was wrong and why**

A `.adoc` or `.asciidoc` file opened as plain text in DirectLook and in the preview pane. Markdown already opens as a page. AsciiDoc is the same kind of document, so the source lines hide the headings, lists and code.

**What these files are**

AsciiDoc is markup for technical writing. A `.adoc` or `.asciidoc` file is a document: headings, paragraphs, lists, tables, notes and fenced code. It is the format Antora and many manuals are written in. `.asc` is left out, because that extension is also used for other files.

- Home: https://asciidoc.org/
- Language docs: https://docs.asciidoctor.org/asciidoc/latest/

**What this changes**

- DirectLook (Space) and the preview pane show an AsciiDoc file as a page: headings, bold and italic, links, lists, tables, notes, and source blocks with their language.
- A file the reader cannot follow still opens as its source.
- No new dependency.

**How I tried it**

Windows 11 (build 26300), a debug build of this branch with its own settings. The preview pane and DirectLook both opened `notes.adoc` as a page: the heading, the bold name, the note, the list, the rust block and the link.

![The preview pane showing notes.adoc as a page](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/rustyfiles-asciidoc-preview/preview-pane-2.png)

![DirectLook showing notes.adoc as a page](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/rustyfiles-asciidoc-preview/directlook-2.png)

`.\scripts\cargo-guard.cmd test -p rf-app --lib` passed, including the AsciiDoc reader tests, the viewer picker, and the preview-pane text-type test.

**What I did not try**

File Explorer's preview pane, hover peek, Linux, ARM64, Windows 10, and a full AsciiDoc conformance suite. The reader covers the files people keep on disk for a preview, not every corner of the language. Explorer preview for other new formats is still in #8769.

**For the update notes**

DirectLook and the preview pane show AsciiDoc files as a page.
