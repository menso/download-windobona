# Progress: Download_Windobona

## Current state
- v1.1.0 released 2026-11-10 (latest on GitHub): multi-order queue with a shared 6-slot
  download pool, per-camera rotation settings, per-file progress, update check, DMG.
- Unreleased on `main` since v1.1.0: cam4 re-download fix and rotation markers moved
  out of flight folders (2026-11-11), taller DMG window (2026-11-26). `CURRENT_VERSION`
  is still "1.1.0".

## To-do
- Cut v1.1.1 so users get the cam4 fix: bump `CURRENT_VERSION`, build, codesign,
  `gh release create` with the DMG and zip (steps in README "Cutting a release").

## Ideas
- (none recorded)

## Open questions / waiting on Eric
- Two ChatGPT images (`ChatGPT Image Nov 10, 2026 ...png`) sit untracked in the project
  folder on both Macs: icon/DMG drafts to keep in git, or delete?

## Decisions
- 2026-11-09: one shared 6-slot pool across all queued orders; output nested by date.
- 2026-11-10: DMG with drag-to-Applications as the main download, zip as fallback.

## Machines
- Builds (`DownloadWindobona.app`, `.dmg`) are local build output on each Mac.

## Log
- 2026-11-29 (EricMBP): progress notes created.
- 2026-11-26: DMG window layout.
- 2026-11-11: cam4 re-download fix, rotation markers.
- 2026-11-10: v1.1.0 released.
- 2026-11-09: built; v1.0.0 released.
