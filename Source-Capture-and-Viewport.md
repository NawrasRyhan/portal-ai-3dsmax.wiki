# Source Capture and Viewport

Portal AI captures input images directly from **Chaos V-Ray**, **Chaos Corona**, the **3ds Max Viewport**, or any local image file / clipboard / drag-and-drop.

---

## Capture Sources

### 1. 3ds Max Viewport
Ideal for fast architectural clay/massing-to-photorealism without waiting for a raytraced render:
- **Clean Flat + Contours** *(recommended)*: Captures a clean unlit flat color pass + Object-ID contour pass and composites crisp 1px–2px architectural linework automatically.
  - Click the **⚙** button next to **Pass** to adjust **Contour Strength**, **Threshold**, **Contrast**, **Thickness (1px/2px)**, **Line Color**, **Viewport AO**, **Keep Splines**, and **Silhouettes Only** with **live preview**.
- **Clean Flat / Clay / Shaded / Wireframe** passes also available.
- **Safe Frame Crop:** Automatically crops to your 3ds Max Render Output aspect ratio (including Corona Camera resolution overrides) and trims yellow Safe Frame borders.
- **Sky BG Toggle:** Composites a clean sky gradient behind transparent/background pixels (or turns it off for solid backgrounds).

### 2. Chaos V-Ray (VFB2)
- Captures the live **V-Ray Frame Buffer** (tone-mapped Beauty, Diffuse/SourceColor, AO, WireColor, Alpha).
- **Setup Passes:** One-click button adds and enables `VRayDiffuseFilter`, `VRayExtraTex (AO)`, and `VRayWireColor` render elements for clean material/masking workflows.
- **Send to VFB:** Sends your AI Result directly into V-Ray VFB2 as a dedicated **`AI Result`** layer.

### 3. Chaos Corona
- Captures the live **Corona VFB** (tone-mapped Beauty, `CShading_Albedo`, `CTexmap (AO)`, `CMasking_WireColor`, Alpha).
- **Setup Passes:** Automatically configures the recommended Corona render elements.

### 4. Local Files, Paste & Drag-and-Drop
- Click **Load...** or **Paste** (clipboard), or **drag and drop any PNG/JPG/WEBP image directly onto the preview canvas**.

---

## Alignment & Resolution Controls

- **Lock Alignment (`Square Pad`):** Pads non-square captures into a `1:1` square before sending to the AI and uncrops back to exact pixel alignment after generation. Prevents subtle framing shifts on wide/vertical architectural shots.
- **Saved Output Size** (**⚙ Settings → General**):
  - **Full AI resolution (2K / 4K / 8K):** Saves the raw high-resolution AI output.
  - **Match 3ds Max grab size:** Resizes the saved output back to your exact 3ds Max viewport/VFB pixel dimensions for `1:1` compositing in Photoshop / Nuke / VFB.
