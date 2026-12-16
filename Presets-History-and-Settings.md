# Presets, History, and Settings

## Visual Presets & Atmosphere Mixer

Open the **Presets** tab in the right dock:
- **48+ Built-In ArchViz Presets** organized by category (**Lighting & Sky**, **Weather & Seasons**, **Add & Populate**, **Materials & Cleanup**, **Render & Styles**, **Custom**) with visual icons and instant search.
- **Append Mode:** Toggle to append clicked presets onto your existing prompt instead of replacing it.
- **Atmosphere Mixer:** Visual card-based builder to combine time of day, weather, lighting mood, camera style, and architectural details into a cohesive prompt.
- **Presets Manager:** Create, duplicate, edit, import/export, or restore default presets.

### AI Prompt Enhancer
- Click **✨ Enhance Prompt** to expand a short prompt into rich architectural photography direction — automatically taking your grabbed input image and attached **References** into account.
- Click **Undo** anytime to restore your original prompt text.

---

## Per-Folder History

Every generation is automatically logged into `<Output Folder>/PortalAI_history.txt` with its cached Input, Output, Layers, and Edit Studio boxes:
- **Unlimited Input Caching** by default (configurable in **⚙ Settings → Storage & Cost**).
- **Non-Destructive Preview While Busy:** Click any History thumbnail while a render or batch is running to inspect it without interrupting the queue; a **`✦ New #N ready`** pill lets you jump back to the latest result.
- **Compare Selected (A|B):** Select two History entries to compare them side-by-side with the interactive wipe slider.
- **Filter & Star:** Filter by prompt text, **★ Starred**, or **Layers**.
- **→ Ref / → Input:** Push any Result into **References** to lock its look across future shots, or back into **Input** for iterative refinement.

---

## Centralized Settings (`⚙` Top Toolbar)

Click the **⚙** icon in the top toolbar to configure preferences without cluttering the main workspace:

| Tab | Options |
| --- | --- |
| **General** | Auto-Grab before Generate (+ Viewport-only option), Auto-Grab on Camera switch, Confirm before discarding layers, Saved Output Size (`Full AI` vs `Match 3ds Max grab`), Default Model & Resolution, **UI Scale** (`Auto` / `50%` / `75%` / `100%` / `125%` / `150%` / `175%` / `200%` with instant live relaunch), **GitHub Update Checker** (`Check on startup`, `Check Now`, `GitHub Releases`). |
| **Notifications** | Live elapsed timer, subtle Windows completion sound, background taskbar flash, notify on every batch item vs batch end. |
| **Capture** | Quick access to live **Viewport Contour & Capture Settings**. |
| **Storage & Cost** | History input cache retention (`Keep all`, `30`, `100`, `250`), temp cache cleanup, toggle cost estimate label, reset Session or Lifetime spend trackers. |
