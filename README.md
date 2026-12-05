# Moomu Dark for OBS Studio

A dark theme for OBS Studio in Moomu's look: the neutral greys of the Moomu dashboard, hairline frames around each dock, soft grey highlights for what is selected, and one ember line under the field you are typing in.

![Moomu Dark in OBS Studio 33](screenshots/01-main-window.png)

It is a Style for OBS's built-in Yami theme, so every window and control OBS draws is covered, and OBS updates that change Yami carry through.

Built and tested on OBS Studio 33.0.3, the current release. Older versions have not been tested.

## What's in the folder

- `Moomu.ovt`: the theme.
- `Moomu/`: the checkbox and radio button images the theme uses. Keep this folder next to `Moomu.ovt`.
- `fonts/`: Stack Sans Text, Moomu's typeface (optional, see below), with its licence.
- `screenshots/`: how it looks.

## Install

1. Close OBS.
2. Open your OBS themes folder. Create the `themes` folder if it isn't there.
   - **Windows:** press Win+R, paste `%APPDATA%\obs-studio\themes`, press Enter.
   - **macOS:** in Finder, choose Go > Go to Folder and paste `~/Library/Application Support/obs-studio/themes`.
   - **Linux:** `~/.config/obs-studio/themes`
   - **Linux, Flatpak:** `~/.var/app/com.obsproject.Studio/config/obs-studio/themes`
3. Copy `Moomu.ovt` and the `Moomu` folder into it. The folder should then hold:

   ```
   themes/
     Moomu.ovt
     Moomu/
       checkbox_checked.svg
       ...
   ```

4. Start OBS and open **Settings > Appearance**.
5. Set **Theme** to **Yami** and **Style** to **Moomu**, then press **Apply**.

Coming from Sylva Dark (this theme's old name)? Delete `Sylva.ovt` and the `Sylva` folder from the themes folder, copy in the new files, and pick Style **Moomu**. OBS goes back to plain Yami until you do.

## The font (optional)

The theme asks for Stack Sans Text first. If it isn't installed, OBS uses Open Sans, which comes with OBS, so it looks right either way.

To use Stack Sans Text, install the three files in `fonts/`, then restart OBS:

- **Windows:** select the three `.ttf` files, right-click, choose **Install**.
- **macOS:** double-click each file and choose **Install Font**.
- **Linux:** copy them to `~/.local/share/fonts` and run `fc-cache -f`.

Stack Sans is free under the SIL Open Font License (`fonts/OFL.txt`).

## What it changes

- **Colours:** one dark background, with each dock framed by a thin line. Lists, menus, tabs and the scene and source lists show a soft grey pill for what is selected.
- **Buttons:** flat grey keys. A button that is switched on (Studio Mode, Virtual Camera, Replay Buffer) turns light with dark text.
- **Going live:** Start Streaming and Start Recording turn a deep red while active, so it is obvious when you are on air.
- **Fields:** a thin grey outline, and a 2px ember line along the bottom while you type. There is no glowing focus ring.
- **Kept as OBS has them:** audio meter colours, the mute and monitoring icons, and the warning and error colours, because they carry meaning.

Text meets WCAG AA contrast (4.5:1) on the backgrounds the theme sets, greyed-out text included.

## Switch back or remove

Set **Theme** back to **Yami** with Style **Default** in Settings > Appearance. To remove it, delete `Moomu.ovt` and the `Moomu` folder from the themes folder.

## Testing

Tested by building OBS Studio 33.0.3 from source on Linux and running it with the theme on a virtual display. Checked: the main window and every dock, menus and right-click menus, Studio Mode, the recording state, all Settings pages (including Advanced output tabs), source Properties, Filters, dropdowns, tooltips, the field focus line, and the fallback to Open Sans when Stack Sans isn't installed. OBS reported no stylesheet errors.

Not tested:

- Windows and macOS. The theme only uses OBS's own theme format, so it should look the same, but it hasn't been seen there.
- The live streaming state. It uses the same rule as recording, which was checked.
- Browser docks, projectors and Multiview.
- The test build used Qt 6.4. Official OBS 33 builds ship a newer Qt, which draws the same stylesheet.
