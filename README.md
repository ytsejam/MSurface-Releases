# MSurface Open Beta

MSurface is a parametric surface modeling plug-in for Autodesk Maya, developed and distributed by Dario Ortisi. Visit the [official MSurface site](https://supramodeler.com/) for documentation, feedback and beta terms.

## Current Open Beta downloads

| Platform and version | Qualified Maya versions | Download |
|---|---|---|
| Windows x64 · 3.0.0b1 | 2025.3.3, 2026.3.3, 2027.3 | [Windows ZIP](https://github.com/ytsejam/MSurface-Releases/releases/download/v3.0.0b1/MSurface-3.0.0b1-Windows.zip) |
| macOS Apple Silicon · 2.9.0b2 | 2025.3.2, 2026.3.2 | [macOS ZIP](https://github.com/ytsejam/MSurface-Releases/releases/download/v2.9.0b2/MSurface-2.9.0b2-macOS-arm64.zip) |

GitHub’s automatically generated Source code archives contain only documentation.

## Windows x64 · 3.0.0b1

- Size: 23,048,302 bytes
- SHA-256: `d617d4baa21042c2adc32e6d8c90fa5fa32b2aa774299f3eef330b8cfbfe9506`

Compare the downloaded ZIP's SHA-256. Save work and close Maya. Remove earlier MSurface betas for each Maya version being upgraded using their original uninstaller. Extract the entire ZIP, run `Install.cmd`, and review the included terms. Open Maya and check **MSurface → About MSurface**. To repair, run `Install.cmd` again. To remove, close Maya and run `Uninstall.cmd`.

The 30-day evaluation starts on first activation. Repair and reinstall retain the expiry date. See the [full release notes](https://github.com/ytsejam/MSurface-Releases/releases/tag/v3.0.0b1).

### What’s new on Windows

- Square and Regular Fill, surface fairing in supported cases, and viewport controls for inspecting seam continuity.
- Live edits check existing contacts in supported multipatch networks, including tested cases where trimming shortens contact boundaries.
- Supported Body splits preserve Live contacts on both sides of a crossing blend. Welded OBJ and FBX export checks shared cut boundaries and rejects inconsistent topology.

Inspect the intended side and continuity in the preview after trims or source-curve edits. Dense fairing and reflection updates can take longer. A requested grade can be unattainable, and ambiguous or unsupported splits may be rejected. Use copies when opening scenes from earlier releases. Scenes using older, pre-allocation Type IDs require migration with the matching earlier plug-in.

## macOS Apple Silicon · 2.9.0b2

Use Maya 2025 or 2026 running natively on Apple Silicon. Tested with Maya 2025.3.2 and 2026.3.2. The 30-day beta starts on first activation. Reinstalling keeps the original expiry date.

**[Download MSurface 2.9.0b2 for macOS Apple Silicon](https://github.com/ytsejam/MSurface-Releases/releases/download/v2.9.0b2/MSurface-2.9.0b2-macOS-arm64.zip)**

- File: `MSurface-2.9.0b2-macOS-arm64.zip` (18,164,120 bytes)
- SHA-256: `a98f317baacdcfb03c9da261f08a08302310b38d31ce72b4e11a4cc17328df0a`

### Install in Maya

1. Verify the ZIP before opening it. In Terminal, type `shasum -a 256` followed by a space. Drag the ZIP into Terminal and press Return. Stop if the hash differs from the one above.
2. Double-click the ZIP in Finder. Keep the entire extracted folder together.
3. Save your work. Open an empty scene in Maya and close other instances of that version. Drag `Install_MSurface_290b2.py` from Finder onto the **Maya viewport**. Review the script prompt and beta terms, then choose **Install** if you agree.
4. Restart Maya. Go to **Windows → Settings/Preferences → Plug-in Manager**, find **MSurface.bundle** and check **Loaded**.

### If Gatekeeper blocks MSurface.bundle

This beta has an ad hoc signature. It has **no Apple Developer ID signature and has not been notarized by Apple**. Keep Gatekeeper enabled.

1. If macOS cannot verify the developer of **MSurface.bundle**, choose **Done** and quit Maya normally. If macOS reports damage or malware, or the item is unidentified, stop and contact support.
2. Only if you trust this specific download and verified its hash, open **System Settings → Privacy & Security**. Under **Security**, find **MSurface.bundle** and choose **Open Anyway**. Authenticate and confirm only that item if prompted. If the option is unavailable, contact support or your administrator.
3. Reopen Maya and retry **Loaded**. Each Maya version or a new copy may need separate approval. See [Apple’s Gatekeeper guidance](https://support.apple.com/en-us/102445).

Once loaded, choose **MSurface → Open MSurface Panel**. Check **MSurface → About MSurface** for the version and expiry. Enable **Auto load** only after successful loading. Repeat the installation for each Maya version you use.

For **Repair** or **Uninstall**, drag the same installer onto an empty viewport, choose the action and restart Maya.

## Previous Windows releases

- [MSurface 2.9.0b2](https://github.com/ytsejam/MSurface-Releases/releases/tag/v2.9.0b2)
- [MSurface 2.9.0b1](https://github.com/ytsejam/MSurface-Releases/releases/tag/v2.9.0b1)
