<p align="center">
  <img src="docs/assets/logo.png" width="112" height="112" alt="Veil logo" />
</p>

<h1 align="center">Veil</h1>

<p align="center">
  A lightweight, privacy-first screenshot and region screen recording tool for your macOS menu bar.
</p>

<p align="center">
  <a href="https://github.com/KrabsWong/veil-releases/releases/latest"><strong>Download Latest Release</strong></a>
</p>

## What is Veil

Veil is a native screenshot and region recording tool for macOS 26.0 and later that lives quietly in your menu bar without cluttering the Dock. Press a shortcut to freeze the screen instantly, capture any region or window, annotate or redact sensitive details with an anti-depix privacy mosaic and solid redaction, pin captures on screen, or switch into region screen recording with pre-recording GPU privacy blur masks.

<details open>
<summary><strong>Screenshots</strong></summary>

<br />

<p><strong>Pixel Magnifier &amp; Color Sampling</strong><br />
<sub>Precision region capture with the pixel magnifier loupe — press <code>C</code> to copy the sampled HEX color.</sub></p>
<p><img width="640" alt="Region selection with the pixel-precision magnifier loupe and live HEX color sampling" src="https://github.com/user-attachments/assets/9d36d31d-540e-4c31-8373-77c68d2d9232" /></p>

<br />

<p><strong>Floating Liquid Glass Toolbar</strong><br />
<sub>Annotation, privacy mosaic, pin, save, and copy actions inside the floating Liquid Glass toolbar.</sub></p>
<p><img width="640" alt="Selected capture region with the floating Liquid Glass annotation toolbar" src="https://github.com/user-attachments/assets/e81ed095-a161-4a46-86c8-8311508c8124" /></p>

</details>

<details>
<summary><strong>Demo Video</strong></summary>

https://github.com/user-attachments/assets/f676a192-f3cc-479b-8bd4-97a68a8d3ecf

</details>

## Key Features

- **Instant Multi-Display Freeze Capture** — Freeze all connected displays simultaneously (or only the current display via Preferences), drag to select a region on any screen, and adjust edges or corners with pixel precision.
- **Pixel Magnifier & HEX Color Sampling** — A live pixel-grid magnifier loupe tracks your pointer during selection so you can align to exact pixel edges and press `C` to copy the center pixel's `#RRGGBB` HEX color directly to the clipboard.
- **App Window Snap** — Press `w` (customizable in Preferences → Toolbar & Shortcuts) to smoothly glide between visible app windows and menu bar popovers with a spring-animated highlight, then click to snap to the exact contour. Defaults to unobstructed isolated-window capture with automatic shadow-margin trimming for popovers and optional outer window shadow.
- **Region Screen Recording & Pre-Recording Privacy Blur** — Enable opt-in screen recording in **Preferences → General** to record any selected region to hardware-accelerated H.264 MP4 (with cursor visible, pause/resume, and a right-aligned Liquid Glass control bar). Clicking **Record** enters a dedicated staging mode where you can place resizable, undoable **GPU real-time frosted blur masks** over sensitive areas before recording starts—rendered live on screen via click-through macOS frosted glass overlays and directly into the recorded video via Metal/CoreImage.
- **Anti-Depix Privacy Mosaic & Solid Redaction** — Built-in anti-depix mosaic replaces original pixels with randomized gibberish before block pixelation so masked text cannot be reconstructed, paired with a solid-color redaction mode (`Black`, `White`, and accent colors). Switch between rectangle and brush tools, adjust block size with a smooth slider, and enable either or both modes in Preferences.
- **Vector Annotations, Text & Step Counters** — Draw crisp rectangles, ellipses, arrows, freehand pen strokes, inline text annotations, and auto-incrementing numbered step badges (`1, 2, 3…`) with customizable colors and sizes.
- **Pin Captures & Lossless PNG Output** — Pin any selection as an always-on-top floating reference window (`p`), copy selections directly to the clipboard as lossless PNG (with a subtle confirmation HUD), or export to a PNG file while remembering your last save folder.
- **Editable Layers & Full History** — Select, move, resize, restyle, or delete any existing shape, text, or mosaic region at any time, backed by full undo and redo.
- **Customizable Floating Toolbar with Live Preview** — Right-aligned to your selection with a Liquid Glass finish. Toggle which annotation tools and history buttons appear in the left capsule via **Preferences → Toolbar & Shortcuts** with a live preview; hidden tools remain accessible via their shortcuts.
- **Built-in Automatic Updates** — Powered by Sparkle 2 with EdDSA-signed update verification. Check for updates or toggle automatic checks under **Preferences → About Veil**.
- **Bilingual Interface** — Supports English and Simplified Chinese, following your system language by default and switching live without restarting.

## Installation

> **Requirements:** Apple Silicon Mac running macOS 26.0 or later.

1. Download the latest `Veil-*.dmg` (or `.zip`) from [Releases](https://github.com/KrabsWong/veil-releases/releases) and drag **Veil.app** into your **Applications** folder.
2. Because Veil is not yet notarized with a paid Apple Developer ID, macOS may show a Gatekeeper warning the first time you open it. Allow it once using either method:
   - **Option A — Terminal (fastest):**
     ```bash
     xattr -cr /Applications/Veil.app
     ```
   - **Option B — System Settings:** Try opening Veil once, then go to **System Settings → Privacy & Security**, scroll to the bottom, and click **Open Anyway**.

> Subsequent updates installed via Sparkle do not carry browser quarantine flags and preserve your Screen Recording permission automatically.

## First-Time Setup

1. Launch **Veil** and look for the camera icon in the top-right menu bar.
2. On your first capture, macOS will ask for **Screen Recording** permission. You can also click **Screen Recording permission is off (Open Settings…)** from the menu bar menu.
3. Open **System Settings → Privacy & Security → Screen & System Audio Recording** and enable **Veil**.
4. Return to Veil and click **Capture** in the menu bar or press `⌃⌘A` to start.

> If capturing does not start immediately after granting permission, open **Veil Preferences → General → Check Again**, or relaunch Veil.

## Keyboard Shortcuts & Mouse Gestures

| Action | Shortcut / Gesture | Notes |
| --- | --- | --- |
| Start capture | `⌃⌘A` | Customizable in Preferences → Toolbar & Shortcuts |
| Confirm capture / start recording | `Space` (or `Return` in recording staging) | Copies or exports per your default action in screenshot mode; starts recording in recording staging mode |
| Select annotation tool | `1` – `6`, `t` | Rectangle, Ellipse, Arrow, Pen, Step Counter, Mosaic, Text; press again to deselect; all customizable |
| Snap to app window | `w` or capsule button | Enter window-pick mode, hover to preview apps, and click (or press `Space`/`Return`) to snap; customizable |
| Pin selection to screen | `p` | Floats the selected capture as an always-on-top reference window; customizable |
| Copy magnified HEX color | `c` | Copies the sampled pixel's `#RRGGBB` color under the magnifier loupe; customizable |
| Exit tool / select mode | `v` | Leave the active drawing tool and return to selection mode; customizable |
| Draw a straight line | Hold `Shift` with Pen | Snaps freehand strokes to a horizontal or vertical line |
| Draw a square / circle | Hold `Shift` with Rectangle / Ellipse | Constrains proportions to a square or perfect circle |
| Constrain arrow angle | Hold `Shift` with Arrow | Snaps direction to 45° increments |
| Select or drag existing annotations | Hold `⌘` + click / drag | Move, resize, or restyle existing shapes and mosaics even while a drawing tool is active |
| Undo / Redo | `⌘Z` / `⌘⇧Z` | Fixed standard shortcuts; works for screenshot annotations and recording blur masks |
| Delete selected item | `Delete` | Fixed shortcut; removes the currently selected shape, mosaic, or recording blur mask |
| Cancel capture / staging | `Esc` or right-click | Fixed shortcut; dismisses the overlay immediately without saving |
| Select / resize / move region | Left-click & drag | Drag to create, drag edges/corners to resize, drag empty interior to move |
| Quick confirm | Double-click empty interior | Performs the default post-capture action |
| Switch output action | Toolbar right capsule | The highlighted blue button triggers your default action; use the Record button (when enabled) to enter recording staging |

## Preferences

Click the Veil menu bar icon and choose **Preferences…** (or press `⌘,`):

- **General** — Default post-capture action (copy to clipboard or save as PNG), display scope (all displays or current display only), window snap mode & outer shadow, opt-in **Screen Recording** toggle, privacy masking defaults (Anti-Depix Mosaic / Solid Redaction modes, tool shape, block size), interface language (**Follow System**, **English**, or **简体中文**), **Launch at Login**, and **Screen Recording** permission status.
- **Toolbar & Shortcuts** — Unified tab with a pinned live preview of the floating toolbar at the top. Customize the global capture shortcut (with conflict alerts), per-tool shortcuts, and toggle which annotation and history buttons appear in the toolbar. Click any shortcut field to record; press `Delete` while recording to clear it, or use the restore icon to reset to defaults.
- **About Veil** — Version info, manual **Check for Updates…** button, automatic update toggle, and open-source acknowledgements.

## Privacy

Veil does not collect, store, or upload any personal data, screenshots, or recordings. All capture, redaction, and blur rendering happen locally on your Mac. See [PRIVACY.md](PRIVACY.md) for details.

## License

This repository distributes compiled releases of Veil. See [LICENSE](LICENSE) for details.
