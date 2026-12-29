# Perch

A small island in the MacBook's notch. Closed, it shows what is running: the song, a timer, the next
event. Move the pointer onto it and it opens into pages.

![Dashboard](shots/dashboard.png)

| Page | What it holds |
| --- | --- |
| Dashboard | Six tiles: what is playing, a timer, screen time, today's events, the coming week, reminders. Drag a tile to move it. |
| Timer | Timers typed as `40`, `1:30`, `1h20m` or `3:30pm tea`, Pomodoro sessions, a stopwatch. |
| Today | Calendar events and Reminders. Typing "fri 5pm" into a new reminder sets its date. A double click on a row changes its name or date in place. |
| Music | Spotify or Apple Music: artwork, controls, the line being sung. |
| Shelf | Files dropped on the notch, and files that have just arrived on the Desktop, in Downloads or in Documents. Drag them out anywhere. Paste a file's name to find it. |
| Notes | Plain text notes. |
| Calculator | Arithmetic, units and currencies on one line. |
| System | Processor, memory, battery, storage, network. |
| Screen Time | Today's time per app, counted by Perch itself. |
| Mirror | The camera, for a quick look. |
| Claude | Claude Code sessions running on this Mac. The tab appears when Claude Code is installed. |

**Settings › Look** sets the island's background colour, its text colour and its type (sans serif or
serif). A colour is chosen in the system's palette or picked from anywhere on the screen with the pipette.

![Look](shots/look.png)

On a display without a notch Perch is a small tab at the top edge. Opening Perch again from Launchpad or
Spotlight brings the same pages up as a window.

## Install

1. Download `Perch-0.8.1.dmg` from [Releases](../../releases/latest), open it, drag Perch into Applications.
2. Open Perch. macOS holds it back the first time, because this copy is not notarized by Apple. Press
   Done, then go to **System Settings › Privacy & Security**, scroll down and press **Open Anyway**. Open
   Perch again. This is needed once.

   The same from Terminal: `xattr -dr com.apple.quarantine /Applications/Perch.app`
3. From then on Perch opens with the Mac by itself. **Settings › At login** switches that off.

Needs macOS 14 or later. Built for Apple silicon and Intel; the Intel build has not been run on an Intel Mac.

## Permissions

A moment after it first opens, Perch asks for the Desktop, Downloads and Documents folders (the Shelf).
The other pages ask when they are first used: Calendar and Reminders (Today), the camera (Mirror), control
of Music or Spotify (Music). Each can be refused; that page then stays empty.

## What leaves the Mac

Perch has no account of its own and no analytics, and nothing in it belongs to anyone else: every page
shows the calendars, reminders, music and files of the Mac it runs on. It contacts four services, each for
one thing:

- `lrclib.net`, and `music.163.com` when the first has no answer: the title and artist of the song playing,
  to fetch its timed lyrics. The word "lyrics" on the Music page switches this off.
- `open.er-api.com`: exchange rates for the Calculator.
- `api.spotify.com`: only after Spotify has been connected (below).

Notes, screen time and settings are files on the Mac, in `~/Library/Application Support/Perch`.

## Spotify's add button and top songs

Showing and controlling playback needs nothing. Two extras use Spotify's Web API: the add button (Liked
Songs) and the list of top songs under the Music page. Spotify gives API access per developer app, so each
person connects an app of their own Spotify account (Spotify requires Premium for this). Scroll down on
the Music page; the two steps are there:

1. Create an app at <https://developer.spotify.com/dashboard> with the redirect URI the page copies for you
   (`http://127.0.0.1:47811/callback`) and the Web API ticked.
2. Paste its client ID into the field and press Connect. Spotify asks for consent once in the browser.

The client ID and the sign-in stay on your Mac, in `~/Library/Application Support/Perch`.

## Updating and removing

A new version replaces the old one in Applications. To remove Perch: quit it from Settings, delete the app,
and if wanted `~/Library/Application Support/Perch` and `~/Library/Logs/Perch`.

## More pictures

![Closed, with a song and the next event](shots/closed.png)
![Today](shots/today.png)
![Music](shots/music.png)
![Shelf](shots/shelf.png)
![Connecting Spotify](shots/spotify.png)
