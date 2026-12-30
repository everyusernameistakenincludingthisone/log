# Android Baseline

1. Target `ARMv8+` only with ARMv8 performance optimizations.
2. UI system: Material 3 Expressive.
3. Edge-swipe back friendly across all screens (no gesture conflicts with drawers, horizontal swipes, or canvas edges).
4. GitHub Actions APK signing via persistent keystore (repo secrets) + monotonically increasing `versionCode` for in-place updates without uninstalling.
5. Settings APK tools: share APK via Android share sheet + import/save APK to storage.
6. Quick Settings Tiles only if genuinely useful to humans (max 3).
7. Expose Kill Switch via Quick Settings Tile + persistent foreground notification button.
