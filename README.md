# Discord addon for Everything & Power Tools

Adds `d <name>` Discord search to the **Everything & Power Tools in the Start
Menu** (`start-everything`) search window by bardelyne, version 2.2.1. It
jumps to Discord servers and direct messages (DMs) with Discord's Quick
Switcher. Channels are not listed.

## Use

Type `d ` (d and a space) in the search window. `d` without a space does
nothing.

For the first grab (on a fresh install or after a clear), open Discord and
type `d ` (d and a space) in the normal Windows search window. This lets the
addon grab all the relevant data (servers and DMs) from Discord for the first
time. Later grabs run every grab interval.

| Input | What it does |
| --- | --- |
| `d ` | Shows matching favorites, recents, servers and DMs. |
| `d ma` | Narrows the list as you type (for example the server `minecraft` or the DM `maya`). |
| Up / Down | Moves the selection. Headings are skipped. |
| Tab | Puts the selected row into the search box (`d name`). |
| Enter | Jumps to the selected server or DM in Discord. |
| Ctrl+Enter | Adds the selected row to Favorites, or removes it from Favorites. |
| Esc | Clears the text; a second Esc closes the search window (base mod behavior). |
| Click | Jumps to the clicked row. |

Rows are grouped under `Favorites`, `Recents`, `Servers` and `Direct
Messages` headings. A heading shows only when its group has rows. The
`Search Discord for "..."` fallback row (`d <text>` with no match) stays last.
Headings are labels only: Up, Down, Tab, Enter and clicks skip them.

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

- **Servers** are read from Discord's own window with Windows UI Automation:
  the server rail, plus each collapsed folder (opened once in the background
  and closed again). Controls such as Discover, Read All, Favorites, Home,
  Shop, Nitro and Add a Server, unread badges and status text are skipped.
- **DMs** are read from Discord's Direct Messages view. When that view is not
  on screen, the addon opens it in the background, reads the DM rows, then
  clicks your previous server to go back. This only runs while Discord is not
  the foreground window and when the addon knows which server to return to.
- A server row jumps with `*name` in the Quick Switcher. A DM row uses
  `@name`. The addon checks that the Quick Switcher opened before it types.
- No Discord token, Discord API call, screen capture or screen reader is used.
  The addon reads Discord's UI Automation tree only.
- If Discord is closed and the saved server list is empty (and
  `discord-guilds.txt` has no servers), the scan starts Discord minimized to
  read the list, and minimizes it again when the scan ends. Discord that was
  already open on screen is left alone.
- The optional `discord-guilds.txt` file (one server name per line, from the
  planned official sign-in app) and the companion **Discord Quick Switcher
  from Start Search** mod can add server, DM and recent rows.
- Each row shows the Discord logo. Per-server and per-DM icons are not
  available: UI Automation gives no image data, and the addon takes no
  screenshots and uses no token.

## Settings

- **Grab interval (minutes)** (default 30): how often the scan reads servers
  and DMs from Discord again while you type `d `. The DM view switch uses the
  same interval. Between grabs the list comes from the saved cache, favorites
  and recents.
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
- **Clear recent destinations now**, **Clear favourites now**, **Clear saved
  servers and DMs now**, **Clear all history now**: check boxes that act as
  buttons. Tick one and save to clear once; an open list refreshes at once.
  Then untick it and save again so it can run the next time. While a box stays
  ticked, saving other settings does not clear again. If the mod loads again
  (for example after Explorer restarts), a box that is still ticked clears
  once more.
- Settings apply without a restart. If the search window is open on a `d `
  query, the list refreshes on the next timer tick.

## Storage

- `discordRecentTargets`: recent jumps (up to 20).
- `discordFavorites`: favorites (up to 32).
- `discordAutoDirectory`: saved servers and DMs from the window scan.

All are in Windhawk's per-mod local storage. Discord's own files, tokens and
databases are never read or written.
