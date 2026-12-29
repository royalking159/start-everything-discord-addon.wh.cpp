# Discord addon for Everything & Power Tools

Adds `d <name>` Discord search to the **Everything & Power Tools in the Start
Menu** (`start-everything`) search window by bardelyne, version 2.2.1. It
jumps to Discord servers and direct messages (DMs) with Discord's Quick
Switcher. Channels are not listed.

## Use

Type `d ` (d and a space) in the search window. `d` without a space does
nothing. You can add a prefix in **Search prefix**. For example, set it to
`/` and type `/d minecraft`, or set it to `.` and type `.d minecraft`. Leave
it empty for `d minecraft`. Only the first eight characters of the prefix are
used; spaces are removed.

For the first grab (on a fresh install or after a clear), open Discord and
type `d ` in the search window. By default the scan is passive: it reads the
servers and DMs that Discord shows now. To read collapsed server folders,
turn on **Open server folders during scans**. To read DMs when the Direct
Messages view is closed, turn on **Open Direct Messages view during scans**.
Later grabs run every grab interval. These two options, and the options that
show a minimized Discord or start Discord, are off by default.

| Input | What it does |
| --- | --- |
| `d ` (or `<prefix>d `) | Shows matching favorites, recents, servers and DMs. |
| `d ma` | Narrows the list as you type (for example the server `minecraft` or the DM `maya`). |
| Up / Down | Moves the selection. Headings are skipped. |
| Tab | Puts the selected row into the search box (`<prefix>d name`). |
| Enter | Jumps to the selected server or DM in Discord. |
| Ctrl+Enter | Adds the selected row to Favorites, or removes it from Favorites. |
| Esc | Clears the text; a second Esc closes the search window (base mod behavior). |
| Click | Jumps to the clicked row. |

Rows are grouped under `Favorites`, `Recents`, `Servers` and `Direct
Messages` headings. A heading shows only when its group has rows. The
`Search Discord for "..."` fallback row (`d <text>` with no match) stays last
and opens that text in Discord's Quick Switcher. Headings are labels only: Up,
Down, Tab, Enter and clicks skip them.

## Favorites and recents

- Select a row and press **Ctrl+Enter** to pin it under `Favorites`. Press
  Ctrl+Enter again on the row (or its Favorites row) to unpin it. The footer
  hint shows the key. Favorites work for servers, DMs and saved raw queries,
  are saved in this PC's mod storage, and stay when Discord is closed.
- Every successful jump is saved under `Recents`, newest first. Use
  **Recent rows to show** to set how many recent rows appear (0 hides the
  group; up to 20 are saved).
- A favorite that is also a recent or a directory row is listed only under
  `Favorites`, whatever the heading order. In the default `Best match` row
  order, favorites keep their saved order and recents stay newest first;
  `A to Z` and `Z to A` sort the rows inside each group by name.

## Where the data comes from

- **Servers** are read from Discord's window with Windows UI Automation: the
  server rail that Discord shows now. Controls such as Discover, Read All,
  Favorites, Home, Shop, Nitro and Add a Server, unread badges and status text
  are skipped. With **Open server folders during scans** on (off by default),
  the addon also opens each collapsed folder once in the background, reads its
  servers, and closes it again. With the option off, a collapsed folder only
  gives the server names in its own label.
- **DMs** are read from Discord's Direct Messages view when that view is already
  open. With **Open Direct Messages view during scans** on (off by default),
  the addon opens that view in the background, reads the DM rows, then clicks
  your previous server to go back. The switch runs only while Discord is not
  the foreground window and when the addon knows which server to return to.
- A server row jumps with `*name` in the Quick Switcher. A DM row uses
  `@name`. The addon checks that the Quick Switcher opened before it types.
- No Discord token, Discord API call, screen capture or screen reader is used.
  The addon reads Discord's UI Automation tree only.
- With **Show minimized Discord during scans** on (off by default), a scan
  shows a minimized Discord without activation at the bottom of the window
  order, then minimizes it again when the scan ends. With **Start Discord when
  it is closed** on (off by default), the scan starts Discord minimized when
  Discord is closed and no servers are saved. With both off, a scan never
  shows, minimizes or starts Discord.
- Each row shows the Discord logo. The addon reads `app.ico`, or the Discord
  `.exe` icon, from Discord's install folder. Discord's message databases,
  tokens and other data files are never read. Per-server and per-DM icons are
  not available: UI Automation gives no image data, and the addon takes no
  screenshots.
- Discord's UI labels are read in English only. With another Discord language,
  DMs may be missed and control labels may be listed. A server whose name looks
  like a Discord control name (for example `Shop` or `Library`) can be hidden.
- The addon adds its list only while a Discord search is active. Other
  searches use the base mod's results as before.

## Settings

- **Search prefix** (default empty): text typed before `d `. Leave it empty
  for `d name`, or set `/` for `/d name` or `.` for `.d name`. Spaces are
  removed and only the first eight characters are used.
- **Grab interval (minutes)** (default 30): how often the scan reads servers
  and DMs from Discord again while you type `d `. The DM view switch uses the
  same interval. Between grabs the list comes from the saved cache, favorites
  and recents.
- **Open server folders during scans** (default off): lets the scan open each
  collapsed server folder and close it again to read its servers. When off, the
  scan reads only folders and servers that Discord shows now.
- **Open Direct Messages view during scans** (default off): lets the scan
  switch Discord to the Direct Messages view, read the DM rows and click your
  previous server to go back. When off, DMs are read only when that view is
  already open.
- **Show minimized Discord during scans** (default off): lets the scan show a
  minimized Discord without activation while it reads the window, then
  minimize it again.
- **Start Discord when it is closed** (default off): lets the scan start
  Discord minimized (at most once a minute) when Discord is closed and no
  servers are saved.
- **Search for**: `Servers and DMs` (default), `Servers only`, `DMs only`, or
  `Recents only`. `Recents only` shows only favorites and recents and stops
  the scan: servers and DMs are not fetched, and Discord is not started.
- **Recent rows to show** (default 5, 0 to 20): how many recent rows appear.
- **Row order**: `Best match` (default), `A to Z`, or `Z to A`, inside each
  group.
- **Heading order**: order of the four group headings, separated by commas or
  spaces. Use `favorites`, `recents`, `servers`, `dms` (or `direct
  messages`). Default: `favorites, recents, servers, dms`. A group you leave
  out goes last in the default order.
- **Clear recent destinations now**, **Clear Favorites now**, **Clear saved
  servers and DMs now**, **Clear all history now**: check boxes that act as
  buttons. Tick one and save to clear once; an open list refreshes at once.
  Then untick it and save again so it can run the next time. The addon saves
  that the clear ran, so a ticked box does not clear again after Explorer
  restarts or a mod update. Untick it and save to allow the next clear.
- Settings apply without a restart. If the search window is open on a `d `
  query, the list refreshes on the next timer tick.

## Storage

- `discordRecentCount` and `discordRecentItem0` ...: recent jumps (up to 20).
- `discordFavCount` and `discordFavItem0` ...: favorites (up to 32).
- `discordDirCount` and `discordDirItem0` ...: saved servers and DMs from the
  window scan (up to 1,000).
- The older keys `discordRecentTargets`, `discordFavorites` and
  `discordAutoDirectory` are read once and moved to the numbered keys.

All are in Windhawk's per-mod local storage. Discord's message databases,
tokens and other data files are never read or written. The Discord icon is
read from the installed Discord client's own icon file.
