# SeviDDE icon theme

A colorful icon theme for Linux desktops. It takes [Sevi](https://github.com/TaylanTatli/Sevi) as its base and adds icons from [deepin-icon-theme](https://github.com/linuxdeepin/deepin-icon-theme).

![Thirty icons of Deepin applications](preview/deepin.png)

It has more than 1500 application icons, 240 file types and folders in ten colors, each with a light and a dark version.

## Applications

![Thirty icons of well-known applications, such as Firefox, Telegram, Steam, GIMP, Blender and Visual Studio Code](preview/apps.png)

## Folders

The first folder is the default color. The others are the color variants of the installer: orange, red, pink, purple, blue, green, brown, grey and black.

![Folders in ten colors, and the special folders with their symbols](preview/folders.png)

## File types

![Twenty file types: PDF, documents, images, audio, video, archives and code](preview/files.png)

## Devices

![Twenty devices: computers, drives, printer, headphones and cameras](preview/devices.png)

## Panel and buttons

`SeviDDE` has dark symbols for light desktops, and `SeviDDE-dark` has white symbols for dark desktops.

![The same twenty symbols in dark on white, and in white on dark](preview/symbolic.png)

## Install

```bash
git clone https://github.com/lethc/SeviDDE.git
cd SeviDDE
./install.sh
```

This installs `SeviDDE` and `SeviDDE-dark` in `~/.local/share/icons`, and replaces any earlier copy of them. Then choose the theme in the settings of your desktop. On GNOME and other GTK desktops you can also use a command:

```bash
gsettings set org.gnome.desktop.interface icon-theme SeviDDE
```

For another folder color, add its name. This one installs `SeviDDE-blue` and `SeviDDE-blue-dark`:

```bash
./install.sh -blue
```

| Option | What it does |
|---|---|
| `-blue`, `-red`, `-pink`, `-purple`, `-green`, `-orange`, `-brown`, `-grey`, `-black` | Folder color |
| `-a` | Installs the default color and the nine variants |
| `-w` | White panel icons in the light version too |
| `-d FOLDER` | Installs in another folder, which must exist |
| `-n NAME` | Uses another name for the theme |
| `-h` | Shows the help |

## Uninstall

```bash
rm -r ~/.local/share/icons/SeviDDE ~/.local/share/icons/SeviDDE-dark
```

## Credits

- [Sevi](https://github.com/TaylanTatli/Sevi) by Taylan Tatli, which mixes Lüv by Uri Herrera and Reversal by yeyushengfan258
- [deepin-icon-theme](https://github.com/linuxdeepin/deepin-icon-theme) by Deepin

The theme is under the [CC BY-SA 4.0](LICENSE) license. The logos belong to their owners.
