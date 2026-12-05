# Notification Center

An [Omarchy](https://omarchy.org) bar widget that keeps the notifications you
were sent. A bell in the bar, yellow in the theme's colours when something has
come in, and a panel of everything you were told, still there tomorrow.

Omarchy shows a notification once. This answers the question that comes ten
minutes later, in the middle of something else: *what did that say?*

<img src="preview.png" alt="The notification center open on the right of the screen, a column of cards under Today and Yesterday" width="720">

## This fork

[predmaxim](https://github.com/predmaxim)'s fork of
[jankeesvw/omarchy-notification-center](https://github.com/jankeesvw/omarchy-notification-center):

<img src="preview-fork.png" alt="The fork's centred notification center: a search field, cards grouped by day, unread dots" width="420">

- **Only important sources** (on by default). A notification's source is the
  app, or the site for a browser notification (the link the browser puts first
  in the body), or "Reminders" for a fired `omarchy reminder`. Only ticked
  sources are shown and counted as new; the archive still keeps everything.
  Ticked out of the box: messengers, mail, calendar, Jira, reminders
  (`Model.DEFAULT_IMPORTANT`). The gear in the panel lists every source seen.
- **A click or Enter is the toast's click.** My notifications service clone
  (`predmaxim.notifications`, built by a hook in my dotfiles) keeps a
  notification with its sender when the toast expires, as GNOME and KDE do (up
  to `Model.KEEP_ALIVE`, 100; the least recently shown close first). While it
  is held, a click here is the sender's own (its `default` action: mail opens
  the letter, Telegram the chat) through `omarchy-shell notifications
  invokeKey` (`notification-center click`), and the click closes it, as on the
  toast. The key must name the notification as last shown: a row for an older
  message the sender has replaced under the same id, or one from before a
  shell restart, is not the sender's any more. Without a held notification or
  without a `default` action (Datebook, Jira), the click goes to the sender: a
  site's web app (`omarchy-launch-or-focus-webapp`), Datebook/Jira's own
  panel, reminders (`omarchy reminder show`), a crash (`omarchy-agent-crash`
  with its PID, the only part of the toast's command the archive keeps), or
  the app's `.desktop` (the
  sender's `desktop-entry` first, then the one named like the app): its window
  by id or `StartupWMClass`, started if it has none (`notification-center
  open-app`). A sender that quit without closing its notifications leaves them
  held, and a click on one reaches nobody (the server does not watch who sent
  it). A site keeps its toast's rules: its web app opens, and only Telemost
  gets the site's own click (`Model.SITE_CLICK`): its web app starts at
  `/chat`, where the site's service worker finds the window and opens the chat
  itself. Removing a notification here, or Clear, closes it at the sender too
  (`dismissKey`, `dismissEverything`).
- **A toast clicked is read.** The clone runs `notification-center read
  <key>` on a click; the key goes to `read` in the store, and the panel and
  the bell no longer count it new, though the center was not opened. Keys are
  `<timestamp>-<id>` before Omarchy 4.5 and the service's own after it.
- **A panel under the bell** (like the stock Wi-Fi and audio panels), a search
  field that always holds the keyboard (Up/Down pick, Enter opens, Delete
  removes, Esc clears then closes; Up from the first notification reaches the
  header buttons, Left/Right between them, Enter presses one; on the settings
  page Up/Down walk the rows, Left/Right pick the position, Enter toggles, Esc
  goes back), and the Do Not Disturb button last in the
  header. Silenced, the bell is crossed out and red. DND is read from the
  notification service's state file (`notifications/quiet.json` since
  Omarchy 4.5, `notifications.json` before) and toggled with
  `omarchy-toggle-notification-silencing`: the shell does not hand its
  service to third-party plugins.
- **The bell is the widget's own button**, always shown (right side of the
  bar in my setup): yellow while something new and important has come in,
  crossed out and red while notifications are silenced (the fixed colours,
  `FixedColors.qml`), otherwise in the bar's colour. Click opens the center,
  right-click silences.
- **Where toasts appear**: a top corner, the top middle or a bottom corner,
  picked first thing in the gear, with a Test button beside it (`popupPosition`
  in the widget's `shell.json` entry). The
  toasts are drawn by the shell's notification service, so this only works
  with my clone of it, `predmaxim.notifications`, which a hook in my dotfiles
  builds and which reads the choice through `Model.popupPosition`. Since
  Omarchy 4.6 the cards vary in width: the clone lines the column and each
  card up on the chosen side, or in the middle, with `Model.alignedX`.
- **The sender's icon** when a notification brings none: the icon of the app's
  `.desktop`, found by name, id or window class (`Model.desktopIcon`), in the
  list and, through the same clone, on the toast; a site's, its web app's (the
  `.desktop` whose `Exec` opens that site), not the browser's. No `.desktop`,
  no icon.
- **Showing the screen silences notifications.** While the Hyprland portal
  shares a screen, window or area (Telemost, a browser), DND is on: the
  service watches PipeWire for the portal's `xdph-streaming-*` video streams
  and sets it through `omarchy-shell notifications setDnd`. When the share
  ends, DND goes off again, but only if the share turned it on: one already
  on stays on. A shell restart mid-share forgets that, and DND stays on.
- Text in the system language (`I18n.js`, Russian). Kept for 30 days; the
  badge, list height and keep-days settings are gone.
- Tests: `node test.js`, `./test-open-app.sh`, `./test-click.sh`, `./test-read.sh`, `./test-list.sh`, `./test-watch.sh`.

## Install

```bash
omarchy plugin add https://github.com/jankeesvw/omarchy-notification-center.git --enable
```

Needs `jq` and `inotifywait`, both of which Omarchy already has. Leave the bell
at the far right of the bar: the panel is pinned to the right edge of the
screen, so a bell in the middle is a bell whose panel opens somewhere else.

## What it does

Omarchy's notification service writes notifications to disk. Older builds keep
only the last ten per-notification files; newer builds keep up to a day and
100 closed notifications in `history.json`. This reads every history rewrite
and copies new entries, icon and all, into an archive kept for 30 days. On
newer builds a notification reaches the center as it arrives, from
`live.json` (the toasts on screen), so the bell lights while its toast is
still up; a sender replacing it on screen rewrites its entry. `history.json`
brings the ones that never had a toast (Do Not Disturb), and `quiet.json` is
only read, for Do Not Disturb. A browser's row is archived with its raw body, so the site link it opens
with still tells the site; a click goes to the sender by the service's own
key (`invokeKey`, my clone of the service keeps the notification alive past
its toast).

- One card per notification, newest first, under the day it arrived on.
- **A picture** when there was one. Cameras and screenshot tools hand their
  file to the notification's action rather than setting an image on it, so the
  path is read out of there and a scaled copy is kept.
- **Clicking a card** opens that picture, or focuses the app that sent the
  notification. It never runs the command the notification arrived with: that
  command is chosen by whoever sent the notification, so a stored one would be
  an attacker's command waiting for a click. Only an absolute path to an image
  is kept, and it is opened by argument rather than through a shell.
- **The × on a card**, or a right-click, removes one. **Clear** draws a line
  under everything you have seen: the panel empties, and what was in it ages
  out through the ordinary retention limits instead of being deleted on the
  spot. Nothing is destroyed by a click, so nothing has to be confirmed.
- **The bell in the header** is Do Not Disturb, the same switch as the bar's.
  Right-clicking the bell in the bar does it without opening anything.
- **The magnifier**, or `/`, searches everything kept. Escape leaves the
  search, Escape again closes the panel.
- **No grouping**, on purpose. Ten identical messages are ten cards, not one card with a ×10 on it. A stack hides when each one arrived, and the newest one on top hides whether an older one was urgent. If an app sends the same thing ten times, that is worth seeing as it is.

## Settings

| Setting | Default | |
| --- | --- | --- |
| Mark what you have not read | Dot | `Dot`, `Highlight`, `Count` or `None` on the bell. `Highlight` colours the bell itself instead of adding anything to it. |
| Keep notifications for | 30 days | Older than this is deleted, icon and all. |
| Keep at most | 1000 | A ceiling regardless of age. |
| Clicking a notification | Auto | Opens the picture, or focuses the app. Or neither. |
| Show the message text | on | Off leaves the sender and subject only. |
| Show pictures | on | Off stops keeping copies as well. |
| Panel width | 420 | In the shell's spacing units. |
| List height | 0 | 0 runs the list to the bottom of the screen. |

## Where things are kept

`~/.local/state/omarchy-notification-center/`, one line of JSON per
notification plus a copy of every icon and picture. The directory is `0700`
and the archive `0600`, and only files that are actually images are copied
into it.

Worth knowing for one reason: **that is every notification you have been sent**,
chat messages and two-factor codes included. It never leaves the machine, but
it is not something to sync or back up carelessly. `Keep notifications for` is
the setting that limits the damage, and one day is a perfectly reasonable
answer to it.

Removing the plugin leaves the archive alone, on purpose:

```bash
omarchy plugin remove jankeesvw.notification-center
rm -rf ~/.local/state/omarchy-notification-center
```

## The command line

`bin/notification-center` is the storage side, and how you search further back
than the panel loads:

```
list [LIMIT]       the archive as JSON, newest first
remove KEY         drop one, or clear for all of them
seed [N]           fill it with test traffic
backfill           give older entries the picture their action points at
```

`watch`, `sync`, `seen`, `read`, `unread` and `prune` are in there too; everything
prints JSON.

```bash
# everything Slack sent you last week, as text
notification-center list 2000 | jq -r '.[] | select(.app == "Slack") | "\(.summary): \(.body)"'
```

The panel opens over IPC, which is how you bind it to a key:

```bash
omarchy-shell jankeesvw.notification-center toggle
```


## Colours

Status colours (the silenced bell's red, the unread bell's yellow) are fixed rather than the theme's, whose red or
yellow can be any colour: `FixedColors.qml` reads them from
`~/.config/omarchy/predmaxim/palette.json` (`{"red": "#e5534b", ...}`) and
falls back to the theme's alert colour (and the theme's yellow) without that file.

## Tests

Run `node --test` from the plugin directory for the JavaScript unit tests and
the store's CLI tests. The CLI tests use synthetic notifications in scratch
directories and need `jq`; watcher tests also need `inotifywait` and `setpriv`.
Tests whose dependencies are missing are skipped.

## Licence

MIT.
