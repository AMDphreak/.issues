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

**What these files are**

These names are uncommon outside the projects that already use them. The short notes below say what each file is. Each note links a longer page and the official docs.

**KDL** (the KDL Document Language) is a text format for a tree of named nodes. A `.kdl` file stores config or other data a program will read: names, values, properties, and nested children. It is not a written document. KDL grew out of SDLang. The current spec is KDL 2.0.0.

- Home and playground: https://kdl.dev/
- Spec: https://kdl.dev/spec/
- Short page: https://wiki.devcentr.org/wiki/Reference:KDL

```kdl
package {
  name my-pkg
  version "1.2.3"
  dependencies {
    lodash "^3.2.1" optional=#true
  }
}
```

**SDL** in this pull request means **SDLang** (Simple Declarative Language). A `.sdl` or `.sdlang` file is also a tree of named tags, used for config. It is not the SDL graphics library from https://libsdl.org/. Search for "SDLang" or "sdlang.org" if you need the language.

- Home: https://sdlang.org/
- Language guide: https://github.com/dlang-community/SDLang-D/wiki/Language-Guide
- Short page: https://wiki.devcentr.org/wiki/Reference:SDLang

```sdl
title "Hello"
author {
  name "Jane Writer"
}
```

**CentrMark** is markup for technical writing. A `.cmk` file is a document: headings, paragraphs, quotes, warnings, lists, and fenced code. The block between `---` lines is frontmatter, written in SDLang rather than YAML. CentrMark is not a config format.

- Project docs: https://dev-centr.github.io/centrmark/
- Repository: https://github.com/dev-centr/centrmark
- Informal spec: https://github.com/dev-centr/centrmark/blob/main/spec/informal.adoc
- Short page: https://wiki.devcentr.org/wiki/Reference:CentrMark

KDL and SDLang are data. CentrMark is a document.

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

**Review fixes (2027-01-01)**

gelenmedya reported five preview faults, and n3vzery reported the same cut in `cap()`. Commit `da774f257` fixes them and adds a test for each:

- A preview longer than 1 MiB is cut on a letter boundary.
- A KDL multiline string with a non-ASCII letter still dedents.
- Nested KDL type annotations stop at the depth limit instead of overflowing the stack.
- A `::: lang` block closes its code fence.
- `me@example.com` keeps its `@`.

The crates.io `sdlang` crate 0.0.1 still fails on a normal block such as `author {` on its own line, so this pull request keeps the in-tree parser. KDL already has the maintained `kdl` crate; rustyfiles asks before a new dependency. CentrMark has no Rust crate, and the reference parser is AGPL, which this MIT tree cannot take.

**Leak check**

Not needed. The preview reads the file once and keeps nothing extra after the window closes.

**What I did not try**

The preview pane itself, hover peek, Linux, ARM64, and a full KDL 2 or sdlang conformance suite. The parsers cover the files people keep on disk for a preview, not every corner of those formats.

**For the update notes**

DirectLook and the preview pane show KDL, SDL and CentrMark files as a list or a page.
