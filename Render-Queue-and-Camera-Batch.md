# Render Queue and Camera Batch

## Render Queue (`Queue` Tab)

Portal AI includes a full **Render Queue** in the right dock (**History | Layers | Presets | Queue**) plus a compact live **Queue Strip** on the left panel whenever jobs are running or paused.

### Queue While Rendering
You do **not** have to wait for a render to finish before starting the next one:
- While a job is running, `Generate AI` changes to **`+ Queue`**.
- Adjust your prompt, resolution, model, or provider and click **`+ Queue`** (or open **Batch...** / **Batch Cameras**) to append more jobs behind the active render.
- You can even **mix providers** (e.g. Gemini API, RunningHub, `gflow`) in the same queue — each job uses its own snapshotted prompt, image, model, and provider key.

### Queue Controls
- **Pause / Resume:** Pauses before starting the *next* queued job while letting the currently running job finish safely.
- **Skip:** Cancels **only** the active running job (aborting the active network/CLI call immediately) and advances to the next queued job.
- **Cancel All:** Stops the active job and cancels every waiting job in the queue.
- **Reorder (`▲` / `▼`):** Move pending queued jobs earlier or later on the fly.
- **Cancel / Remove:** Cancel a single queued job without stopping the rest of the batch.
- **Retry:** 1-click re-queue for any failed or cancelled job (keeps the 10 most recent retryable payloads in memory).
- **Double-Click Done Job:** Jumps straight to previewing that finished render (non-destructively even while other jobs are still running!).

---

## Batch Prompts (`Batch...`)

Queue multiple saved presets & mood variations on the current shot:
- Searchable preset list with icons and live model sync with the main UI.
- Pick resolution and variation count per preset, then queue them all at once.

---

## Multi-Camera Batch (`Batch...` in Source Capture)

Render multiple 3ds Max scene cameras in one automated run:
1. Click **Batch...** next to the **Cam** dropdown in **Source Capture**.
2. Check the 3ds Max cameras you want to render (click **Refresh** if you added new cameras).
3. Choose **Look-Lock** mode:
   - **Auto-lock from Camera #1 (recommended):** Renders Camera #1 first, then automatically attaches Camera #1's result as a style/lighting/material reference for Cameras #2..N while strictly preserving each camera's own 3D geometry and framing.
   - **Use selected History image(s) as Reference:** Pick one or more existing renders from History to lock the look across all cameras.
   - **No extra look lock:** Uses only your current References panel.
4. Click **Queue Camera Batch**:
   - Each camera automatically switches the active 3ds Max viewport camera, grabs a fresh capture, honors `Lock Alignment`, saves with the camera name in the filename (`<base>_<camera>_<timestamp>.<ext>`), and stores its own distinct Input in History.
