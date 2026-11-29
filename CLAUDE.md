# DownloadWindobona

AppleScriptObjC macOS app that downloads every video from Windobona (indoor skydiving)
media-order pages into per-flight folders. README.md covers using it, rebuilding after
an edit (osacompile + codesign, or Gatekeeper calls downloads "damaged") and cutting a
release; `source/README.md` covers the internals.

- Public repo with GitHub releases: the README's download links point at
  `releases/latest/download/...`, so every release must attach both
  `DownloadWindobona.dmg` and `DownloadWindobona.zip`.
- Bump `CURRENT_VERSION` in `source/DownloadWindobona.applescript` before a release
  (the app's update check compares it with the latest tag).
- AppleScriptObjC quirks: use literal constants for window/control enums; coerce
  repeat-loop references to real values (see git log 2026-11-09 for the bugs).

@.claude/PROGRESS.md
