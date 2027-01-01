**What was wrong and why**

DirectLook and the rustyfiles preview pane can show a KDL, SDL or CentrMark file. File Explorer's preview pane cannot: Windows has no handler for those extensions, and rustyfiles only hosts other programs' preview handlers. Selecting one of these files in Explorer left the preview pane empty.

**What these files are**

These names are uncommon outside the projects that already use them.

**KDL** (the KDL Document Language) is a text format for a tree of named nodes. A `.kdl` file stores config or other data a program will read. It is not a written document. The current spec is KDL 2.0.0.

- Home and playground: https://kdl.dev/
- Spec: https://kdl.dev/spec/
- Short page: https://wiki.devcentr.org/wiki/Reference:KDL

**SDL** here means **SDLang** (Simple Declarative Language). A `.sdl` or `.sdlang` file is also a tree of named tags, used for config. It is not the SDL graphics library from https://libsdl.org/.

- Home: https://sdlang.org/
- Language guide: https://github.com/dlang-community/SDLang-D/wiki/Language-Guide
- Short page: https://wiki.devcentr.org/wiki/Reference:SDLang

**CentrMark** is markup for technical writing. A `.cmk` file is a document. The block between `---` lines is frontmatter, written in SDLang rather than YAML.

- Project docs: https://dev-centr.github.io/centrmark/
- Repository: https://github.com/dev-centr/centrmark
- Short page: https://wiki.devcentr.org/wiki/Reference:CentrMark

KDL and SDLang are data. CentrMark is a document.

**What this changes**

- A preview handler DLL, `rustyfiles_preview.dll`, shows those files in File Explorer's preview pane as the same text DirectLook draws.
- Settings > rustyfiles and Windows > Replace File Explorer has a switch, off by default. An install and the first start register nothing. Turning the switch on registers the handler for this Windows user only, and only when no other program already previews that extension.
- The parsers moved to `rf-core` so the DLL can use them without the interface. The same move fixes the panics and the two CentrMark render bugs from the review of #8759: a cut on a letter boundary, a KDL indent counted in letters, a limit on nested type names, a language island that closes, and an address such as `me@example.com` that stays an address.
- Depends on #8759. Until that lands, this pull request also contains those two commits, rebased onto today's main.

**How I tried it**

Windows 11 (build 26300). A debug build with its own settings folder opened Settings on Replace File Explorer. The new switch was there and off. Starting that copy did not write the preview handler into the registry.

![The Explorer preview switch, off, on a test copy](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/rustyfiles-explorer-format-preview/settings-switch.png)

`cargo test --workspace` ran. The preview handler tests, the scratch-key registration test, the parser tests and the Settings guards passed. Four `rf-win` tests failed in that full run (`the_known_folder_lookup_is_repeated_until_it_has_answered`, `the_known_folders_are_asked_of_the_system`, `pdf_preview_isolates_out_of_process_and_detaches_cleanly_across_threads`, `a_preview_job_does_not_wait_for_the_shell_thread`) and passed when each was run alone.

**What I did not try**

I did not turn the switch on, so File Explorer's own preview pane was not tried on a real file. Doing that would register the handler on this machine. ARM64 was not built here. Linux has no Explorer preview pane.

**For the update notes**

File Explorer's preview pane can show KDL, SDL and CentrMark files.
