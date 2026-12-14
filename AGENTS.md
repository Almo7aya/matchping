# AGENTS.md: working on MatchPing

This is the handover for an agent picking up MatchPing. Read it before changing anything.
- **What it does:** `README.md` explains what the overlay shows, how it measures, the anti-cheat stance, privacy and the command-line arguments. This file doesn't repeat it.
- **What's here:** how the work is done, the owner's rules, where the code lives, what's released, and what's open.
- **Machine details:** the owner's gaming PC, where the game is installed, local build outputs and test history are in **`AGENTS.local.md`**. It is git-ignored and never committed. If it's missing, ask the owner.

## The project in one paragraph

MatchPing is a small Windows tray app that shows your ping to the match server over THE FINALS (process `Discovery.exe`). It is one ~90 KB `.exe`: C# and WPF on the .NET Framework 4.8 that ships with Windows, no NuGet packages, no installer, no driver. It measures in three steps:
1. **Which server:** Windows' own network event tracing (ETW, the *Microsoft-Windows-Kernel-Network* provider) shows where the game sends its UDP. The top flow at 10+ packets a second is the match server. This needs administrator rights, so the app asks once with a UAC prompt.
2. **Once a second:** game servers don't answer pings, so one traceroute finds the last router on the way that does, and that router is pinged every second.
3. **The rest of the way:** while matchmaking, the game itself sends small UDP checks to port 7600 on candidate servers. ETW sees them leave and their answers return, so the game's own round trip is known. The gap between it and the router's ping is added to every ping.

There is one owner. The repo is **public** on GitHub (`Almo7aya/matchping`, `origin`, branch `main`), MIT licensed, and meant for THE FINALS community.

## Hard rules (the owner's)

1. **MatchPing has nothing to do with the owner's other network projects.**
   - It's a separate project: no code, names or mentions from them, and no assumptions about a special home network. It must work for an ordinary player on one internet line.
   - One leftover to clean up when `src/Settings.cs` is next touched: the comment "(or game WAN)" on `Details`.
2. **No outside measuring service.** GCPing-style endpoints, cloud databases and the like were tried and dropped on purpose (2026-11-06).
   - What MatchPing may send: pings and one traceroute toward the match server, and a weekly download of Google's and AWS's published address lists.
   - No telemetry and no accounts. If a feature needs anything more, ask the owner first.
3. **Never touch the game.** No injection, no reading its memory, no driver, no packets to the game's server.
   - It only finds the game by name in the process list and reads ETW. The README's anti-cheat section promises exactly this. A change that breaks that promise is off the table.
4. **Releases are public and automatic.** A push to `main` with a `VERSION` that has no tag yet publishes `v<VERSION>` with the `.exe` straight away.
   - Ask the owner before changing `VERSION` or pushing to `main`.
   - Pull requests and other branches only build.
5. **Don't advertise it yet.** Before MatchPing is announced anywhere, the owner wants to ask Embark about their anti-cheat. Posting about it, or contacting Embark, is the owner's call.
6. **Testing with the game is the owner's time.**
   - The game runs on the owner's own PC (see `AGENTS.local.md`). Never pop a window over it: use `--snapshot` to look at the overlay offscreen, not `--demo`.
   - While the game runs, build at low priority.
   - Measuring runs elevated, so the owner has to click the UAC prompt. An elevated MatchPing can't be stopped from a normal shell; the owner quits it from the tray.
   - Run test copies from `dist\run\` or a scratch folder, never `dist\MatchPing.exe` itself. A running copy there blocks the next build.
7. **The owner's internet is mobile data.** All background monitoring at home shares a small daily budget (about 40 MB a day).
   - MatchPing must cost almost nothing outside matches. Today it pings only during a match (about 0.4 MB an hour) and downloads the address lists weekly (about 3 MB). Keep it that way.
   - Estimate the cost of anything new that sends traffic.
8. **Public repo hygiene:** commits, docs and test output must not include IP addresses (the owner's, LAN, or match servers from tests), host names or personal labels.
   - Before every push, scan the diff and the new commit messages.
   - Keep the git identity as it is.
9. **Commits:**
   - Stage explicit paths, never `git add -A`. `dist/` is git-ignored and stays so.
   - Subject style, from `git log`: a plain sentence saying what changed. For example, "The way on to the server from the game's own checks, no outside service".
10. **Copy:** plain English, British spelling (colour, neighbour), no marketing tone. Say what happens. Match the README's voice, and keep its "not affiliated with Embark" line.

## Day-to-day workflow

From the repo root in PowerShell:

```powershell
.\build.ps1                                        # dist\MatchPing.exe; prints version, size and SHA-256
dist\MatchPing.exe --snapshot dist\states.png      # every overlay state drawn into a picture, no window
dist\MatchPing.exe --probe <server address> out.txt   # where it would ping for that server, and why (no admin)
```

- **The build:**
  - `build.ps1` finds `csc.dll` in the .NET SDK (`Roslyn\bincore`) and compiles against the Framework 4.8 assemblies in `%WINDIR%\Microsoft.NET\Framework64\v4.0.30319` with `/platform:x64`.
  - It compiles twice: the first `.exe` draws the icon (`--write-icon`), and the second embeds it.
  - `VERSION` is the only place the version lives. `build.ps1` writes it into `dist\obj\Version.cs` (the assembly attributes and `Build.Version`) and into `dist\obj\app.manifest`.
  - Builds are not reproducible: a local build's SHA-256 never matches the release's. Users check the release's own `.sha256`.
- **Checks:** there are no unit tests. CI checks that the `.exe`'s version matches `VERSION` and that `--snapshot` draws. Do the same locally, plus `--probe` when routing logic changes.
  - `docs/states.png` (the README picture) is a `--snapshot` output. Regenerate it when the overlay's look changes.
- **Arguments that need administrator rights and a real game** (they're for the owner to run, see hard rule 6):
  - `--etw-test <file> [--wait-match]` checks that ETW starts and decodes. With `--wait-match` it waits up to 30 minutes for a match and writes the server and region.
  - `--beacon-test <file>` (`src/Tests.cs`, not in the README) records the game's UDP from the menus until 150 s into a match, and pairs sends with answers. It is how the port-7600 checks were found, and that they stop during a match.
- **While MatchPing runs:**
  - `%LOCALAPPDATA%\MatchPing\status.txt` is rewritten every 5 s while the game runs, with the numbers and what is being pinged.
  - The tray's "Copy details" puts the same text on the clipboard.
- **Releasing:**
  1. Change `VERSION` (semver: `1.2.3`, or `1.2.3-beta.1` for a pre-release).
  2. Push to `main` (with the owner's OK).
  3. `.github/workflows/build.yml` (on `windows-latest`) builds and checks, then runs `gh release create v<VERSION>` with `MatchPing.exe`, `MatchPing.exe.sha256` and generated notes.
  4. Watch it with `gh run list -R Almo7aya/matchping`. A run takes about 3 minutes.

## Where things live

| File | What |
|---|---|
| `src/App.cs` | Entry point and arguments. Also: the single-instance mutex, self-elevation (`runas`, then `--elevated`), the tray menu, the Ctrl+Alt+P hotkey, and "Start with Windows" (a scheduled task when elevated, else the Run key). Also `status.txt`, `--etw-test`, `--probe`, `--snapshot` and the icon drawing. |
| `src/Etw.cs` | A real-time ETW session named `MatchPing` on Kernel-Network events 42/43 (UDPv4 send and receive), with hand-written x64 struct offsets. It counts packets per destination for the game's PIDs, and pairs the game's port-7600 checks with their answers into round trips. Event times are FILETIME (100 ns). |
| `src/Direct.cs` | The measuring source. Match server: the top flow at 10+ packets a second (another must lead for 3 s to take over; 20 s quiet ends the match). `Probe` traceroutes all 30 TTLs at once, twice, and picks the last public hop that answers (8 tries at most). `GameRtt` uses the checks from the last 10 minutes: to this server if any, else the best in the same region. `Calibrate`: game RTT minus the best of 5 hop pings, once per match. |
| `src/Model.cs` | `Sample`, `Reading`, `Level`, `ISource`, and `Stats.Fill`: median, jitter and loss over 60 s, and the colours (+25 ms, +50 ms, 300 ms, loss in the last 10 s). |
| `src/Regions.cs` | Google's and AWS's address lists (URLs in the file), cached in `%LOCALAPPDATA%\MatchPing\ranges.txt` and refreshed weekly. Region codes become place names here. |
| `src/Overlay.cs` | `OverlayView` (the face, also used by snapshots) and `OverlayWindow`: topmost, click-through (`WS_EX_TRANSPARENT`, `WS_EX_NOACTIVATE`), not in Alt+Tab, put back on top every 2 s, and a move mode. |
| `src/Settings.cs` | `%APPDATA%\MatchPing\settings.json`. Everything is in the tray menu except `game` (the process name, default `Discovery`), which only the file sets. |
| `src/Demo.cs` | `--demo` (made-up pings) and the fixed readings the snapshots draw. Never mixed with real measurements. |
| `src/Tests.cs` | `--beacon-test`. |
| `app.manifest` | `asInvoker` (the app elevates itself, so build, snapshot and probe never prompt), PerMonitorV2 DPI. |
| `build.ps1`, `VERSION`, `.github/workflows/build.yml` | Build and release. |

## Where it runs

- **Users' PCs:** Windows 10 or 11, 64-bit. The overlay shows over THE FINALS in windowed fullscreen and in fullscreen (DirectX 12 has no exclusive fullscreen).
- **Distribution:** GitHub Releases only. There is no server, no update check and no installer.
- **The owner's PC** is where it's built and tested with the real game (see `AGENTS.local.md`).

## Product decisions to respect

- **One plain `.exe` on the built-in .NET Framework.** No runtime to install, no packages, no packet-capture driver (ETW instead of Npcap). This is part of the anti-cheat and trust story.
- **What's shown:**
  - During matches only, unless "Also outside matches" is ticked.
  - One number (white, amber or red, or *lost*), a 60 s line, and the region, loss and jitter.
  - The details for the curious are in the tray menu and `--probe`.
- **Honest fallbacks:**
  - Nothing on the way answers pings: show the game's own pre-match round trip and say so.
  - Started mid-match (the game's checks were missed): show the router's ping and say "hop N only, not the whole way".
- **Errors never pop up over the game.** Unhandled dispatcher exceptions are swallowed.
- **Pings are small:** a 16-byte payload, once a second, only to the one router (or the server when it answers).

## Things learned the hard way

- **Nothing on Google's side answers pings.** Google Cloud game servers don't, and neither do the hops on Google's backbone. The last answering hop is usually where Google's (or Amazon's) network begins.
- **The game's checks:**
  - While matchmaking, the game sends bursts of five 17-byte UDP packets to port 7600 on candidate servers in every Google Cloud region, the match server among them.
  - It sends nothing like that during a match. So the offset is measured once per match, from checks made before it.
- **The match flow** is 30–60 packets a second to one address; menus send only odd packets.
- **Reverse DNS for Google Cloud addresses lists the octets backwards.** Keep that in mind when reading traceroutes or network tools that show host names.
- **The offset assumes one path.** If the game's UDP and the PC's pings take different routes (a VPN, a "game routing" tool, a multi-WAN router), the result mixes two paths. The README says so; a single-line player is the target.

## Current state (2026-12-14)

- `main` equals `origin/main` at `6654989` (2026-11-06), and the working tree is clean. Three commits in all.
- **Released:** `v0.1.0`, published 2026-11-06 by CI from `6654989`, with `MatchPing.exe` and `MatchPing.exe.sha256`. On 2026-12-14 the `.exe` showed 3 downloads.
- All three CI runs passed. The repo is public: 1 star, no issues, no pull requests.
- The `.exe` is not code-signed, so Windows SmartScreen may warn on first run. This hasn't been discussed with the owner.
- **What has been tested:** one live match on the owner's PC (2026-11-06), with a build from just before the release commit (that commit changed only versioning and the workflow). ETW found the match server and the game's checks, and the offset came out at a few ms.

### Open items

1. **ETW on more machines:**
   - Not yet tried: the released `v0.1.0` in a match, another PC or Windows build (Windows 10 especially), an AWS-hosted server, or the "said no to UAC" path.
   - `--etw-test <file> --wait-match` is the tool. It needs the owner (or a tester) to run it elevated and play a match.
   - No `--etw-test` output has been kept so far.
2. **Ask Embark about anti-cheat** before advertising (the owner's call, hard rule 5).
3. **Telling the community:** the build is public, but it hasn't been announced. The owner decides when and where.
4. **Small cleanup:** the "(or game WAN)" comment in `src/Settings.cs` (hard rule 1).

## When unsure

Ask the owner. They prefer a short question to a wrong guess on anything public (a release, the README, a post) or anything that needs the game or a UAC click. For everything else, act, then say plainly what was done and what wasn't.
