# Portal AI for Autodesk 3ds Max

**Portal AI** is a native PySide6 / PySide2 AI render enhancement, multi-object visual editing, batch camera, and non-destructive compositing studio built directly inside **Autodesk 3ds Max**.

It integrates seamlessly with **Chaos V-Ray**, **Chaos Corona**, and the **3ds Max Viewport** â€” supporting **Google Gemini API**, **RunningHub API**, **Antigravity CLI (`agy`)**, and **Google Flow (`gflow`)**.

---

## Key Capabilities

| Area | What You Can Do |
| --- | --- |
| **Multi-Provider AI** | Switch between Gemini API, RunningHub, Antigravity CLI (Pro quota), and Google Flow (`gflow`) with Nano Banana 3 (up to 8K), Nano Banana 2.1, and Nano Banana Pro. |
| **Clean Viewport & VFB Capture** | Capture V-Ray VFB, Corona VFB, or 3ds Max Viewport (`Clean Flat + Contours` with live contour controls, Safe Frame cropping, and Sky BG toggle). |
| **Nano Banana 3 Edit Studio** | One-click object segmentation (`Analyze`), multi-object group selection, Move/Resize/Flip/Rotate, and batched single-pass multi-edits (Remove, Recolor, Prompt, Cutout, Split Layers, Dense Maps). |
| **1:1 Cropped Masking & Layers** | Brush, Eraser, and WireColor object masks sent as tight `1:1` crops for crisp 4K detail, stacked as non-destructive layers with live feathering, opacity, and **layered PSD export**. |
| **Render Queue & Camera Batch** | Queue prompts, variations, and scene cameras while rendering â€” with Pause/Resume, Skip Current, Cancel All, Reorder, Retry, and **Look-Lock from Camera #1**. |
| **DPI-Aware Studio UI** | Collapsible/resizable 3-pane workspace with live **UI Scale** (`Auto` + `50%`â€“`200%`), multi-monitor clamping, and built-in **GitHub 1-click updates**. |

---

## Quick Start

1. **Install:** Download `PortalAI_v*.mzp` from [Releases](https://github.com/NawrasRyhan/portal-ai-3dsmax/releases) and drag-and-drop it into the 3ds Max viewport. See [[Installation and Updates|Installation-and-Updates]].
2. **Choose a Provider:** Select Gemini API, RunningHub, Antigravity CLI, or Google Flow in the top-left **Provider** section. See [[Providers and API Setup|Providers-and-API-Setup]].
3. **Grab & Generate:** Click **Grab** (from V-Ray, Corona, or Viewport), pick a preset or enter a prompt, and click **Generate AI**.
4. **Iterate:** Use **A|B**, **Ghost**, **Mask**, **Edit Studio**, **Layers**, and **History** to refine and composite your shot.

---

## Requirements

- **Autodesk 3ds Max:** 2022 â€“ 2026+ (Windows 64-bit, PySide6 / PySide2 built-in)
- **Renderers:** Optional â€” works standalone with the 3ds Max Viewport, or directly with Chaos V-Ray and Chaos Corona
- **AI Backend:** Any one of: Gemini API key, RunningHub API key, signed-in `agy` CLI, or signed-in `gflow` CLI
