# Honor Editor

Pick Jason's and Lucia's criminal profile, GTA VI's honor system, and the mod holds it: **Professional, Hardened, Violent, Psycho, Irredeemable**, or the game's own. Killing no longer changes a profile you picked.

This is a [VISE](https://github.com/letilav0/VISE) Luau script for GTA VI **1.0.2.1**.

## Install

1. Install VISE: run `Install-VISE.cmd` from its runner bundle. It goes next to your runner's exe.
   Kelvaroq: add VISE for Kelvaroq as a script hook instead, and use the `scripts` folder beside the hook. Linux (VIctory-xmem, PengVIn): VISE's `Install-VISE.sh`, then `./install-linux.sh` from this archive copies the script.
2. Copy `scripts/honor_editor.luau` into the `scripts` folder next to that exe.
3. Start the game.

## Step by step

1. Start the game and load your save. Both characters start at **Game's own**, so the mod changes nothing yet.
2. Open **VISE Menu** with **Insert** (**F4** on older VISE installs), then go to **Extensions & Custom Menus › Honor Editor**.
3. Click **Jason: Game's own**. Each click moves to the next profile: Game's own → Professional → Hardened → Violent → Psycho → Irredeemable → Game's own. Stop on the one you want.
4. Do the same for **Lucia**.
5. Close the menu with the same key. The profiles change at once. **Show the profiles** lets you check them.
6. Save the game. The mod remembers your picks for the next start too.

**Game's own** means the mod leaves that character alone. **Hold the picked profiles** switches the mod off for both at once.

## Menu

Open **VISE Menu (Insert or F4) › Extensions & Custom Menus › Honor Editor**:

- **Hold the picked profiles**: on or off.
- **Jason: …** and **Lucia: …**: click to pick the next profile. The order is Game's own, Professional, Hardened, Violent, Psycho, Irredeemable. The mod remembers your picks.
- **Clear breaking points**: takes back both characters' breaking points once, Irredeemable included. Their scores stay.
- **Show the profiles**: shows both characters' score, level and breaking points. These also go to `vise.log`.

The settings at the top of the script set the starting picks. `test_tools = true` adds a page for checking which score shows which profile.

## Hide the pop-ups

The game still shows a small emoji on the right when you do something bad. It does not change a profile you picked: Honor Editor holds it.

To hide it, open this in the game: **Settings › UI › HUD Notifications › Criminal Profile › Off**.

## Uninstall

To uninstall, delete the file. Your saves keep the profile the mod last held.

By **noburu** (Fluxer: noburu#5904): https://github.com/noburuboer/gta6-honor-editor
