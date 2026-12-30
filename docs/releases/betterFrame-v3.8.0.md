betterFrame is a modified version of [frame-rust](https://github.com/aliumutidiz/frame-rust) 3.8.0, under the same GPL-3.0 licence.

## What is different

**Interface**
- One design system for every page: shared colours, spacing, six text sizes, and one look for each button, field, list, switch, slider and checkbox.
- What is selected is ice white, what acts or is switched on is your Windows accent colour.
- New name, and new colours for the icon.

**Fixes**
- Wallpaper cards, the favourite star and the update window work with the keyboard, and focus is always visible.
- Pause and mute show their state; the speaker icon is crossed when muted.
- The header no longer overlaps in long languages or when an update is offered.
- A paused song still counts as active for the music wallpaper.
- Importing a folder by dropping it shows the number of wallpapers added.
- Missing translations added in several languages.

## Download

- `frame-rust-v3.8.0-win64-setup.msi`: installer. It **replaces an installed frame-rust** and keeps its settings and wallpapers.
- `frame-rust-v3.8.0-win64-portable.zip`: no installation; unpack it and start `frame-rust.exe`.

The file names keep `frame-rust` because the updater looks for them. The files are not signed, so SmartScreen may ask before the first start; compare them with `SHA256SUMS.txt`. There are no Linux packages in this release.
