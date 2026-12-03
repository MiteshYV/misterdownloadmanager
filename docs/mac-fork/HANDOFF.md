# Hand-off: the Mac fork, for a new session (VS Code)

This is where the Mac-native fork of Mister Download Manager stands. Written on 2026-12-01 at
the end of a Claude session on claude.ai, brought up to date on 2026-12-02 and 2026-12-03 (VS Code
sessions).
Read this file first, then `docs/mac-fork/README.md`.

## The project

- **Fork:** github.com/MiteshYV/misterdownloadmanager, branch **`mac-native`**. The
  original is github.com/anefzaoui/misterdownloadmanager. `main` is the default branch and is
  left as is.
- **Goals:**
  - a Mac-native app in Apple's Liquid Glass style, with Lucide icons;
  - torrents downloaded into a quarantine and checked (built-in checks + ClamAV) before
    they reach Downloads, with an option to quarantine every download;
  - updates only from this fork, signed with its own key;
  - the original's stable releases taken in through reviewed pull requests.
- **Versions:** the original's patch × 100 + this fork's release number. 0.5.201 is
  published. **0.5.202 is in progress and not published.**
- **Stack:** a Rust workspace with egui/eframe. The UI is painted by hand: `crates/app/src`
  (`app.rs`, `chrome.rs`, `list.rs`, `winui.rs`, `dialogs.rs`, `options.rs`). Themes are TOML
  files in `crates/app/assets/themes/`. On macOS the default look is `liquid-glass.toml`;
  `classic` keeps the Windows layout.

## How Mitesh wants to work

- Outline the plan first and wait for his OK on multi-step work. After each major step, say
  briefly what was done and what's next.
- Before deleting, overwriting or renaming an existing file, show the change and wait for
  his OK. Don't touch files outside the working folder unless he asks.
- Use descriptive file names. At the end of a task, list every file created or changed, with
  its location.
- Be direct and concise, and prefer verified facts.
- **Publish a release only on his explicit yes.**

## Done in 0.5.202 (on `mac-native`, newest first)

| Commit | What |
|---|---|
| (this commit) | CHANGELOG and this hand-off: the audit's fixes. |
| `799747ff` | Audit D-04, D-05, D-07, D-08, D-09, W-02: "System language" off Windows, no Menu key in a Mac's shortcuts, a line icon for this computer, a theme file's error, the Proxy page's last box, the status strip without the count. |
| `496a045a` | Audit G-02, M-05, D-01, D-02, D-03: dialogs and the progress window on glass (`unix::install_glass`, `dialogs::glass_band`), the Mac app icon in windows (`winui::app_logo`), no banner band, rounded list boxes, tables with the main list's titles. |
| `57a68060` | Audit W-01, G-04: the preview pane a card (`list::mac_card`), the list's progress track seen in dark. |
| `98465d3c` | Audit A-01 to A-05, M-01 to M-04: hover (`winui::MAC_HOT`), menus follow the pointer (`unix::mac_menu`'s tracking area) and light in the accent, glass buttons' pressed state, macOS button order (`winui::mac_order`, `mac_pair`, `button_row_default`), Add URL's buttons at the bottom, the delete confirm as a Mac alert. |
| `d842f8a8` | `docs/mac-fork/UI-AUDIT.md`: 27 issues of the Mac layout, each with an ID and status. |
| `adfbb995` | Menus and drop-down lists on the system's menu glass, rounded, in the app's mode. |
| `cf3000ed` | The glass behind the title bar again (the old look); the band under it moves the window. |
| `3f0576f4` | The main window's glass holds winit's view (MiteshYV/winit fork): a light window kept its title bar. |
| `ba043d63` | CHANGELOG: the dialogs, Options and Scheduler bullets. |
| `db598bda` | Progress window: the connection and piece bars on the download bar's rounded track. |
| `ea050f0b` | Scheduler's queues as a Mac sidebar (`RowList::sidebar`, a look of `winui::row_list`). Fixed: in right-to-left the light tabs' card was mirrored twice and covered the queue list. |
| `dc96f5ee` | Options pages titled as Mac Settings (bold, leading, no icon or rule); sections drawn under their captions (`winui::group_box`). Fixed: in right-to-left the page sidebar's labels were drawn over the page. |
| `02880c53` | The progress window's title bar in its mode, on its background (`dialogs::mac_title_bar`, shared with the dialogs). |
| `aecd3fa1` | Text fields without the Windows 11 bottom line. |
| `19a6c76e` | Options laid out like Mac Settings: page sidebar with icons, the page on a rounded card, window wider and shorter. Rounded section boxes. Scheduler and other light tabs drawn as capsules over a card. Quarantine's own empty view. Cut-off "Customize MDM menu items…" line fixed. Browsers list shows 2 whole rows. |
| `d8f7b4a3` | Dialog title bars follow the theme's mode, and in Liquid Glass sit on the dialog's own background (`unix::dialog_title_bar`). Toolbar title area has a fixed width, so buttons stay put. Check-box corners 3.5 (they looked round). |
| `43098f71` | The Liquid Glass Mac layout. Toolbar: view title + count, icon buttons in glass capsules, a search field that opens Find. Sidebar: Library / Categories / Queues / Safety → Quarantine, with counts. List as a rounded glass card: two-line rows, 5 columns once (`mac_columns_set`). Capsule buttons with no underline. |
| `9de2eea1` | The app icon (glass mascot) and the add-on's icons. |
| `6f3d9629` | Browser add-on in the Liquid Glass look on macOS. |
| `e2a80ef6` | Standard DMG installer window (dmgbuild). Version 0.5.202. |
| `748d7682` | `upstream-releases.yml`: a weekly check that opens a PR for each new stable release of the original. |
| `97e582da` | `release.yml`: Run workflow on `mac-native` with "Publish a release" ticked publishes (and tags) the release. |

`theme::mac_layout()` is true when the theme's tree look is Sidebar (Liquid Glass). Every Mac
layout branch checks it, so the Classic look is untouched.

## Next steps (in order)

1. **The release build** of `mac-native`'s head (Actions → Release, Run workflow, "Publish a
   release" unticked), then install its DMG and check the audit's fixes on the installed app.
   If the `macos` job says "not acquired by Runner", it's GitHub's Mac capacity: rerun it.
2. **Pull requests (opened 2026-12-03)**: the winit fix, storytold/winit#61
   (`w50-glass-content-view`, rebased on storytold's `craft/0.30.13`; MDM still pins the
   older `mdm-glass-content-view` commit, the same change), and `mac-native` → `main`,
   MiteshYV/misterdownloadmanager#1 (screenshots on the `pr-shots` branch, `1/`).
3. **Publish 0.5.202** (Mitesh said yes, 2026-12-03, once the above is done): Run workflow on
   `mac-native` with "Publish a release" ticked.
4. **Left open**: `UI-AUDIT.md` G-05 (a unified toolbar needs an NSToolbar); the new texts
   ("System language") need `python tools/i18n/translate.py --all` (an OpenRouter key, none on
   this Mac); Quarantine with files held, the menu bar item's panel, and the video dialogs
   weren't audited.
5. **Optional, not chosen yet:**
   - Apple Developer ID signing and notarization (today macOS warns on first open);
   - the weekly upstream check needs Settings → Actions → "Allow GitHub Actions to create
     pull requests" to open PRs.

## Build, run and test on the Mac

```sh
git clone -b mac-native https://github.com/MiteshYV/misterdownloadmanager.git
cd misterdownloadmanager
cargo run -p mdm-app                      # the app, from source
cargo test -p mdm-app                     # app tests
cargo clippy -p mdm-app --all-targets -- -D warnings
cargo fmt --all
python3 tools/i18n/extract.py             # after adding or changing UI strings
bash tools/installer/build-macos.sh       # the .app and DMGs, as CI builds them
```

- To open a window straight away for a look, run the app, then from a second terminal run
  `<app> /show options:general` (or `options:connection`, `scheduler`, …). See `show_named`
  in `app.rs`.
- New UI strings need an `// i18n:` comment above them, and then `extract.py`.

## Release and signing

- Releases are signed with the fork's OpenPGP key
  `7B2A74E0B7A377F67349D271A4023FEB261D137D` (miteshyv@gmail.com). The public key is
  `crates/tools/keys/mdm-release.asc`. The secret key is only the repo secret
  `MDM_RELEASE_KEY`. Never print or type it.
- The update check and crash reports point at the fork: `crates/app/src/help.rs` and
  `crates/crash/src/github.rs`.
- `release.yml` is gated so that a fork release notifies no one upstream, and publishes no
  docker image and no pages.

## Gotchas met so far

- **The main window's glass and the winit fork.** The glass (`unix::glass_window`) is the
  window's content view and holds winit's view, as Apple documents. That needs winit to keep
  its own view instead of reading `contentView` back: MiteshYV/winit, branch
  `mdm-glass-content-view` (one commit on storytold's `a517b38`), pinned in Cargo.toml's
  `[patch]`. Before, the glass was slipped into the window's frame view, and a light window lost
  AppKit's `NSTitlebarContainerView`: the title at x=−10, 92 wide, under the window buttons
  (dark was fine, the system's mode didn't matter). Taking in a newer storytold winit means
  moving that commit onto it. The window's content reaches behind its see-through title bar
  (`with_fullsize_content_view`, `with_titlebar_shown(false)` in lib.rs), so the glass covers
  the whole window; the main window's layout starts under a title-bar-high band that moves the
  window when dragged and zooms or minimizes on a double-click, as the system's setting says
  (`drawn_caption` in app.rs, `unix::title_bar_height`). Don't give the window an opaque
  background colour: the glass shows it instead of the desktop (flat, no longer see-through).
- **Menus get no mouse moves by themselves.** AppKit sends them only to the key window, and a
  menu never is one: `unix::mac_menu` adds a tracking area (MouseMoved, ActiveAlways) to the
  menu's view, once per window. Without it no item lights under the pointer.
- **A window on glass with a see-through title bar needs a drag band.** egui's view under the
  bar takes the press: the main window (`app.rs` `drawn_caption`), every dialog
  (`dialogs::dialog_window`) and the progress window send `StartDrag` from the band.
- **Testing with the lab server:** a `.zip` from it is not a real archive and opens a
  "Damaged archive" alert, which the glass then shows blurred behind the main window (it looked
  like a leftover popup, audit G-01). Use other file names. A window-only capture
  (`screencapture -l`) of a glass window shows no blur; capture a screen region to judge glass.
- **No Linux or Windows compile check on this Mac** (no Zig, no Linux target): a change to a
  `cfg`-gated call only shows on GitHub's runners. A rename caught `unix::menu_window` (Linux)
  along with the Mac call once and broke the Linux build: rename by exact call, not by sed.
- **A local build needs CMake** (`brew install cmake`): BoringSSL (`btls-sys`) is built with
  it. GitHub's runners have it.
- **Screenshots on the Mac, by script.** `tools/lab/macos/lib.sh` has what it takes: a test
  copy of MDM with its own data folder (`mdm_settings`, `mdm_start`), the lab server
  (`target/debug/labserver`), windows opened with `/show`, `shoot <window id>`. The language
  is the settings' `"language"` (`de`, `ar` for right to left). Options stays open on Escape:
  switch its pages with `/show options:<page>` and shoot the same window.
- **One test fails on Mitesh's Mac** (most runs, not on GitHub's runners):
  `unix::host_copy_tests::the_helper_is_replaced_while_a_browser_runs_it`. macOS kills a copy of
  `/bin/sh` in a temporary folder (exit 137) and the test needs that copy to run. Not fixed.
- **Right to left:** `winui::r` and `winui::rect` give a rect on screen (mirrored); the
  `*_l` helpers (`fill_l`, `text_font`) take English coordinates and mirror them. Mirroring a
  screen rect again draws it on the wrong side: both RTL bugs above were that.

- **GitHub's macOS arm64 runners are often short.** The `macos` job then fails after 15 min
  with "not acquired". Wait for the Windows jobs to finish, then run
  `gh run rerun <id> --failed`. The macOS job takes about 45 min.
- **Install by hand.** A full-screen app on the main desktop stops automated Finder steps.
  Install from the DMG yourself: drag to Applications, Replace. The build isn't notarized, so
  on first open use System Settings → Privacy & Security → Open Anyway.
- **Icons.** Adding a new icon need breaks the icon-set tests. The Quarantine shield is drawn
  in code (`chrome::shield`).
- **zsh.** Don't paste command blocks with `#` comment lines into zsh; they error.
