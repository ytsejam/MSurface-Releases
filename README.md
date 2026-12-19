# MSurface Open Beta

MSurface is a parametric surface modeling plug-in for Autodesk Maya, developed and distributed by Dario Ortisi. Visit the [official MSurface site](https://supramodeler.com/) for documentation, feedback and beta terms.

## MSurface 2.9.0b2

| Platform | Supported Maya versions | Download |
|---|---|---|
| Windows x64 | 2025, 2026, 2027 | [Windows ZIP](https://github.com/ytsejam/MSurface-Releases/releases/download/v2.9.0b2/MSurface-2.9.0b2-Windows.zip) |
| macOS Apple Silicon | 2025, 2026 | [macOS ZIP](https://github.com/ytsejam/MSurface-Releases/releases/download/v2.9.0b2/MSurface-2.9.0b2-macOS-arm64.zip) |

Choose the ZIP for your platform. GitHub’s automatically generated source archives contain only documentation.

## macOS Apple Silicon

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

## Windows x64

Windows x64. Qualified with Maya 2025.3.3, 2026.3.3 and 2027.3. The Open Beta provides a 30-day evaluation from first activation, shared across Maya versions for the Windows user.

Download [MSurface-2.9.0b2-Windows.zip](https://github.com/ytsejam/MSurface-Releases/releases/download/v2.9.0b2/MSurface-2.9.0b2-Windows.zip) from the release assets.

- Size: 18,737,233 bytes
- SHA-256: `2932c7ded10eb7e6f79318f251a23b04c2a709e096f01cc8d622c60d9fb7353e`

### Installation

1. Compare the downloaded ZIP's SHA-256 with the value above.
2. Save your work and close Maya. Remove earlier MSurface betas for each Maya version being upgraded using their original uninstaller. Keep the older ZIP for rollback.
3. Extract the complete ZIP and run `Install.cmd`. Read the included terms and select one or more detected Maya versions.
4. Start Maya, select **MSurface → Open MSurface Panel** and check **MSurface → About MSurface**.
5. To repair, run `Install.cmd` again. To remove, close Maya and run `Uninstall.cmd`.

The ZIP includes full installation instructions and beta terms. The [beta terms and privacy notice](https://supramodeler.com/legal.html) are also available on the official site.

### Release notes

- Adds Maya 2027 support alongside Maya 2025 and 2026. Setup selects the native modules for each Maya runtime.
- Improves viewport selection and component mode handling.
- Displays the beta version and activation status in the panel, and adds an About entry in the MSurface menu.

Known issue: on Maya 2025, reopening Loft options after Esc stalled in an earlier automated session. The latest qualified series passed this sequence. Save your work before testing it and report your Maya version and steps if the problem occurs.

Previous release: [MSurface 2.9.0b1](https://github.com/ytsejam/MSurface-Releases/releases/tag/v2.9.0b1).
