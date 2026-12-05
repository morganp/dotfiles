# Todo

## Herdr app

- [x] Add pve to herdr-core: `hc machine add herdr-remote --name pve --install` (done 2026-12-04, hc 0.1.23 on pve).
- [x] `hc exec --on pve cat <file>` copies binary files intact (6.2 MB PDF, sha256 matched on both ends, 2026-12-04). `hc file read` refuses non-UTF-8 files (`not_text`, hint: use `hc exec cat`), so remote file tools must use `hc exec cat`, never `hc file read`, for PDFs and other binaries.
- [x] Files panel: right-click Open / Open With (searchable), keyboard browsing, double-click enter, Machines sidebar heading. Now in the fork's shipped mods (`defaults/mods/files`, `files-menu`, `sheet-side`), released as 0.1.20-browser.3 (2026-12-04); local clones removed.
- [ ] Remote files edit in place: use the fork's `remote-files` feature (`herdr-app do remote.path --machine <m> --path <p>`) instead of the current `hc exec cat` copy, so saves go back to the remote machine. Build with `HERDR_FEATURES=browser,remote-files` (the cask already does).
- [x] Install `tdf` locally (Brewfile) for viewing PDFs inside Herdr terminals.
- [ ] Herdr app bug: tdf falls back to blocky half-block characters. Herdr answers its startup queries out of order (cell size and status before Kitty OK and device attributes), so tdf decides there is no Kitty support. Report it to Herdr; retest tdf after a Herdr update.
- [ ] Try `tdf` over ssh on the ssh-only machine (install it there too).
- [ ] Optional: ask Herdr for a built-in PDF element (`app.feedback`).
- [x] Switch to the browser-pane Herdr fork (cask `herdr-app-browser` 0.1.20-browser.3 installed 2026-12-04; fork default branch is now `main`).
