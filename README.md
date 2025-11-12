# AEGIS Linux — Branding & Build Assets

This repository holds the AEGIS branding assets, theme overrides and build helpers used by Cubic.

## What is included
- assets/wallpapers/Aegis_wallpaper.png
- configs/ (dconf and gschema override files)
- cubic.conf (Cubic project config)
- scripts/ (optional helper scripts to re-apply)

## How to rebuild (for collaborators)
1. Install Ubuntu Desktop base ISO and Cubic.
2. Clone this repo.
3. Open Cubic, select the project folder (~/projects/aegis/cubic-projects/AEGIS).
4. Import the Ubuntu base ISO.
5. Copy or apply the files under `repo/`:
   - Copy `assets/` contents into their respective `/usr/share/...` locations inside Cubic's custom-root or edits.
   - Place config files in `/etc/dconf/db/local.d/` and compile schemas with `glib-compile-schemas`.
6. Build the ISO in Cubic.

