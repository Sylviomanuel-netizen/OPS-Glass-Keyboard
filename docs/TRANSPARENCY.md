# Transparency and blur | Research notes

OPS GLASS aims to provide a readable glass-inspired keyboard, with optional blur and fallback styling.

- **True transparency** can reveal content actually drawn behind the IME window; it does not guarantee that any particular app draws its wallpaper there.
- **Static-image simulation** would be a separate, clearly labeled option.
- Android cross-window blur depends on OS, device support and runtime state. It can become unavailable while the keyboard is open.
- Investigate window opacity, hardware acceleration, IME insets, app resize behavior, navigation bars and contrast.
- Validate prompt visibility and behavior in OPS Terminal without modifying its source during the independent keyboard phase.
- Test on the target Moto and separately on Pixel 9 with GrapheneOS. Neither device has yet been validated with OPS GLASS.

No transparency, blur or wallpaper-continuity claim has been established for this project.
