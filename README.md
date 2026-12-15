# 2D VTuber 12-Layer PSD Spec & OBS Stage Kit

> **Launch Web Tool (No Install · Free Interactive Demos):** **[https://2dvtubermaker.com/?utm_source=github.com](https://2dvtubermaker.com/?utm_source=github.com)** — Turn 1 anime illustration or portrait into a 10–12 layer, occlusion-filled 120fps 2D VTuber model with local mic lip-sync, webcam face tracking, OBS green screen, offline `.HTML`, and layered `.PSD` export.

This open specification documents the **10–12 layer Z-order anatomy**, **occlusion inpainting checklist**, and **macOS/Windows OBS Studio chroma-key setup** used by modern browser-based 2D VTuber model makers and Live2D Cubism / Photoshop pipelines.

---

## Why This Spec Exists

Most creators trying to go from **1 static character image → working 2D VTuber avatar** hit three recurring bottlenecks:
1. **Missing hidden artwork (alpha holes)** when tilting the head or swaying bangs without proper occlusion inpainting behind hair and shoulders.
2. **Inconsistent PSD layer ordering** when moving separated PNG parts into Photoshop or Live2D Cubism.
3. **OBS Studio black-screen capture on macOS** when browsers enter native macOS fullscreen Spaces.

If you want to skip manual cutting and rigging altogether, try the browser studio directly (2 free interactive demos, no sign-in required):

👉 **Launch VtuSnap 2D VTuber Model Maker:** [https://2dvtubermaker.com/?utm_source=github.com](https://2dvtubermaker.com/?utm_source=github.com)  
👉 **Looking for the Nano Banana 3 Live2D workflow online?** [https://2dvtubermaker.com/nano-banana-3-live2d?utm_source=github.com](https://2dvtubermaker.com/nano-banana-3-live2d?utm_source=github.com)

---

## 1. Standard 10–12 Layer 2D VTuber PSD Anatomy (Bottom → Top)

All layers share identical full-canvas RGBA pixel coordinates (`1200×1600 px` at 1K or `2K HD`) so dropping them into Photoshop, Clip Studio Paint, or Live2D Cubism requires zero manual realignment.

| Z-Order | Layer ID | Layer Name | Default PSD Visibility | Occlusion / Motion Notes |
| :---: | :--- | :--- | :---: | :--- |
| 01 | `back_hair` | Back Hair | Visible | Occlusion-filled behind torso & neck; low-frequency spring sway |
| 02 | `body` | Body & Outfit | Visible | Bust-up torso/shoulders; subtle breathing & shoulder parallax |
| 03 | `head_base` | Featureless Head Base | Visible | Clean skin/chin/ears with eyes, brows, and mouth fully removed |
| 04 | `eye_whites` | Eye Whites & Lashes | Visible | Open sclera + upper/lower lash contour |
| 05 | `irises` | Dual Irises / Pupils | Visible | Bounded inside sclera coordinates for smooth cursor/webcam gaze |
| 06 | `eyes_closed` | Closed Eyes (Blink / Wink) | **Hidden** | Diff-cut smiling/closed lash arcs; toggled on blink or hotkey |
| 07 | `eyebrows` | Independent Eyebrows | Visible | Vertical offset & rotation for 7 expressions |
| 08 | `mouth_closed` | Closed Mouth | Visible | Neutral resting mouth line |
| 09 | `mouth_open` | Open Speaking Mouth | **Hidden** | Driven by local Web Audio mic amplitude or webcam jaw-open |
| 10 | `front_hair` | Front Hair & Bangs | Visible | Higher-frequency hair sway layered above brows & forehead |
| 11 | `extra_1` | AI-Detected Accessory 1 *(optional)* | Visible | e.g., cat-ear headphones, witch hat, kemonomimi ears, beret |
| 12 | `extra_2` | AI-Detected Accessory 2 *(optional)* | Visible | e.g., twin tails, front cheek braids, ribbon/scarf with spring physics |

---

## 2. Occlusion Inpainting Checklist (Before Rigging)

To avoid transparent gaps during 2.5D head turns (`yaw`, `pitch`, `roll`):
- **`head_base`** must reconstruct the forehead under bangs and clean skin under eyes/mouth (no ghost lashes or eyebrow artifacts).
- **`back_hair`** must extend smoothly behind the neck and shoulders so head rotation never reveals a hard cutout edge.
- **State layers (`eyes_closed`, `mouth_open`)** should be saved **hidden by default** in `.PSD` exports so the composite preview matches the neutral character immediately when opened in Photoshop or Cubism.

---

## 3. OBS Studio `#00FF00` Green Screen Guide (Avoiding macOS Black Screen)

When capturing a browser VTuber stage in OBS Studio:
1. Switch the stage backdrop to pure chroma green **`#00FF00`**.
2. Use **viewport-locked fullscreen** (e.g., pressing `F` inside VtuSnap instead of macOS's green window fullscreen button). Native macOS fullscreen moves the browser into a separate Mission Control Space, which frequently causes OBS Window Capture to freeze or turn black.
3. In OBS Studio:
   - Add **Window Capture** (macOS ScreenCaptureKit or Windows WGC) targeting the browser window.
   - Add **Filters → Effect Filters → Chroma Key**.
   - Key Color Type: **Green (`#00FF00`)**, Similarity ~`400`, Smoothness ~`80`, Key Color Spill Reduction ~`100`.
4. Press `ESC` anytime to exit clean stage fullscreen.

---

## 4. Browser Privacy & Deliverable Boundaries

- **100% Local Tracking:** Web Audio microphone lip-sync and MediaPipe webcam face tracking can run completely inside the desktop browser with zero audio/video uploaded to remote servers.
- **Deliverables:** Interactive 2.5D WebGL avatars, standalone offline `.HTML` viewers (`0.3–0.6 MB`), aligned transparent PNG `.ZIP` bundles, and standard layered `.PSD` artwork for Photoshop / Live2D Cubism.
- **Trademark Notice:** This specification and [VtuSnap](https://2dvtubermaker.com/?utm_source=github.com) are independent community/web resources and are **not affiliated with or endorsed by Live2D Inc.** Neither exports proprietary `.moc3` runtime files; use the standard layered `.PSD` if you need to finish a commercial `.moc3` rig inside Live2D Cubism.

---

## License

MIT — feel free to use the JSON layer spec and OBS checklist in your own VTuber tooling or tutorials.
