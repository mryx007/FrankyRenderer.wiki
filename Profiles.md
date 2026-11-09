[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Troubleshooting](https://github.com/mryx007/FrankyRenderer/wiki/Troubleshooting)

## Default settings and display selection

Default is the normal settings baseline for the chosen display. Select the display on the Profiles page; selecting it does not move the player to that screen. Rename changes its friendly name, not its physical identity.

With **Same Settings on All Displays** enabled, the selected display's baseline is copied to the other displays and subsequent baseline changes remain linked. Turn it off to edit displays separately again. Menu themes and language are preferences for the menu itself.

## Create a folder profile

1. Open Profiles and click **+**. Give the profile a descriptive name.
2. Add one or more folders. Their subfolders are included. If folder rules overlap, the closest matching folder rule wins; display restrictions can limit where a profile applies.
3. In the header next to Quality, select the profile you want to edit.
4. Change the settings that should differ from Default. Enable the relevant overrides; values without overrides continue to inherit Default.
5. Play a file from a matching folder and check **Profile** in Ctrl+J.

Files that do not match use Default. Choosing a profile to edit is distinct from which profile a playing file automatically matches. A profile without folder rules is not an automatic match for all files.

**Example:** Make an Anime profile for an anime folder, override the upscaler or shader chain, and leave HDR/output settings inherited. Films elsewhere keep Default. Add a display restriction if a costly shader should apply only on one screen.

## Editing and backups

A profile remembers its overrides, folder rules and applicable displays. When Default changes, inherited settings follow it. Check the profile selector before changing a setting so you edit the intended target.

Cancel restores profile settings, names, folders, display restrictions and profiles added or removed during that menu session. Accept changes with OK. External shader, LUT and ICC files are not embedded into a settings backup.

Profiles are stored as separate content-profile files under **%APPDATA%\FrankyRenderer\Profiles**. Keep them as well as an exported display-settings INI when backing up a setup. Do not assume that copying only FrankyRenderer.ax transfers your settings or folder rules.
