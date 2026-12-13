<p align="center"><img src="assets/social-preview.png" alt="Honor Editor for GTA VI" width="100%"></p>

<h3 align="center">Choose who Jason and Lucia are.</h3>

<p align="center">A <a href="https://github.com/letilav0/VISE">VISE</a> mod for GTA VI's honor system, the <b>criminal profile</b>.<br>Pick each character's profile in the menu and the mod holds it. It works with every PC port runner VISE supports and comes with a one-click Easy Setup.</p>

<p align="center"><a href="https://github.com/noburuboer/gta6-honor-editor/releases/latest"><b>Download the latest release</b></a></p>

## What it does

- In the VISE menu you pick a profile for **Jason** and for **Lucia**: Professional, Hardened, Violent, Psycho, Irredeemable, or the game's own.
- The mod holds what you pick. Killing someone, or anything else the game counts, no longer changes it.
- **Clear breaking points** takes back an Irredeemable the game gave you.
- Your picks are remembered between game starts.

If you just want both characters to always be Professional, **[No Honor](https://github.com/noburuboer/gta6-no-honor)** does that with no setting up.

## The five profiles

<table align="center">
<tr>
<td align="center" width="20%"><img src="assets/faces/professional.png" width="80" alt=""><br><b>Professional</b><br><sub>score −10 to 4</sub></td>
<td align="center" width="20%"><img src="assets/faces/hardened.png" width="80" alt=""><br><b>Hardened</b><br><sub>score −40 to −11</sub></td>
<td align="center" width="20%"><img src="assets/faces/violent.png" width="80" alt=""><br><b>Violent</b><br><sub>score −70 to −41</sub></td>
<td align="center" width="20%"><img src="assets/faces/psycho.png" width="80" alt=""><br><b>Psycho</b><br><sub>score −100 to −71</sub></td>
<td align="center" width="20%"><img src="assets/faces/irredeemable.png" width="80" alt=""><br><b>Irredeemable</b><br><sub>3 breaking points</sub></td>
</tr>
</table>

In the game, a high score is good. Killing someone in front of witnesses lowers it, and the profile drops a step at −10, −40 and −70. The third breaking point makes the profile Irredeemable for good.

## Install

### Easy Setup (recommended)

1. Download `HonorEditor-…-EasySetup.zip` from the [latest release](https://github.com/noburuboer/gta6-honor-editor/releases/latest).
2. Extract it (right-click it, then **Extract All**).
3. Double-click **Install Honor Editor.cmd**.
4. Pick your runner when the setup asks, then start the game.

The setup:
- finds your runner (VODKA, Larp, GIMZZY, Darner, Foxhound, ReVIctory and the others) wherever your launcher keeps it;
- installs or updates [VISE](https://github.com/letilav0/VISE) from its official releases, after checking the download's SHA-256 against VISE's own list;
- puts the mod in place.

It needs no admin rights and changes nothing outside the runner's folder. **Uninstall Honor Editor.cmd** removes the mod again.

> If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. The setup is a plain-text PowerShell script (`setup.ps1`) that you can read first.

### By hand

1. Install VISE: download `VISE-Runner-Bundle-…-windows-x64.zip` from [its releases](https://github.com/letilav0/VISE/releases), extract it and run `Install-VISE.cmd`.
2. Copy `scripts/honor_editor.luau` from `HonorEditor-….zip` into the `scripts` folder next to your runner's exe.
3. Start the game.

## How to use it, step by step

1. **Start the game and load your save.** A notice shows what each character is set to. At first both are **Game's own**, which means the mod changes nothing yet.
2. **Press F4** to open the VISE menu. Go to **Extensions & Custom Menus**, then **Honor Editor**. You will see:
   ```
   Hold the picked profiles      [on]
   Jason: Game's own
   Lucia: Game's own
   Clear breaking points
   Show the profiles
   ```
3. **Click "Jason: Game's own".** Each click moves Jason to the next profile:
   ```
   Game's own → Professional → Hardened → Violent → Psycho → Irredeemable → Game's own …
   ```
   Keep clicking until it shows the profile you want, for example **Jason: Professional**. A notice confirms each change.
4. **Do the same for Lucia.**
5. **Close the menu with F4.** The new profiles are active at once. To check them, click **Show the profiles**.
6. **Save the game.** The mod also remembers your picks the next time you start the game.

**Good to know**
- **Game's own** means the mod leaves that character alone, and the game's normal honor system works for them.
- To turn the mod off for both characters at once, switch off **Hold the picked profiles**.
- If the game made a profile **Irredeemable**, click **Clear breaking points** or pick any other profile.

## FAQ

**Which launchers and builds does it work with?**
All runners VISE supports, with any launcher or with none. All you need is GTA VI **1.0.2.1** and VISE.

**Does it change my save?**
The game saves the profile the mod holds. If you uninstall the mod, your saves stay at that profile and the game takes over from there.

**What if No Honor is installed too?**
While Honor Editor holds profiles, No Honor waits. Keep only the one you want.

**Is it single-player only?**
Yes. It only touches your own story save.

## How it works

Each story character's criminal profile is made of two numbers in the game's player manager: a **score** from −100 to 4, and **breaking points** from 0 to 3. Many of the game's scripts lower the score. Honor Editor writes the picked values back on the next frame. It does not patch the game or its files.

| Profile | Score held | Breaking points |
| --- | --- | --- |
| Professional | 4 | 0 |
| Hardened | −25 | 0 |
| Violent | −55 | 0 |
| Psycho | −85 | 0 |
| Irredeemable | −100 | 3 |

| Native (rage.tools name) | Hash | Use |
| --- | --- | --- |
| `PLAYER::_GET_STORY_CHARACTER_TEMPERAMENT_VALUE` | `0xDBC5FD94E329B1B7` | reads the score |
| `PLAYER::_SET_STORY_CHARACTER_TEMPERAMENT_VALUE` | `0x4FA3A918D3A62600` | writes the score |
| `PLAYER::_GET_STORY_CHARACTER_TEMPERAMENT_CONDITION` | `0x8E7E5529D775CC9F` | reads the breaking points |
| `PLAYER::_SET_STORY_CHARACTER_TEMPERAMENT_CONDITION` | `0xB99BA0E3611EFFBB` | writes the breaking points |
| `PLAYER::_GET_STORY_CHARACTER_TEMPERAMENT_LEVEL` | `0x6FD083FFCF8D1155` | the game's profile level for a score |

The score bands were measured in the game with its own level function: level 7 is Professional, 5 Hardened, 4 Violent and 2 Psycho. Set `test_tools = true` at the top of the script to get a test page that steps through the scores. The character ids are `joaat("jason")` and `joaat("lucia")`.

To build: `src/honor.luau` is the script body, which it shares with No Honor, and `setup/` holds the Easy Setup. `python tools/build.py` writes `scripts/honor_editor.luau`, the release ZIPs and `SHA256SUMS.txt` to `dist/`. `--test` builds it with the test tools on.

## Credits

- **noburu**: the mod. Fluxer: `noburu#5904`. GitHub: [@noburuboer](https://github.com/noburuboer)
- [VISE](https://github.com/letilav0/VISE) by letilav0 and contributors: the script runtime, its menu and its installer
- [rage.tools GTA VI natives](https://github.com/ragetools/vi-natives): the research behind the natives
- [Save Garage](https://github.com/NotHGM/save-garage): the score scale

## License

MIT, see [LICENSE](LICENSE).

This repository holds no game files. It is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive. Grand Theft Auto VI and its logo are trademarks of Take-Two Interactive Software, Inc.
