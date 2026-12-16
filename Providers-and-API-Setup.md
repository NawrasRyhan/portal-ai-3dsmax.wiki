# Providers and API Setup

Portal AI supports **4 interchangeable AI providers** from the **Provider** dropdown in the top-left collapsible section. You can even mix jobs from different providers inside the same **Render Queue**.

---

## 1. Google Gemini API (Official)

Best for direct API access, **Nano Banana 3** (up to **8K**), **Edit Studio** (Segmentation, Split Layers, Cutout, Dense Maps), and **Chain Turn**.

- **Models:**
  - `Nano Banana 3` (`gemini-nano-banana-3`) — 1K / 2K / 4K / 8K, Thinking levels (`Minimal` / `Medium` / `High`), Background (`Auto` / `Opaque` / `Transparent`), full Edit Studio.
  - `Nano Banana 2.1` (`gemini-nano-banana-2.1`) — Fast, cost-effective 1K / 2K / 4K rendering.
  - `Nano Banana Pro` (`gemini-nano-banana-pro`) — High-detail 1K / 2K / 4K rendering.
- **Setup:**
  1. Get an API key from [Google AI Studio](https://aistudio.google.com/apikey).
  2. Select **Gemini API** in Provider, paste your key, and click **Save Key**.
  3. Keys are encrypted at rest on Windows using DPAPI (`CryptProtectData`).

---

## 2. RunningHub API

Uses RunningHub's Standard Model API (V2) with your RunningHub Enterprise/Shared API key.

- **Models:**
  - `Nano Banana 3 (RunningHub)` — Edit endpoint + dedicated **Upsample** (`2K` / `4K` / `8K`) endpoint.
  - `Nano Banana 2.1 Official (RunningHub)` — 1K / 2K / 4K with Thinking level.
  - `Nano Banana 2 Lite (RunningHub)` — Fast lightweight image-to-image.
- **Setup:**
  1. Select **RunningHub** in Provider.
  2. Paste your 32-character RunningHub API key and click **Save Key**.

---

## 3. Antigravity CLI (`agy`) — Google Pro Quota

Uses your signed-in Google Antigravity CLI quota with **no per-image API key required**.

- **Setup:**
  1. Ensure `agy` is installed and signed in on your machine (`agy` in terminal).
  2. Select **Antigravity CLI (Pro)** in Provider.
  3. Status turns green (`Antigravity CLI detected`) — ready to generate immediately.

---

## 4. Google Flow (`gflow`) — Flow Credits / Daily Quota

Uses the open-source [`gflow-cli`](https://github.com/ffroliva/gflow-cli) with your signed-in Google Flow account (**no Gemini API key needed**).

- **Models:**
  - `Nano Banana 3 (gflow)` (`gflow:nano3`)
  - `Nano Banana 2.1 (gflow)` (`gflow:nano2`)
  - `Nano Banana Pro (gflow)` (`gflow:nano-pro`)
  - `Nano Banana 2 Lite (gflow)` (`gflow:nano2-lite`)
- **Setup:**
  1. Install via `uv`: `uv tool install gflow-cli` (or upgrade with `uv tool upgrade gflow-cli`).
  2. Sign in once: `gflow auth login`.
  3. Select **Google Flow (gflow)** in Portal AI's Provider dropdown.
- **Upscaling:** Generate fast at 1K, then click **Upscale ▾ → 2K / 4K** in the bottom preview bar only on the shots you want to keep.
