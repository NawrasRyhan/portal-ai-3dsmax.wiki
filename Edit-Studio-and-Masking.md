# Edit Studio and Masking

Portal AI gives you two complementary ways to make surgical architectural edits: **Nano Banana 3 Edit Studio** (object-aware multi-edits in one generation) and **`1:1` Cropped Masking + Non-Destructive Layers**.

---

## Nano Banana 3 Edit Studio

Toggle **Edit** in the top canvas toolbar to reveal the Edit Studio bar.

### Selecting Objects
- **Analyze:** Sends the image for instance segmentation so you can hover and click any furniture piece, plant, wall, or fixture directly on the canvas.
- **Box:** Drag a selection box around any region (resizable handles on all corners/edges).
- **Multi-Object Group Select:** Select multiple objects or regions and move/transform them together.

### Queued Single-Pass Multi-Edits (Save Credits!)
Queue as many edits as you want on the same image — **all queued edits run in a single AI generation call**:
1. **Move / Transform:** Drag an object to a new destination; optionally **Flip H**, **Rotate**, or **Resize** the target box.
2. **+ Remove:** Marks the selected object/box for clean removal and background inpainting.
3. **+ Recolor:** Pick a target swatch color and queue a material/color change.
4. **+ Prompt:** Attach a custom per-box instruction (e.g. *"add oak coffee table with ceramic vase"*). Click any queued chip to view or edit that box's prompt inline!
5. Click **Generate Edits (N)** (or **Generate AI**) to apply all queued edits together.

### Additional Edit Studio Actions
- **Cutout:** Isolates the selected object onto a transparent PNG layer in the **Layers** tab.
- **Split Layers...:** Decomposes a render into aligned full-canvas layers (Background + foreground objects) directly into the **Layers** tab.
- **Maps ▾:** Generates camera-aligned **Depth**, **Surface Normals**, or **Segmentation** maps.
- **Show Boxes:** Toggle edit boxes on/off during **A|B** before/after comparison — edit boxes are also saved with **History** so you can restore and tweak them later!

---

## `1:1` Cropped Masking & Non-Destructive Layers

Toggle **Mask** in the top canvas toolbar for brush-based local inpainting:
- **Brush / Eraser** with adjustable size, **Undo (`Ctrl+Z`) / Redo (`Ctrl+Y`)**, and **WireColor Picker** (click any object color in a WireColor pass to generate an instant mask).
- **Crop Margin & Feather:** Portal AI automatically crops a tight `1:1` square around your mask so the AI spends its full resolution on just that detail, then blends it seamlessly back onto your full-resolution render.
- **Layers Tab (`Layers (N)`):**
  - Stack multiple masked edits, cutouts, or input layers non-destructively.
  - Adjust **Opacity**, **Feather**, **Offset**, visibility, **Edit Mask** live over the Result, and layer order (`▲` / `▼`).
  - Click **Export PSD...** to export Base Input + every Edit Layer with its alpha mask & opacity as a layered Photoshop (`.psd`) file.
