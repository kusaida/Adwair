<img src="./preview/logo.png" alt="Adwair" width="120" align="left" hspace="16">

<h1>Adwair</h1>

A refined icon theme blending the polished look of WhiteSur with the clean, native feel of Adwaita.

<br clear="left">

![Adwair Preview](preview/preview.png)

## Installation

### Automatic installation

Clone the repository and run the installer:

```bash
git clone --depth 1 https://github.com/kusaida/Adwair.git
cd Adwair
chmod +x install.sh
./install.sh
```

Two themes are installed:

```text
~/.local/share/icons/Adwair       # light app icons
~/.local/share/icons/Adwair-dark  # dark app icons, inherits Adwair
```

### Manual installation

Download the archive from the [Releases](https://github.com/kusaida/Adwair/releases) page, extract it and place the contents in `~/.local/share/icons`

### Selecting the theme

Select **Adwair** (or **Adwair-dark** for dark app icons) in **Refine** or **GNOME Tweaks**, or from the terminal:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Adwair'
gsettings set org.gnome.desktop.interface cursor-theme 'Adwair'
```

## Installation options

| Option | Description |
|:-------|:------------|
| `-c`, `--color [COLOR]` | Use a colored folder variant (default: `blue`); accepts a case-insensitive name or unambiguous prefix, e.g. `b`, `pu`, `s` |
| `-a`, `--apps` | Also install colored app icons, including the dark variants (requires `-c`) |
| `-n`, `--name NAME` | Theme name (default: `Adwair`); the dark variant is installed as `NAME-dark` |
| `-p`, `--path PATH` | Installation directory (default: `$HOME/.local/share/icons`) |
| `-f`, `--folder-icons` | Assign folder icons by name after install (requires `gio`) |
| `-r`, `--remove`, `-u`, `--uninstall` | Uninstall the theme and its dark variant |
| `-F`, `--folder-name` | Only with `-r`/`-u`: also reset the folder icons set by `-f` |
| `-d`, `--dry-run` | Preview what would be created, copied or removed without changing anything |
| `-h`, `--help` | Show help |

Available colors: `blue`, `green`, `orange`, `pink`, `purple`, `red`, `scheme`, `slate`, `teal`, `yellow`.

### Colored folders

```bash
./install.sh -c COLOR
```

![Adwair folder variants](preview/folders.png)

<details>
<summary>Following the active color scheme</summary> 

```bash
./install.sh -c scheme
```

Instead of a fixed color, folder icons use `<style id="current-color-scheme">` with
`.ColorScheme-Highlight` / `currentColor`, so applications that substitute the active
accent color recolor the folders automatically.
In applications that do not support `current-color-scheme` for full-color icons, a blue fallback (`#3a87e5`) is used. `-c scheme` cannot
be combined with `-a`.

</details>

### Colored app icons

```bash
./install.sh -c COLOR -a
```

This also installs the matching accent-colored icons for the dark app icon
theme (`Adwair-dark`), so the dark variant uses the same accent color.

![Adwair colored app icons](preview/apps-recolor-preview.png)

## Updating

To update an existing installation, pull the latest changes and run the installer again with the same options you used originally:

```bash
git pull
./install.sh -c COLOR -a
```

On update, files and symlinks that no longer exist in `src/` or `links/` are removed from the installed theme, and empty directories are cleaned up. This keeps the installed theme in sync with the repository, but it also means icons removed upstream will disappear locally.

To preview what an install, update or uninstall would do without modifying anything, add `-d` / `--dry-run`:

```bash
./install.sh -c COLOR -a -d
```

## Cursor theme

A modernized Adwaita cursor theme with HiDPI support. It is already included and installed with the icon theme, just select **Adwair** as the cursor theme in **Refine** or **GNOME Tweaks**, the same way as the icon theme.

![Adwair cursor preview](preview/preview_cursor.png)

<details>
<summary>Animated cursors</summary>

![Adwair animated cursors](preview/preview_cursor.gif)

</details>

## Custom folders

The `-f` / `--folder-icons` option assigns themed icons to your folders after installation, so you don't have to change them one by one.

For example:

- `github` → `folder-github`
- `games` → `folder-games`
- `projects` → `folder-projects`

```bash
# Teal folders with a custom theme name and run the folder generator
./install.sh -c t -n MyIcons -f
```

## Uninstall

```bash
./install.sh -r        # remove the theme and its -dark variant
./install.sh -r -F     # also reset the folder icons set by -f
./install.sh -r -d     # preview what would be removed
```

If you installed with a custom name or path, pass the same `-n` / `-p` values. Note that `-F` resets all non-standard `folder-*` icons, including ones you may have set by hand. `-d` / `--dry-run` only reports what would happen, so folder icons are left untouched.

## Adwair Design Notes

<details>
<summary>Icon design guidelines</summary>

All icons share one shape and shadow, while each app keeps its recognizable logo.

### Shape

The canvas is 64×64 px. The background is a 56×56 px rounded square at (4, 4) with a 13 px corner radius.

### Gradient

Use a straight vertical gradient with two stops: `offset="0"` is the bottom, `offset="1"` is the top.

Take a ready-made gradient from `Adwair/make/templates` if one fits.

### Custom colors

If no template fits, use the app's main color for the bottom.

For the top, shift the hue by 15–25° on the HSL color wheel toward the nearest light hue: yellow (60°), cyan (180°) or magenta (300°). For example, blue moves toward cyan (211° → 195°) and purple toward magenta (268° → 294°).

Make the top 10–15% lighter (HSL lightness) and keep it at least as saturated as the bottom. For grays, change only the lightness.

### Shadow

Place the shared Adwair PNG shadow under the background at `x="1.56"`, `y="2"`, sized 61×62 px. This shifts it 1 px down, so it shows about 2 px above, 2.5 px on the sides and 4 px below.

☐ ### Logo

Center the logo at (32, 32). Aim for about 44×44 px; anywhere from 32 to 48 px is fine. Keep its proportions.

It should contrast with the background: usually white on color or black, and dark or colored on white. If it goes past the background, clip it to the rounded square.

</details>

## Credits

Adwair is a derivative work based on and incorporating modified artwork from the following projects:

- [WhiteSur Icon Theme](https://github.com/vinceliuice/WhiteSur-icon-theme) by vinceliuice — GPL-3.0
- [Hatter](https://github.com/Mibea/Hatter) by Mibea — GPL-3.0
- [MoreWaita](https://github.com/somepaulo/MoreWaita) by somepaulo — GPL-3.0
- [Adwaita Icon Theme](https://gitlab.gnome.org/GNOME/adwaita-icon-theme) by the [GNOME Project](https://www.gnome.org) — LGPL-3.0
- [Herdr](https://github.com/herdrdev/herdr) logo (`herdr-app`) — Apache-2.0

## License

Adwair is licensed under the [GPL-3.0](LICENSE).
