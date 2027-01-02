# Privacy

Atlas Elite Crew is a small program that runs on your own computer. It has no account, no server of its own, no analytics and no crash reporting. **It does not send any information about you, your computer or your game to the author or to anyone else.**

## What it reads

- The journal and status files that Elite Dangerous writes while it runs. At launch it also looks through your older journals once, for the rings you scanned and the types of stations.
- On Windows, the game's own display settings, to know whether it runs in fullscreen.
- On Linux, your Steam library list, to find the game's journal folder.
- The list of running programs and the game's window, to know when the game runs and where to draw the panels.
- How much memory your graphics card has and how much of it is free, to suggest a voice model that fits and to show the free memory in the **Voice** and **Settings** tabs.

The panels and the voice can show and speak messages other players send you in the game. Those messages stay on your computer and are not saved by the app.

## What it stores on your computer

| What | On Windows | On Linux |
|---|---|---|
| Settings, positions, theme, your mining spots (`mining-spots.txt`), the place of the app's window, and the app's own error log (`errors.log`, up to 1 MB, with one earlier file) | `%APPDATA%\AtlasEliteCrew` | `~/.config/AtlasEliteCrew` |
| The voice models you download, and the voices you have used | `%LOCALAPPDATA%\AtlasEliteCrew` | `~/.local/share/AtlasEliteCrew` |

It keeps no other history of your game: only your mining spots, that is the planet, the place and the tons of each mineral you refined there in an SRV, so it can list them when you come back. To remove a spot, close the app and delete its line in `mining-spots.txt`. What the voice says is not saved. These folders stay when you remove the app; delete them by hand if you no longer want them.

## Internet connections

The app connects to the internet only when you click **Accept and download** for a voice model. It then downloads that model from Hugging Face (`huggingface.co`): 2.5 GB for Breeze, 66 MB for Phonon. Hugging Face sees your internet address, as with any download, and its own privacy policy covers that. If aiVoiceTools on the same computer already has the model, the app uses it and downloads nothing. The voice then runs on your own computer.

The links in the window (the project page, the donation page at PayPal, and the licenses of the voice models) open in your own browser, and only when you click them.

Atlas Elite Crew does not check for updates by itself.

## Contact

Questions or problems: https://github.com/ai4coo/AtlasEliteCrew/issues
