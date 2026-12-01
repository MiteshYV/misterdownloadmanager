# Hand-off: the Mac fork, for a new session (VS Code)

This is where the Mac-native fork of Mister Download Manager stands. Written on 2026-12-01 at
the end of a Claude session on claude.ai. Read this file first, then `docs/mac-fork/README.md`.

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

1. **Install and check build run 46486685144.** It is green; its `macos` artifact (about
   106 MB) holds both DMGs. On the Mac, open Options (every page), Scheduler, Add URL, Find
   and Quarantine, in light and dark. Last check found: Options pages still use the
   original's tight inner layout; Scheduler's queue list is the old boxed list. Without an
   artifact, build locally (below).
2. **Fix what that check finds.** Likely candidates:
   - the inner spacing of the Options pages;
   - Scheduler's queue list as a sidebar;
   - other dialogs (Properties, download progress, Add batch) in the Mac layout.
3. **CHANGELOG.** The 0.5.202 section describes `43098f71` but not `d8f7b4a3` / `19a6c76e`.
   Add those.
4. **Publish 0.5.202, only when Mitesh says yes.** In Actions → Release, click Run workflow
   on `mac-native` and tick "Publish a release". From a Mac with his own git credentials,
   pushing the tag `v0.5.202` also works (the claude.ai session couldn't push tags).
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

- **GitHub's macOS arm64 runners are often short.** The `macos` job then fails after 15 min
  with "not acquired". Wait for the Windows jobs to finish, then run
  `gh run rerun <id> --failed`. The macOS job takes about 45 min.
- **Install by hand.** A full-screen app on the main desktop stops automated Finder steps.
  Install from the DMG yourself: drag to Applications, Replace. The build isn't notarized, so
  on first open use System Settings → Privacy & Security → Open Anyway.
- **Icons.** Adding a new icon need breaks the icon-set tests. The Quarantine shield is drawn
  in code (`chrome::shield`).
- **zsh.** Don't paste command blocks with `#` comment lines into zsh; they error.
