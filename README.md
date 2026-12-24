# SRLC · Skye's Rocket League Companion

See every player's rank right on the Rocket League scoreboard while you hold your scoreboard button (Tab, or L1 / LB on a controller): their best rank badge, division, the mode it's from, and their MMR. Plus your own rank, MMR and every match of your session.

### **[Download SRLC for Windows](https://github.com/OfficialSkyefy/srlc/releases/latest/download/SRLC-Setup.exe)**

Windows 10 or 11, Steam or Epic. Free.

![SRLC on the Rocket League scoreboard](docs/in-game.jpg)

## Install

1. **[Download SRLC-Setup.exe](https://github.com/OfficialSkyefy/srlc/releases/latest/download/SRLC-Setup.exe)** and open it.
2. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**. Windows shows this for apps without a paid certificate.
3. Click **Install**. No administrator needed. You get an **SRLC** shortcut on your Desktop and in the Start Menu.

<details><summary>Other ways to install</summary>

**Without the Windows warning:** press <kbd>Win</kbd>, type `powershell`, open **Windows PowerShell**, paste this and press Enter. You can read [install.ps1](install.ps1) first.

```powershell
irm https://raw.githubusercontent.com/OfficialSkyefy/srlc/main/install.ps1 | iex
```

**As a zip:** download **SkyesOverlay.zip** from the [latest release](https://github.com/OfficialSkyefy/srlc/releases/latest), right-click it → **Properties** → tick **Unblock** → **OK**, extract it, and open `Skyes Desktop Alpha.exe` (that's SRLC under its old name).

</details>

## Your first match

![SRLC's first screen](docs/first-run.png)

1. Your settings are already filled in. Click **Looks good**, or **Show me** to see a sample on your screen.
2. Open Rocket League. The first time, it may need one restart so SRLC can connect.
3. In Rocket League, set **Settings → Video → Display Mode** to **Borderless**.
4. Play a match and hold your scoreboard button.

SRLC shows this as a checklist and ticks things off as they happen.

## What you see in game

![Close-up: name, best rank badge, division, mode and MMR for every player](docs/close-up.png)

For every player, next to their scoreboard row:

- **Name** and **best rank badge**: their highest rank across ranked 1v1, 2v2 and 3v3
- **BEST**, the **division** (I–IV: the four bars fill left to right) and the **mode** that rank is from
- **Platform** (Steam, Epic, PlayStation, Xbox, Switch) and **MMR**, with the change from the last match

Ranks fill in a few seconds into the match. Ones SRLC has seen before show instantly.

## Make it yours

![The Overlay page](docs/editor.png)

On the **Overlay** page, pick which rank to show (best, this playlist or all-time best) and one of ten looks from the menus on top, and turn each part on or off under the board. Click or drag anything next to a name to move, resize or hide it, or drag a box around several parts to move them together. Changes save by themselves.

![Eight of the looks: Built in, Plates, Solid, Rank color, Outline, Fade, Rounded and Underline](docs/styles.png)

## Your session

![The Session page](docs/session.png)

The **Session** page shows your rank and MMR for every mode, today's record and MMR change, every match with its map and MMR change, and your past sessions. During a match it shows the live score and both teams' ranks.

- **Story**: your nights as a timeline, with your best night, longest night and win streaks.
- **Players**: your record with teammates and against opponents.
- **Stats**: your ranks now and your career bests, MMR over time, how you play, and when you win most.

Pick a theme (Glass, Broadcast, Neon, Minimal or Dashboard), a side or top menu, and one of five app icons under **Theme**.

## Updates

SRLC checks this page for a newer build when it starts and shows an **Update now** bar. One click downloads it, swaps the files and reopens it. Click the version badge in the top right to check again at any time. You can turn off the automatic check in **Settings → Updates**.

## Privacy

- Rank lookups (on by default) send players' account IDs or display names to Tracker.gg over HTTPS. The last results are kept in a small file on your PC. Turn them off in **Settings → Ranks**.
- Update checks contact GitHub.
- The Maps page loads its list and maps from modifyapp.com.
- Nothing else leaves your PC. SRLC reads the match info and log file Rocket League writes on your PC, and looks at the scoreboard on screen to line things up (that picture is never saved or sent). It never reads game memory.
- It changes two Rocket League settings files (`DefaultStatsAPI.ini` and `TAStatsAPI.ini`, backed up first) so the game shares its match info. If you load a custom map, it replaces Utopia Retro until you restore it.

## Uninstall

If you loaded a custom map, click **Restore original** on the Maps page first. Then go to Windows **Settings → Apps → Installed apps → SRLC → Uninstall**. It asks whether to delete your match history too.

Installed another way? Delete `%LOCALAPPDATA%\Programs\Skyes Overlay` (or the folder you extracted), `%LOCALAPPDATA%\SkyesDesktopAlpha` and the SRLC shortcuts. To undo the Rocket League settings, copy the `.bak` files next to the two settings files back over the originals.

## Problems?

SRLC writes a status report (no names or IDs) to `%LOCALAPPDATA%\SkyesDesktopAlpha\diagnostics.json`. Grab it while you're in a match holding your scoreboard button and send it along with a screenshot.

---

SRLC is a fan project and is not affiliated with or endorsed by Psyonix, Epic Games or Tracker.gg. Rocket League and its rank artwork belong to Psyonix.
