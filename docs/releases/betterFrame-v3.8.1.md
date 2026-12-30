betterFrame is a modified version of [frame-rust](https://github.com/aliumutidiz/frame-rust) 3.8.0, under the same GPL-3.0 licence.

## What is new since 3.8.0

**Layout**
- YouTube, Displays and Settings use the whole window. Settings has its categories in a list on the left.
- The map in Displays follows the shape of your arrangement.

**Motion**
- Pages, cards and dialogs open, move and close smoothly. If Windows is set to reduce motion, they do not.

**Scenes**
- Particles that follow other particles, or appear where one starts or ends, are drawn now. Before, those parts of a scene were missing (reported for the Pac-Man wallpaper in [frame-rust #365](https://github.com/aliumutidiz/frame-rust/issues/365); that wallpaper itself has not been tried).

## Download

**Windows**
- `frame-rust-v3.8.1-win64-setup.msi`: installer. It **replaces an installed frame-rust** and keeps its settings and wallpapers.
- `frame-rust-v3.8.1-win64-portable.zip`: no installation; unpack it and start `frame-rust.exe`.

The file names keep `frame-rust` because the updater looks for them. The files are not signed, so SmartScreen may ask before the first start; compare them with `SHA256SUMS.txt`.

**Linux**
- `.deb`, `.rpm`, Arch package and Flatpak. They are installed and removed in an automatic test, but nobody has used this version on a Linux desktop yet.
