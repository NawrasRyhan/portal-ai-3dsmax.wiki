# Keyboard Shortcuts and Troubleshooting

## Keyboard Shortcuts

Click **`?`** in the top toolbar inside Portal AI to view shortcuts anytime.

| Shortcut | Action |
| --- | --- |
| `Mouse Wheel` | Zoom preview canvas in / out |
| `Middle-Drag` or `Space + Drag` | Pan preview canvas |
| `F` | Fit preview to window |
| `1` / `2` | Switch between **Input** and **Result** |
| `\` or `` ` `` | Hold/toggle quick before/after compare |
| `Ctrl + Z` / `Ctrl + Y` | Undo / Redo (Mask brush strokes or Edit Studio boxes) |
| `Ctrl + D` | Duplicate selected Edit Studio box |
| `H` | Toggle Edit Studio boxes visibility (`Show Boxes`) |
| `Delete` / `Backspace` | Delete selected Edit Studio box |
| `M` / `C` / `X` | Quick Edit Studio tools (Move / Recolor / Remove) |

---

## Troubleshooting

### UI looks too big or too small on another monitor / PC
- Open **⚙ Settings → General → UI Scale** and choose `Auto`, `50%`, `75%`, `100%`, `125%`, `150%`, `175%`, or `200%`, then click **Save Settings** — Portal AI automatically relaunches at the exact new scale.
- If a copied `portal_ai.ini` placed the window off-screen, Portal AI automatically clamps restored window geometry back onto your visible monitor. You can also reset all preferences by renaming `$userScripts\portal_ai.ini`.

### `gflow` or `agy` CLI not detected
- Ensure the CLI is installed and on your Windows `PATH` (`C:\Users\PC\.local\bin\gflow.exe` for `uv tool install gflow-cli`).
- Run `gflow auth login` (for Google Flow) or `agy` (for Antigravity CLI) once in a terminal, then restart 3ds Max if you just updated `PATH`.
- To update `gflow-cli` to the latest release (recommended `v0.118.0+` for fixed upscaling):
  ```powershell
  uv tool upgrade gflow-cli
  ```

### Updating manually without restarting 3ds Max
Simply drag and drop the latest `PortalAI_v*.mzp` onto the 3ds Max viewport, or use **⚙ Settings → General → Check Now → Download & Install**.

### Where are logs & History stored?
- **History log:** `<Your Output Folder>\PortalAI_history.txt`
- **Cached inputs & thumbnails:** `%LOCALAPPDATA%\PortalAI\cache\`
- **Config & encrypted keys:** `%LOCALAPPDATA%\Autodesk\3dsMax\<version> - 64bit\ENU\scripts\portal_ai.ini`
