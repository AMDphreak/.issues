## Summary
Hi! When several updates run at once, the operations list shows each package as a row, and redirected WinGet output does not print a percentage. It is hard to see which packages are waiting, downloading, verifying the hash, or installing.

This PR adds an optional board view for that:

- Each operation is a card that moves through Waiting, Downloading, Verifying, Installing, and Done.
- Each card has a small ring that fills from 0% to 100% for the current step. The ring does not loop.
- Download progress comes from the growing installer file, compared with the download size when that size is known. Other steps advance from the lines the manager prints. A step with no inner percentage stays at the last measured value until that step finishes.
- The board is off by default. The operations panel has a Board/List button, and Package operation preferences has the same switch.
- The existing list stays available.

WinGet often prints no percentage during install, so that ring stays at 0% until the success line.

Happy to adjust the columns or keep the list as the only default if that fits the project better.

Relates to #5068

- [x] **I have read the [contributing guidelines](https://github.com/Devolutions/UniGetUI/blob/main/CONTRIBUTING.md#coding), and I agree with the [Code of Conduct](https://github.com/Devolutions/UniGetUI/blob/main/CODE_OF_CONDUCT.md)**.
- [x] **Have you checked that there aren't other open [pull requests](https://github.com/Devolutions/UniGetUI/pulls) for the same changes?**
- [x] **Have you tested that the committed code can be executed without errors?**
- [x] **Have you confirmed that this issue is caused by UniGetUI itself, and not by the package manager or the package involved?**
This is a UniGetUI display change. WinGet still does the install.

## Screenshots
Download ring on the rebuilt window, at the start of a VectorCraft download:

![Downloading at 0 percent](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/unigetui-operations-board/board-downloading-start.png)

The same download after the installer file grew. The ring is nearly full, at 98%:

![Downloading at 98 percent](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/unigetui-operations-board/board-downloading-98.png)

After the download finished, the card moved to Verifying:

![Verifying column after the download](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/unigetui-operations-board/board-verifying.png)

Board view while an update is installing, with a failed operation already in Done:

![Board view with Installing and Done columns](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/unigetui-operations-board/board-installing-and-done.png)

Successful update finished on the board, with a full ring:

![Finished update on the board](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/unigetui-operations-board/board-finished.png)

The Board/List switch restored the classic operation card:

![Classic list view of the same operations panel](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/unigetui-operations-board/list-view.png)

Package operation preferences, with the board switch on:

![Show running operations as a board setting](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/unigetui-operations-board/board-setting.png)

## How to try it
1. Open Package operation preferences and turn on **Show running operations as a board**, or use the **Board** button on the operations panel.
2. Start an update or an installer download from the UniGetUI window.
3. Watch the card move between the columns. The ring should fill for the current step and stay still when that step has no new measurement.
4. Use **List** to return to the classic cards.

## What was tested
- Windows 11, debug Avalonia build, portable settings copy.
- Unit tests for the step tracker and the WinGet download meter: 11 passed on both net10.0 and the Windows target.
- On a real window: board columns, a card in Downloading at 0% and later at 98%, a card in Verifying after that download, a card in Installing at 0% while the live line said starting the install, a finished card in Done with a full ring, a failed card in Done at 100%, the List toggle, and the settings checkbox.

## What was not tested
- macOS and Linux windows were not run.
- Other package managers were not exercised on a live window. The step tracker reads the same status and log lines those operations already produce.
- Workflow runs on this pull request are waiting for a maintainer to approve them. This account cannot approve those runs.

During the window check, the portable copy updated T3 Code from 0.1.17 to 0.1.18 and Postman from 12.26.0 to 12.42.3. An Android Studio update failed before changing the installed 2025.2, because that portable copy was missing the elevation helper. The VectorCraft update used for the download screenshots was canceled after the download, so VectorCraft stayed at 0.17.0.
