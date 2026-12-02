# Audio folders are left to Audio Bunny

Takeover doesn't sync audio plug-ins or presets. Anything in or under `/Library/Audio` or `~/Library/Audio` (Plug-Ins, Presets, and so on) is synced by Audio Bunny, a separate app.

## Why

Plug-in installers write into these folders as root, and fail with "Operation not permitted" when the folder is a link. That happened with links into iCloud Drive and with links into the local store (`/Users/Shared/Takeover`). From 2026-11-18 Takeover kept these folders real and copied them both ways with the settings folder instead. On 2026-12-02 Alex decided Audio Bunny owns plug-in and preset syncing, and Takeover dropped it.

## What users see

- The catalog has no Audio Plug-Ins or Audio Presets recipes, and no recipe lists a path there (a takeover-site catalog test enforces it).
- A location of your own (Add) or one in a restored profile whose From is an audio folder can't be installed. Install says audio plug-ins and presets are synced by Audio Bunny. The detail view says the same under To.
- A link an earlier build made in an audio folder can still be uninstalled the usual way (Move destination puts the files back as a real folder).
- Folders an earlier build mirrored are already real folders, so there's nothing to undo. The leftover `/Users/Shared/Takeover/mirrored-locations.json` is ignored.

## Code

- `Config.audioFolders` and `Config.isAudioFolder(from:)`; `Config.usesLocalStore(from:)` excludes them.
- `LinkItemInstaller.install` throws `LinkInstallError.audioFolder`; the CLI's `Installer.install` refuses too.
- `LinkItemDetailView` shows the Audio Bunny note.

## Tests

`TakeoverTests`: `audioFoldersAreLeftToAudioBunny`. takeover-site: `apps.yaml leaves the Audio folders to Audio Bunny`.

## Known limits

- Recipes for plug-in vendors (Native Instruments, Arturia, Valhalla and others) still link their `/Library/Application Support` folders through the local store, and their installers may write there too.

## History

- 2026-11-18: audio folders mirrored as real folders, copied both ways (FolderMirror).
- 2026-12-02: mirroring removed, audio folders left to Audio Bunny (Alex). Not compiled here (Linux session, no Swift toolchain); the GitHub Actions build on main compiles it and runs the unit tests. Not tried on a Mac. Not yet in a release.
