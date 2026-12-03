# Mac layout (Liquid Glass): UI audit

Opened 2026-12-03, at `adfbb995`. Every window and state of the Mac layout, light and dark, checked against how a Mac app looks and behaves. Each issue has an ID; a fix's commit names it, and its row's status changes here.

**How it was checked:** an MDM of its own (own data and download folders, the lab server), every window opened with `/show`, hover and pressed states made with the pointer in an active window and compared pixel by pixel, plus Mitesh's own screenshots of the running app. Screenshots: the audit run's `light/` and `dark/` folders (scratchpad, not in the repo).

**Severity:** **P1** broken or wrong (a user notices it at once), **P2** inconsistent with the rest of the Mac layout or with macOS, **P3** polish.

**Status:** open, fixed (commit), won't fix (reason).

## Interaction states

| ID | Sev | Where | Issue | Expected | Status |
|---|---|---|---|---|---|
| A-01 | P1 | Download list | No hover state on rows. Measured: pointer on a row changes no pixel. The Mac layout's rows draw a fill only when selected. | A soft rounded band under the pointer, as the sidebar's selection but lighter. | fixed |
| A-02 | P1 | Toolbar | No hover state on buttons. Measured: no pixel changes. | The capsule's button lights under the pointer and darkens while pressed. | fixed: the buttons had a hover; the first check pointed between the toolbar and the list. Measured again on a button: it lights |
| A-03 | P1 | Sidebar, search field | Hover drawn in `toolbar.hot.faint` (accent at 5 %), further faded on glass: 8 levels out of 255, invisible. | A visible band (about 10–12 % of the text colour, as macOS's sidebar). | fixed |
| A-04 | P1 | Menus, drop-down lists | No visible highlight on the item under the pointer. | The macOS menu highlight: the accent band, white text. | fixed: menus got no pointer moves (AppKit sends them only to the key window, which a menu never is): a tracking area on the menu's view, and the accent band with white text |
| A-05 | P2 | Dialog buttons | Hover and pressed states barely differ from rest on the capsule buttons. | macOS push buttons: a slight darkening when pressed. | fixed |

## Glass and surfaces

| ID | Sev | Where | Issue | Expected | Status |
|---|---|---|---|---|---|
| G-01 | P1 | Main window | A faint translucent rectangle stays over the list after menus or tooltips have closed (seen in light and dark). Likely a closed popup window that still draws its glass. | Nothing left once a popup closes. | won't fix: not a leftover. The glass shows a real window behind the main one, blurred: the lab server's fake zip opened a "Damaged archive" alert there |
| G-02 | P2 | Dialogs | Every dialog is an opaque panel; only the main window and the menus are glass. | Dialogs on a glass or system window background, as the main window. | fixed: the main window\'s glass behind every dialog and the progress window, their content under the see-through title bar, which moves them |
| G-03 | P2 | Main window, inactive, dark | Looks almost opaque when not the key window. | Check against macOS's own glass windows: may be the system's inactive look. | no change: AppKit's own glass, as every glass window's when it isn't the key window (NSGlassEffectView draws it, not MDM) |
| G-04 | P2 | Download list, dark | The progress bar's track is nearly invisible; only the filled dot shows. | A track with enough contrast in both modes. | fixed |
| G-05 | P3 | Main window | Title "Mister Download Manager 0.5.202" in the title bar, and "All Downloads" just under it: two titles. | Unified toolbar: the title hidden, the toolbar up in the title-bar band beside the window buttons. | open: needs an NSToolbar (unified style) so the window buttons sit centred in a taller band; left for a design pass |

## Modals and alerts

| ID | Sev | Where | Issue | Expected | Status |
|---|---|---|---|---|---|
| M-01 | P1 | Confirm deletion | A separate titled window with window buttons; "Yes / No" centred; the "Don't show this dialog again" box under the buttons. | A Mac alert or sheet on the main window: app icon, bold question, the explanation, the check box above the buttons, "Remove" (destructive) and "Cancel" at the right. | fixed: laid out as a macOS alert (icon, question, boxes, Cancel and Remove at the bottom right); still a window of its own, not a sheet |
| M-02 | P2 | Every dialog | Button order is Windows': OK then Cancel (Find, Columns, Speed Limiter, Torrent settings, Language, Batch, Options). | macOS: the default button rightmost, Cancel to its left. | fixed |
| M-03 | P2 | Add URL | OK and Cancel stacked at the right of the address. | Buttons at the bottom right. | fixed |
| M-04 | P2 | Tell a friend, Link grabber, Gallery | Mixed orders: the default first, or between other buttons. | One rule for every dialog (M-02). | fixed |
| M-05 | P2 | Helpers, Add to browser, Safari steps | A white header band with the old mascot: a style no other dialog has. | One header style for every dialog, or none. | fixed |

## Main window

| ID | Sev | Where | Issue | Expected | Status |
|---|---|---|---|---|---|
| W-01 | P1 | Preview pane | The original's pane: a flat panel with a "Preview" header and an "x", square, not a card. | A rounded card like the list, closed with the toolbar's toggle (no "x"), the same type and spacing as the list. | fixed |
| W-02 | P3 | Status bar | "6 downloads" at the bottom repeats the toolbar's count. | Only what the toolbar doesn't say (the speed). | fixed |
| W-03 | P3 | First start after the glass change | The window comes up 32 points shorter once (the saved size is the content's, which now takes the title bar in). | Correct the saved size once. | won't fix: once, on the first start after the change; the size saved then is right |

## Dialogs and lists

| ID | Sev | Where | Issue | Expected | Status |
|---|---|---|---|---|---|
| D-01 | P2 | About, Helpers, Add to browser, Safari steps | The original mascot, not the glass app icon. | The app icon. | fixed |
| D-02 | P2 | Columns, RSS, Language, Sounds, Remote | Windows list boxes: square frames, inset white wells, grid headers. | Rounded cards, as the main list. | fixed |
| D-03 | P2 | Progress window | The connection table's column headers are Windows'. | Headers as the main list's. | fixed |
| D-04 | P2 | Properties, progress | "This computer" shows an old picture of a computer. | A line icon from the theme's set (needs the icon-set tests updated). | fixed |
| D-05 | P2 | Language | "Windows' language (English)" on a Mac. | "The system's language" (the wording per system). | fixed: "System language" off Windows (its translations wait for tools/i18n/translate.py) |
| D-06 | P3 | Options → General | A stray "·" (a scroll bar's thumb) beside the browsers list. | No scroll bar when the list fits. | won't fix: not stray. The list holds more browsers than its two rows show; the dot is its scroll bar's thumb at rest |
| D-07 | P3 | Keyboard shortcuts | Windows keys listed on a Mac (F10, the Menu key). | The Mac's keys only. | fixed |
| D-08 | P3 | Add a theme file | ": :" in the message when no file is given. | No empty name in the message. | fixed |
| D-09 | P3 | Options pages | Content runs to the card's bottom edge (Proxy). | Padding at the bottom as at the top. | fixed |

## Not checked in this round

- Quarantine's views with files held (needs a held torrent), the menu bar item's panel, the drop target, Download File Info and Download complete windows, the video dialogs (they need a video page).
- VoiceOver itself, Intel Macs and macOS before 26.
