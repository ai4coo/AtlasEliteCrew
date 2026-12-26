# Atlas Elite Crew

Small panels and spoken calls for Elite Dangerous on Windows and Linux. The app reads the files the game writes while it runs and draws what you need on top of the game. The panels never take a click or a key press.

It is made for mining first, and also tells you about landing pads, shields, interdictions, scans, missions and other events of the game.

<p align="center"><img src="docs/img/panels.png" alt="Rock cards on the left, hotspots at the top, the cargo hold on the right and game events at the bottom, with example data" width="800"></p>

- [Install](#install)
- [The panels](#the-panels)
- [Spoken calls](#spoken-calls)
- [Settings](#settings)
- [Files and privacy](#files-and-privacy)
- [When something is wrong](#when-something-is-wrong)

## Install

Download the file for your system from the [Releases page](https://github.com/ai4coo/AtlasEliteCrew/releases).

| System | File |
|---|---|
| Windows 10 or 11, 64-bit | `AtlasEliteCrew-Setup-<version>-win-x64.zip` |
| Linux, 64-bit Intel or AMD | `atlaselitecrew_<version>_amd64.deb` |

This is a beta. There is no Mac version. `SHA256SUMS` on the same page lists the checksum of each file; [CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md) says how to check a download.

### Windows

Windows 10 or 11, 64-bit.

1. Unpack `AtlasEliteCrew-Setup-<version>-win-x64.zip` and open the `.msi` inside. The beta is not signed, so Windows may show "Unknown publisher": choose **More info**, then **Run anyway**.
2. Leave **Run after install?** on, and the app opens when setup ends.
3. In the game's graphics options, choose **Borderless** or **Windowed**. In exclusive fullscreen nothing can be drawn over the game, and the app tells you so.

To remove it, use Settings > Apps > Installed apps > Atlas Elite Crew > Uninstall.

### Linux

Ubuntu 22.04 or newer, or another 64-bit system that takes `.deb` packages, with the game running through Steam and Proton.

1. In the folder with the downloaded package, run `sudo apt install ./atlaselitecrew_<version>_amd64.deb`.
2. Open **Atlas Elite Crew** from the app menu, or run `atlaselitecrew`.
3. The game's own window has to be an X11 one, as Proton makes it unless told otherwise. That works on X11 desktops and on Wayland ones. If the game's launch options in Steam have `PROTON_ENABLE_WAYLAND=1`, remove it.

The app finds the game's journal in your Steam libraries. If you start the game another way, put its journal folder in the settings file.

To remove it, run `sudo apt remove atlaselitecrew`.

### After that

You can open the app before the game or in the middle of a trip. It never repeats what happened before it opened.

## The panels

They show while the game is on the screen, also while you use another program, such as a browser on a second monitor; a window that lies over the game covers them. They go away when the game is minimized or closed. **Keep panels while you use another app** under **Behavior** turns this off. **Ctrl+Shift+F10** hides them all and brings them back.

**Rocks and limpets** (left)

- Every prospected rock is a card with all its minerals and percentages, the newest on top. The list holds as many cards as the prospector controllers of your ship can fly limpets. Multi limpet controllers are not counted; without a prospector controller the list holds four. A new rock takes the place of the oldest.
- Each mineral has a switch under **Minerals to highlight**; at first the rarer ones are on, such as Alexandrite, Low Temperature Diamonds, Platinum and Void Opals. One that is on has a mark beside it. At or above its percentage, 10 to 30% at first, the whole row is lit.
- A rock with a core has a red frame and names the core.
- The game reports a depleted rock only when a prospector limpet hits it again. The app then says "Depleted" and the card goes away.
- Below the cards are the prospector and collector limpets in flight, and how many your ship can fly. The game doesn't report when a collector limpet ends, so that number is an estimate, shown with `~`.

**Cargo Hold** (right): your limpets, each refined mineral in tons, and how full the hold is. The limpets turn red when few are left. Below is the mining time, from the first rock you prospect until you enter supercruise or jump.

**Hotspots** (top): the hotspots of a ring when you map it, and again when you drop out of supercruise there. The panel stays for 60 seconds, or until you jump to another system.

**Events** (one line at the very bottom, in the middle): what just happened in the game, such as "Landing pad 9" or "Hull 79%", the newest on the left. Danger has a red frame. Each event stays for 60 seconds, and the line holds up to five, as many as fit in the width of the game's window. Choose the events under the **Overlay** tab.

### Move the panels

Click **Adjust panels** at the top of the app's window, drag a panel where you want it, and click **Done adjusting**. Each panel can also be placed by side and height under **Panels**, or put on the desktop instead of the game window. Two panels never share a place: one that would lie on another goes to the nearest free place, also when the other one grows.

## Spoken calls

The app says the hotspots of a ring, the minerals you switched on at or above their percentage, cores, and depleted rocks. It also says the game events you switch on, such as "Docking granted. Pad 9" or "Shields down". Every call has its own switch under the **Voice** tab.

The voice comes from a speech model that runs on your own computer, Breeze-TTS-2 by BreezeBlue. Every section of the **Voice** tab has a voice of its own, under its switches: pick **Female** or **Male** and a seed. Another seed is another voice. **Test** speaks a call of that section in its voice. The messages have their voice in the **Messages** tab. Changing between voices loads nothing again, so different voices take no longer than one.

- **Get the model:** read the license, then click **Accept and download**. The download is 2.5 GB. If aiVoiceTools has the same 4-bit file, the app uses that one and downloads nothing.
- **The model's license allows research and non-commercial use only**: the [BreezeBlue Research and Non-Commercial License Agreement](https://huggingface.co/BreezeBlue/Breeze-TTS-2/blob/main/LICENSE). It covers what the voice says too, so a monetized video or stream with this voice needs BreezeBlue's permission. The voice of Windows or Linux is not affected.
- **Every call is spoken live.** The model loads when the game starts, or when you test the voice, and leaves the graphics memory when the game closes.
- It needs a graphics card with Vulkan. Without one, without the model, and while the model loads, the voice of Windows speaks, or eSpeak NG on Linux.

### Game events

The **Voice** and **Overlay** tabs list the same 40 events, each tab with switches of its own, so an event can be spoken, shown, both or neither. A few are on at first; **Defaults** brings those back.

| Group | Events | On at first |
|---|---|---|
| Game and ship | Welcome, game mode, Cargo Hold, cargo scooped, cargo bought, cargo sold, partial refuel, repair | Welcome (voice); cargo bought and sold, partial refuel, repair (both) |
| Navigation | Destination, next star without fuel, jump started, arrived in a system, approaching a body, docking granted, docking refused, limpet reminder, fuel left, jump boost | Destination, arrived in a system, docking granted and docking refused (both), jump started and limpet reminder (voice) |
| Science and Exploration | Discovery scan, signals found, signals on a body, all bodies found, codex entry, material collected, new material, life form sampled | Discovery scan (overlay) |
| Combat | Under attack, shields, hull damage, interdicted, dropping into a threat, fighter destroyed, fighter ready | Hull damage and interdicted (both), under attack, shields and fighter destroyed (voice) |
| Missions and community goals | Missions at login, mission has a new destination, mission complete, mission failed, community goal, community goal joined, community goal reward | Mission complete (overlay) |

- The welcome comes once for each start of the game, when your ship has loaded: "Welcome, Deadly Rear Admiral Jameson. You are in Jameson Memorial at 21 18 UTC". It names your combat rank and the higher of your Federation and Empire ranks, or "Commander" without one. Away from a station it names the system.
- The limpet reminder comes as you dock. With a refinery: "You currently have 40 limpets in your cargo hold. Don't forget to purchase limpets before you undock from Jameson Memorial". With a limpet controller of any kind and no refinery: "Your ship has a limpet controller and 40 limpets in your cargo hold". Other ships get none.
- A destination is told two seconds after you select it, so going through a list stays silent. For another system it tells the distance and the jumps of the plotted route, and whether you can refuel at its star; for a place in the same system, its name. A body you scanned also tells its rings: "Destination, body 5. 2 rings, metal rich and icy". A station tells its type, such as "Destination, Jameson Memorial. Orbis station", when its signal was found in the system or you docked there before. The jumps along a route don't repeat it.
- The next star is told only when you can't refuel there, and not when the destination has just said so.
- Several refuels or repairs in a row become one call, with the total. The game names a repaired module only by a code word, so modules are counted.
- A drop into a threat tells its level. A place without a threat stays silent.
- A jump to another system shows the next star and whether it has fuel. Entering supercruise is only spoken.
- The arrival in a system tells its security. While you are pledged to a power it also tells what the ship shows above the fuel gauge: "You are allied here" in a system your power controls, "You are hostile here" in one another power controls. Without a pledge, or where no power is in control, it says neither.
- Signals and materials that come in a burst are gathered into one call.
- The Cargo Hold is told when it reaches empty, 20%, 40%, 60%, 80% or full, on the way up or down. The same level is told again only after the hold has moved a tenth of its size away from it. Empty is told every time, also when only limpets are left. While the Cargo Hold panel shows, it is left out of the line at the bottom.
- "Under attack" is said once for each attack, and only while your cockpit is not in combat mode; in combat mode it is only shown, when its **Overlay** switch is on. An attack counts as over after a minute in which the game reports no more of it.
- Two alarms have a sound of their own, each with a switch under **Combat** in the **Voice** tab, on at first: one when you are under attack, also only outside combat mode, and one when you are being interdicted, in any mode. Each plays its sound, then the spoken call, then the sound once more. When the call is switched off, the sound plays once. Nothing else is spoken in between.
- The interdiction alarm comes as soon as the game shows that you are being pulled out of supercruise, with "You are being interdicted". Who it was is told when the game writes it down.
- Danger is spoken before anything else that waits.

### Messages

The **Messages** tab lists every kind of message, each with a **Voice** and an **Overlay** switch. A message tells who it is from, then its text. The overlay shows it in the line at the bottom.

| From | Kinds | On at first |
|---|---|---|
| Players | Direct, team, friends, squadron, system chat, local chat, voice chat | Direct, team and friends (both) |
| The game | Stations, security ships, pirates, other ships, other messages | None |
| You | Messages you send | None |

When stations and ships send messages faster than the voice can speak, only the newest of each kind is spoken. Messages from players are all spoken.

## Settings

<p align="center"><img src="docs/img/settings.png" alt="The four tabs of the app's window: Settings, Voice, Overlay and Messages" width="1000"></p>

The app's window has four tabs. **Voice** holds the volume, what is said, and the voice of each section. **Overlay** holds the panels to show, how long each event stays, and which events are shown. **Messages** holds the kinds of messages to speak and show, and their voice. **Settings** holds the rest, in sections that open with a click on their title. The window opens where you left it, at the size you left it.

| Section of Settings | What is in it |
|---|---|
| Transparency | The opacity of all panels, of the dark backing alone, and of each panel |
| Size | The size of all panels together, and of each panel. 100% is the normal size |
| Minerals to highlight | Which minerals to mark and call out, and from what percentage |
| Panels | Show or hide each panel, and its place |
| Themes | Fade, outline around the text, and colors |
| Hotkey | The keys that hide and show the panels: click them and press the new ones, or have none |
| Behavior | When limpets turn red, how long hotspots stay, when to hide the panels, and what to do with the game window |
| Files | Opens the settings, positions and theme files |
| About | A link to the project, a donation code and link, the license, and the license of the voice model |

Hold a minus or plus to run through a number, or click the number and type it. A change takes effect at once. The journal folder, the commander to follow and every single color are in the text files that **Files** opens. The app reads the settings and positions again as soon as you save them; colors from the theme file show the next time you open the app.

## Files and privacy

Nothing about your game is stored or sent. The app only reads the game's journal folder and, on Windows, the game's own display settings, to know whether it runs in fullscreen. At launch it looks through your older journals once for the rings you scanned and the types of stations. It connects to the internet only when you click to download the voice model. The links under **About** open in your browser.

| What | On Windows | On Linux |
|---|---|---|
| Settings, positions, theme, the place of the app's window, and the app's own error log | `%APPDATA%\AtlasEliteCrew` | `~/.config/AtlasEliteCrew` |
| Voice model and the voices you have used | `%LOCALAPPDATA%\AtlasEliteCrew` | `~/.local/share/AtlasEliteCrew` |

Both stay when the app is removed. Delete them by hand if you no longer want them. [PRIVACY.md](PRIVACY.md) has the details.

## When something is wrong

| What you see | What to do |
|---|---|
| No panels over the game on Windows | Switch the game to **Borderless**. If they still stay behind it, turn on **Always on top** under **Behavior**. |
| No panels over the game on Linux | Remove `PROTON_ENABLE_WAYLAND=1` from the game's launch options in Steam. |
| Panels on black instead of see-through (Linux) | Turn on your desktop's compositor or desktop effects. |
| "Waiting for Elite Dangerous" while the game runs | Set the game program's name in the settings file. |
| The wrong commander, or an empty journal line | Set the journal folder or the commander in the settings file. |
| Text is hard to read near a star | Raise **Dark backing** under **Transparency**. |

The bottom of the window shows the version, build number and commit. Please give them when you [report a problem](https://github.com/ai4coo/AtlasEliteCrew/issues).

## License

MIT with the Commons Clause. See [LICENSE](LICENSE). Software by others is listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Elite Dangerous is a trademark of Frontier Developments plc. Atlas Elite Crew is not made or endorsed by Frontier Developments.
