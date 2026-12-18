# MSurface Open Beta

MSurface is a parametric surface modeling plug-in for Autodesk Maya, developed and distributed by Dario Ortisi. Visit the [official MSurface site](https://supramodeler.com/) for documentation, feedback and beta terms.

## MSurface 2.9.0b2 for Windows

Windows x64. Qualified with Maya 2025.3.3, 2026.3.3 and 2027.3. The Open Beta provides a 30-day evaluation from first activation, shared across Maya versions for the Windows user.

Download [MSurface-2.9.0b2-Windows.zip](https://github.com/ytsejam/MSurface-Releases/releases/download/v2.9.0b2/MSurface-2.9.0b2-Windows.zip) from the release assets. The automatically generated Source code archives contain only this documentation.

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
