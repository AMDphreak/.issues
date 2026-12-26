# Devolutions/UniGetUI pull request 6081

- URL: https://github.com/Devolutions/UniGetUI/pull/6081
- Title: Show running operations on a board with per-step progress rings
- Branch: AMDphreak/UniGetUI `feature/kanban-update-progress`
- Status: submitted, ready for review
- Body: `pr-body.md`
- Download screenshots added after the rebuilt window showed the VectorCraft ring move from 0% to 98%, then Verifying.
- Board slide and column layout pushed in `107965d81`. A ripgrep download showed the card in Downloading, then settled in Done, with headers at the top and columns filling the panel.
- Header rule and equal column height pushed in `9ebfa9d09`. The rebuilt window showed the rule under each title and five columns of one height filling the panel. Those checks downloaded the ripgrep installer and did not install it.
- Slide timing pushed in `94f6e00a2`. Sixteen WinGet installer downloads ran on the board; frame intervals stayed near 8 ms. `gh pr edit --attach` was refused because this account has no write access on Devolutions/UniGetUI, so the parallel-download screenshot uses the raw `.issues` URL.
