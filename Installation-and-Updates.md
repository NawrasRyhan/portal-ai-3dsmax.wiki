# Installation and Updates

## Drag-and-Drop Installation (`.mzp`)

1. Download the latest `PortalAI_v*.mzp` from the [GitHub Releases](https://github.com/NawrasRyhan/portal-ai-3dsmax/releases) page.
2. Drag and drop the `.mzp` file directly onto any **Autodesk 3ds Max** viewport.
3. Portal AI automatically installs to:
   - Package files: `%LOCALAPPDATA%\Autodesk\3dsMax\<version> - 64bit\ENU\scripts\PortalAI\portal_ai\`
   - MacroScript: `%LOCALAPPDATA%\Autodesk\3dsMax\<version> - 64bit\ENU\usermacros\PortalAI-Open.mcr`
   - Settings file: `%LOCALAPPDATA%\Autodesk\3dsMax\<version> - 64bit\ENU\scripts\portal_ai.ini`
4. Portal AI launches automatically after installation.

### Adding a Toolbar Button
1. Go to **Customize → Customize User Interface → Toolbars**.
2. Set **Category** to **Portal AI**.
3. Drag **Portal AI** onto any toolbar.

---

## Updating Portal AI

### Option 1: Built-In 1-Click GitHub Updater (v1.4-beta2+)
Portal AI checks GitHub Releases automatically on startup (at most once every 12 hours — configurable in **⚙ Settings → General**).

- When a newer version is available, an **`↑ vX.Y`** pill appears in the top toolbar next to **⚙ Settings**.
- You can also check manually anytime via **⚙ Settings → General → Check Now** (or click **GitHub Releases** to open the releases page).
- In the Update dialog:
  - **Download & Install:** Downloads the `.mzp` strictly over HTTPS from `github.com/NawrasRyhan/portal-ai-3dsmax`, validates ZIP integrity, closes the current window, updates all files, and relaunches the new version automatically.
  - **Download `.mzp`:** Saves the `.mzp` to your `Downloads` folder and opens Explorer so you can drag-and-drop manually.
  - **View on GitHub:** Opens the exact release notes page in your browser.
  - **Skip Version:** Suppresses notifications for that release.

### Option 2: Manual Drag-and-Drop Update
Simply drag and drop a newer `PortalAI_v*.mzp` onto the 3ds Max viewport.

> **Settings are preserved:** Updating never overwrites `portal_ai.ini` — your API keys (DPAPI-protected), saved presets, output folders, and preferences remain intact.

---

## Uninstalling

Run `uninstall.ms` via **Scripting → Run Script...**, or manually delete:
- `$userScripts\PortalAI\`
- `$userMacros\PortalAI-Open.mcr`
- Optional: `$userScripts\portal_ai.ini` (if you want to wipe saved settings/keys)
