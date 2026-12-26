A later read of this PC adds the prepend that moved the shims.

Python Launcher **3.15.3150.0** installed on 2026-12-25 (`InstallDate` 20261225). The second-opinion check put that install at 21:24:57 local, and User PATH then started with `C:\Users\rjamd\AppData\Local\Programs\Python\Launcher\`. The last `auto-sync-report.json` was 23 Dec 03:10, `Already at top of User PATH`, combined length 3708.

I later ran `pathman shim ensure-path`. User PATH now starts with `.local\bin` and `.local\bin\auto`, then Python Launcher. `pathman-gui` is running. `pathman extend watch` is still not running, so the next prepend can push the shims down again.
