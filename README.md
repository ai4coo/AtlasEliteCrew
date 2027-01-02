# Atlas Elite Crew

Small panels and spoken calls for Elite Dangerous on Windows and Linux. The app reads the files the game writes while it runs and draws what you need on top of the game. The panels never take a click or a key press.

It is made for mining first, and also tells you about landing pads, shields, interdictions, scans, missions and other events of the game.

<p align="center"><img src="docs/img/panels.png" alt="Rock cards on the left, hotspots at the top, the cargo hold on the right and game events at the bottom, with example data" width="800"></p>

- [Install](#install)
- [The panels](#the-panels)
- [The app window](#the-app-window)
  - [Overlay tab](#overlay-tab)
  - [Voice tab](#voice-tab)
  - [Messages tab](#messages-tab)
  - [Settings tab](#settings-tab): [Transparency](#transparency), [Size](#size), [Minerals to highlight](#minerals-to-highlight), [Panels](#panels), [Themes](#themes), [Hotkey](#hotkey), [Behavior](#behavior), [Files](#files), [About](#about)
- [Game events](#game-events)
- [Files and privacy](#files-and-privacy)
- [When something is wrong](#when-something-is-wrong)

## Install

Download the file for your system from the [Releases page](https://github.com/ai4coo/AtlasEliteCrew/releases).

| System | File |
|---|---|
| Windows 10 or 11, 64-bit | `AtlasEliteCrew-Setup-<version>-win-x64.zip` |
| Linux, 64-bit Intel or AMD | `atlaselitecrew_<version>_amd64.deb` |

There is no Mac version. `SHA256SUMS` on the same page lists the checksum of each file; [CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md) says how to check a download.

### Windows

Windows 10 or 11, 64-bit.

1. Unpack `AtlasEliteCrew-Setup-<version>-win-x64.zip` and open the `.msi` inside. The installer is not signed, so Windows may show "Unknown publisher": choose **More info**, then **Run anyway**.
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

While you are on foot, nothing is shown. The panels come back when you board your ship or the SRV. The voice goes on.

**Rocks and limpets** (left)

- Every prospected rock is a card with all its minerals and percentages, the newest on top. The list holds as many cards as the prospector controllers of your ship can fly limpets. Multi limpet controllers are not counted; without a prospector controller the list holds four. A new rock takes the place of the oldest.
- Each mineral has a switch under **Minerals to highlight**; at first the rarer ones are on, such as Alexandrite, Low Temperature Diamonds, Platinum and Void Opals. One that is on has a mark beside it. At or above its percentage, 10 to 30% at first, the whole row is lit.
- A rock with a core has a red frame and names the core.
- The game reports a depleted rock only when a prospector limpet hits it again. The app then says "Depleted" and the card goes away.
- Below the cards are the prospector and collector limpets in flight, and how many your ship can fly. The game doesn't report when a collector limpet ends, so that number is an estimate, shown with `~`.

**Cargo Hold** (right): your limpets, each refined mineral in tons, and how full the hold is. The limpets turn red when few are left. Below is the mining time, from the first rock you prospect until you enter supercruise or jump, and your pace: the tons that came aboard in that time by the hour, limpets left out. It is worked out again with each ton. While you sit in an SRV, its cargo is listed under the ship's: each mineral in tons, and at the bottom **SRV HOLD**, how full it is: 22 / 72 for the Rhino, only the tons aboard for other SRVs, whose size the game does not tell.

**Hotspots** (top): the hotspots of a ring when you map it, and again when you drop out of supercruise there. The panel stays for 60 seconds, or until you jump to another system.

**Mining spots** (left): on or near a planet where you have mined in an SRV, this lists each spot with its latitude and longitude, its minerals and the tons you refined there. Above them is how many mining locations the planet has, once you have scanned or mapped it. The app counts a ton at the place your SRV is at when it is refined; tons within 5 km of each other belong to one spot. The game itself tells neither where the locations are nor what they hold, so the list knows only what you mined while the app was running.

**Events** (one line at the very bottom, in the middle): what just happened in the game, such as "Landing pad 9" or "Hull 79%", the newest on the left. Danger has a red frame. Each event stays for 60 seconds, and the line holds up to five, as many as fit in the width of the game's window. Choose the events under the **Overlay** tab.

### Move the panels

Click **Adjust panels** at the top of the app's window, drag a panel where you want it, and click **Done adjusting**. Each panel can also be placed by side and height under **Panels**, or put on the desktop instead of the game window. Two panels never share a place: one that would lie on another goes to the nearest free place, also when the other one grows.

<p align="center"><img src="docs/img/adjust-panels.png" alt="The four panels with a frame around each while they are being moved, filled with sample data" width="800"></p>

While you move them, the panels show sample data, so you see how large they get.

## The app window

The window has four tabs: **Overlay**, **Voice**, **Messages**, and **Settings**, the icon with two sliders at the right end. It opens where you left it, at the size you left it. A change takes effect at once. Hold a minus or plus to run through a number, or click the number and type it.

### Overlay tab

What the panels show.

<p align="center"><img src="docs/img/tab-overlay.png" alt="The Overlay tab: the events panel, the mining panels and the game events, each with a switch"></p>

| Section | What is in it |
|---|---|
| At the top | **Events panel** shows or hides the line at the bottom of the game. **Each event stays** sets for how long, 60 seconds at first |
| Mining | A switch each for the panels **Rocks and limpets**, **Cargo Hold**, **Hotspots of a ring** and **Mining spots of a planet** |
| Game events | **All on**, **All off** and **Defaults** for all the events below |
| Game and ship, Navigation, Science and Exploration, Combat, Missions and community goals | A switch for every event. [Game events](#game-events) lists them all |

### Voice tab

What the app says, and in which voice.

<p align="center"><img src="docs/img/tab-voice.png" alt="The Voice tab: spoken calls, volume, the two voice models and the mining calls"> <img src="docs/img/tab-voice-combat.png" alt="Further down in the Voice tab: the combat events, the two alarm sounds and the voice of that section"></p>

| Section | What is in it |
|---|---|
| At the top | **Spoken calls** turns the voice on or off, then the volume, the voice model and what it does now, and the graphics card with its free memory |
| Mining | The hotspots of a ring, minerals at or above their percentage, core rocks, depleted rocks |
| Game events | **All on**, **All off** and **Defaults** for all the events below |
| Game and ship, Navigation, Science and Exploration, Combat, Missions and community goals | A switch for every event, the same list as in the **Overlay** tab. **Combat** also has the two alarm sounds |

Mining and each group of events have a voice of their own, under their switches: pick **Female** or **Male** and a voice number. **Test** speaks a call of that section in its voice.

The voice comes from a speech model that runs on your own computer. There are two, and you pick one at the top of the **Voice** tab:

| | Breeze | Phonon |
|---|---|---|
| Runs on | The graphics card, with Vulkan | The processor, on two threads that let the game go first |
| First choice with | More than 12 GB of graphics memory | 12 GB or less, or no graphics card |
| Voices | Any number you like, each another voice | Two female and two male ones: 1 is American, 2 is British |
| Download | 2.5 GB | 66 MB |
| License | Research and non-commercial use only | Apache License 2.0 |

The first choice counts only until you pick a model yourself, and a Breeze voice you had before stays.

- **Get the model:** read the license, then click **Accept and download**. If aiVoiceTools has the same model, the app uses that one and downloads nothing. For Phonon it needs all four voices the app offers.
- **Breeze's license allows research and non-commercial use only**: the [BreezeBlue Research and Non-Commercial License Agreement](https://huggingface.co/BreezeBlue/Breeze-TTS-2/blob/main/LICENSE). It covers what the voice says too, so a monetized video or stream with this voice needs BreezeBlue's permission. Phonon 31M English by Gradium and its voices are under the [Apache License 2.0](https://huggingface.co/gradium/phonon-31m-en/blob/a924866d9e6e2ad91fc3c797d3ef28587f021026/LICENSE). The voice of Windows or Linux is not affected.
- **Every call is spoken live.** The model loads when the game starts, or when you test the voice, and leaves the memory when the game closes. When you pick the other model, the one before leaves it at once, so only one is ever loaded. Phonon begins to speak while the rest of the call is still being made.
- Without the model, without a graphics card for Breeze, and while the model loads, the voice of Windows speaks, or eSpeak NG on Linux.

### Messages tab

Every kind of message, each with a **Voice** and an **Overlay** switch. A message tells who it is from, then its text. The overlay shows it in the line at the bottom. All messages share one voice, picked at the top of the tab, where **All on**, **All off** and **Defaults** are too.

<p align="center"><img src="docs/img/tab-messages.png" alt="The Messages tab: every kind of message with a Voice and an Overlay switch"></p>

| From | Kinds | On at first |
|---|---|---|
| Players | Direct, team, friends, squadron, system chat, local chat, voice chat | Direct, team, friends, system chat and voice chat (both), local chat (overlay) |
| The game | Stations, security ships, pirates, other ships, other messages | None |
| You | Messages you send | None |

When stations and ships send messages faster than the voice can speak, only the newest of each kind is spoken. Messages from players are all spoken.

### Settings tab

The top tells what the app sees: the game's window, your commander and ship, the journal it reads, which voice speaks, and the graphics card with its free memory. That is the memory no program uses, the same count as in Task Manager. Problems and the offer to download the voice model show there too. When two games run, a button follows the other one. Below are nine sections that open with a click on their title.

<p align="center"><img src="docs/img/tab-settings.png" alt="The Settings tab with its nine sections closed"></p>

#### Transparency

**Overall opacity** sets how see-through all panels are, text included. **Dark backing** is only the dark plate behind the text: 60% at first and never under 40%, so that the text stays readable. Each panel can have an opacity of its own; **Overall** gives it the common one again.

<p align="center"><img src="docs/img/section-transparency.png" alt="The Transparency section: overall opacity, dark backing and the opacity of each panel"></p>

#### Size

The size of all panels together, and of each panel on top of that, from 50% to 300%. 100% is the normal size.

<p align="center"><img src="docs/img/section-size.png" alt="The Size section: one size for all panels and one for each"></p>

#### Minerals to highlight

A switch and a percentage for each mineral. One that is on has a mark on every rock. At or above its percentage its row is lit and the voice calls it out. The ones that are on stand at the top of the list. At first these are on:

| From | Minerals |
|---|---|
| 10% | Alexandrite, Bastnasite, Benitoite, Diamond, Iridium, Low Temperature Diamonds, Monazite, Musgravite, Void Opals |
| 20% | Grandidierite |
| 30% | Periclase Dunite, Platinum, Rhodplumsite, Ruby, Sapphire, Serendibite, Thortveitite |

<p align="center"><img src="docs/img/section-minerals.png" alt="The Minerals to highlight section: a switch and a percentage for each mineral, the ones that are on first"></p>

#### Panels

For each of the five panels: show or hide it, its side (left, center, right) and height (top, upper, center, bottom), and how far to move it from there. **Place on the desktop, not the game** keeps it at one place on the screen. **Reset position** puts one panel back, **Reset all positions** all of them. Dragging them with **Adjust panels** is often quicker.

<p align="center"><img src="docs/img/section-panels.png" alt="The Panels section: side, height and position of each panel"></p>

#### Themes

How long a panel takes to fade in, the dark outline around the text, which keeps it readable near a star, and the main and accent colors.

<p align="center"><img src="docs/img/section-themes.png" alt="The Themes section: fade, text outline, main color and accent color"></p>

#### Hotkey

The keys that hide and show all panels, **Ctrl+Shift+F10** at first. Click them and press the new ones together; Esc keeps the old ones. The app tells you when another program already has them. **No hotkey** turns it off.

<p align="center"><img src="docs/img/section-hotkey.png" alt="The Hotkey section: the keys that hide and show the panels"></p>

#### Behavior

- **Limpets turn red at** a number you choose, 10 at first. **Hotspots stay** for 60 seconds at first.
- **Hide the panels**: in maps, stations and the codex (on at first), in the system and surface scanners, in the cockpit's side panels, or while the pointer is over them.
- **Game window**: bring the game to the front when the app opens or when you minimize it, keep the panels always on top if they stay behind the game (Windows only), and keep them while you use another app (on at first).

<p align="center"><img src="docs/img/section-behavior.png" alt="The Behavior section: limpets, hotspots, when to hide the panels, and the game window"></p>

#### Files

Opens the settings, the positions and the theme as text files. The journal folder, the commander to follow, the game program's name and every single color are only there. The app reads the settings and positions again as soon as you save them; colors from the theme file show the next time you open the app.

<p align="center"><img src="docs/img/section-files.png" alt="The Files section: buttons for the settings, positions and theme files"></p>

#### About

A link to the project, a donation code and link, the license, and the credits and licenses of both voice models.

<p align="center"><img src="docs/img/section-about.png" alt="The About section: the project link, the donation code, the license and the voice models"></p>

## Game events

The **Overlay** and **Voice** tabs list the same 40 events, each tab with switches of its own, so an event can be shown, spoken, both or neither. "On" tells what is switched on at first.

### Game and ship

| Event | What it tells | Voice | Overlay |
|---|---|---|---|
| Welcome | Your ranks and name, where you are, the time | on |  |
| Game mode | Main game, Operation or CQC |  |  |
| Cargo Hold | Empty, 20, 40, 60, 80% and full |  |  |
| Cargo scooped | What it is, and whether it is stolen |  |  |
| Cargo bought | What, how many tons, and for how much | on | on |
| Cargo sold | What, how many tons, and for how much | on | on |
| Partial refuel | How many tons, and for how much | on | on |
| Repair | Hull, paint or modules, and for how much | on | on |

- The welcome comes once for each start of the game, when your ship has loaded: "Welcome, Deadly Rear Admiral Jameson. You are in Jameson Memorial at 21 18 Universal Time". It names your combat rank and the higher of your Federation and Empire ranks, or "Commander" without one. Away from a station it names the system.
- Several refuels or repairs in a row become one call, with the total. The game names a repaired module only by a code word, so modules are counted.
- The Cargo Hold is told when it reaches empty, 20%, 40%, 60%, 80% or full, on the way up or down. The same level is told again only after the hold has moved a tenth of its size away from it. Empty is told every time, also when only limpets are left. While the Cargo Hold panel shows, it is left out of the line at the bottom.

### Navigation

| Event | What it tells | Voice | Overlay |
|---|---|---|---|
| Destination | When you select one: how far, and its star | on | on |
| Next star without fuel | Only when you can't refuel there |  |  |
| Jump started | The next star. Supercruise is only spoken | on |  |
| Arrived in a system | Security, allied or hostile, if you are wanted | on | on |
| Approaching a body | With its gravity once scanned |  |  |
| Docking granted | The landing pad's number | on | on |
| Docking refused | With the reason | on | on |
| Limpet reminder | As you dock, with how many you have | on |  |
| Fuel left | Each time the small tank is refilled |  |  |
| Jump boost | From a neutron star or white dwarf |  |  |

- A destination is told two seconds after you select it, so going through a list stays silent. For another system it tells the distance and the jumps of the plotted route, and whether you can refuel at its star; for a place in the same system, its name. A body you scanned also tells its rings: "Destination, body 5. 2 rings, metal rich and icy". A station tells its type, such as "Destination, Jameson Memorial. Orbis station", when its signal was found in the system or you docked there before. The jumps along a route don't repeat it.
- The next star is told only when you can't refuel there, and not when the destination has just said so.
- A jump to another system tells the next star and whether it has fuel. Entering supercruise is only spoken.
- The arrival in a system tells its security. While you are pledged to a power it also tells what the ship shows above the fuel gauge: "You are allied here" in a system your power controls, "You are hostile here" in one another power controls. Without a pledge, or where no power is in control, it says neither.
- The spoken calls of one trip don't repeat themselves: a destination that was told with its name and star is only "your destination" as you jump there and arrive, and a stop on the way is named once. The overlay shows everything each time.
- The limpet reminder comes as you dock. With a refinery: "You currently have 40 limpets in your cargo hold. Don't forget to purchase limpets before you undock from Jameson Memorial". With a limpet controller of any kind and no refinery: "Your ship has a limpet controller and 40 limpets in your cargo hold". Other ships get none.

### Science and Exploration

| Event | What it tells | Voice | Overlay |
|---|---|---|---|
| Discovery scan | How many bodies, and how much is known |  | on |
| Signals found | Stations, carriers, emissions, in one call |  |  |
| Signals on a body | Biological, geological and others |  |  |
| All bodies found | The system is complete |  |  |
| Codex entry | What was scanned, and whether it is new |  |  |
| Material collected | What and how much |  |  |
| New material | Found for the first time |  |  |
| Life form sampled | Which sample of the three |  |  |

- Signals and materials that come in a burst are gathered into one call.

### Combat

| Event | What it tells | Voice | Overlay |
|---|---|---|---|
| Under attack | Your ship, fighter or SRV | on |  |
| Shields | When they go down or come back | on |  |
| Hull damage | At each 20 percent step | on | on |
| Interdicted | By whom | on | on |
| Dropping into a threat | The threat level, and what it is |  |  |
| Fighter destroyed | Your own, launched from the ship | on |  |
| Fighter ready | Rebuilt in the hangar |  |  |

- "Under attack" is said once for each attack. **Under attack in combat mode too**, a switch in the **Voice** tab that is on at first, decides whether the call and its alarm also come while your cockpit is in combat mode; switched off, an attack is then only shown, when its **Overlay** switch is on. An attack counts as over after a minute in which the game reports no more of it.
- Two alarms have a sound of their own, each with a switch under **Combat** in the **Voice** tab, on at first: one when you are under attack, and one when you are being interdicted. Each plays its sound, then the spoken call, then the sound once more. When the call is switched off, the sound plays once. Nothing else is spoken in between.
- The interdiction alarm comes as soon as the game shows that you are being pulled out of supercruise, with "You are being interdicted". Who it was is told when the game writes it down.
- A drop into a threat tells its level. A place without a threat stays silent.
- Danger is spoken before anything else that waits.

### Missions and community goals

| Event | What it tells | Voice | Overlay |
|---|---|---|---|
| Missions at login | Active, failed and finished ones |  |  |
| Mission has a new destination | Where to go now |  |  |
| Mission complete | With the reward |  | on |
| Mission failed | As soon as it fails |  |  |
| Community goal | When its tier or your share changes |  |  |
| Community goal joined | With its name |  |  |
| Community goal reward | How many credits |  |  |

## Files and privacy

Nothing about your game is sent, and only your mining spots are stored: the planet, the place, and the tons of each mineral, in `mining-spots.txt`. To remove a spot, close the app and delete its line there. The app only reads the game's journal folder and, on Windows, the game's own display settings, to know whether it runs in fullscreen. At launch it looks through your older journals once for the rings you scanned and the types of stations. It connects to the internet only when you click to download a voice model. The links under **About** open in your browser.

| What | On Windows | On Linux |
|---|---|---|
| Settings, positions, theme, mining spots, the place of the app's window, and the app's own error log | `%APPDATA%\AtlasEliteCrew` | `~/.config/AtlasEliteCrew` |
| Voice models and the voices you have used | `%LOCALAPPDATA%\AtlasEliteCrew` | `~/.local/share/AtlasEliteCrew` |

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
