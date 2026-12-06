# Craft Suite

One installer for eight open source "Craft" office apps, on **macOS** and
**Windows**. You select the apps to install.

| App | What it does | From |
|---|---|---|
| MailCraft | Email (IMAP, JMAP, Gmail, Microsoft 365) | [ZIDAN44/mailcraft](https://github.com/ZIDAN44/mailcraft) |
| Flectar Mail | Email, calendar and contacts; light and fast, with phone apps of its own. **Pre-release**: unticked unless you choose it. Needs macOS 14 or later | [flectar/mail](https://github.com/flectar/mail) |
| WordCraft | Word processing (reads and writes .docx) | [storytold/wordcraft](https://github.com/storytold/wordcraft) |
| DeckCraft | Presentations and slide shows | [storytold/deckcraft](https://github.com/storytold/deckcraft) |
| GridCraft | Spreadsheets | [storytold/gridcraft](https://github.com/storytold/gridcraft) |
| PdfCraft | PDF reader and editor | [storytold/pdfcraft](https://github.com/storytold/pdfcraft) |
| NoteCraft | Notebooks (OneNote files) | [AlienTechSoftware/notecraft](https://github.com/AlienTechSoftware/notecraft) |
| DriveCraft | Cloud and NAS sync, with Synology and QNAP support | [lordforbes/drivecraft](https://github.com/lordforbes/drivecraft) |

The installers contain no code of their own: each app is the unchanged
release of its project. DriveCraft comes from the
[lordforbes fork](https://github.com/lordforbes/drivecraft), which adds
Synology and QNAP NAS accounts and an SFTP port field.

## Download

Get the installer for your computer from the
[latest release](https://github.com/lordforbes/craft-suite/releases/latest).

### Windows

`CraftSuite-<version>-windows-setup.exe` (for x64 and Arm PCs).

1. Start it. Windows may show "Windows protected your PC", because the
   installer has no code signature: select **More info**, then **Run anyway**.
2. On **Select Components**, switch off the apps that you do not want.
3. Select **Install**. The installer downloads only the apps that you
   selected, from their GitHub releases, and checks the SHA-256 of each file
   before it installs it. A Windows on Arm PC gets the Arm build of each app
   that has one.

Each app has its own entry in **Settings > Apps** to uninstall it.
Flectar Mail installs for the signed-in user only (in `%LOCALAPPDATA%`): a
deployment tool must run the installer as that user, not as SYSTEM. The
installer itself installs nothing else.

To install without questions (for example from a deployment tool):

```
CraftSuite-<version>-windows-setup.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /COMPONENTS="mailcraft,gridcraft,drivecraft"
```

### macOS

`CraftSuite-<version>-macos-arm64.pkg` for Apple silicon (M1 and later),
`CraftSuite-<version>-macos-x64.pkg` for Intel. macOS 11 or later.

1. Open the package. The package has no Developer ID signature: if macOS
   blocks it, go to **System Settings > Privacy & Security**, and select
   **Open Anyway**.
2. On **Installation Type**, select **Customise** to switch off the apps that
   you do not want.
3. Select **Install**, and enter your password. The apps go into
   **Applications**. An app that is already there is replaced.

The package contains all eight apps, so it installs without a
connection.

## How it is built

Separate scripts, one per phase. GitHub Actions
([build.yml](.github/workflows/build.yml)) runs them every day, and publishes
a release when an app has a new version.

| Phase | Script | Runs on |
|---|---|---|
| 1 | `scripts/1-resolve.py`: the latest release of each app in [apps.json](apps.json), with the SHA-256 of each download | any (needs `gh`) |
| 2 | `scripts/2-build-macos.sh arm64` / `x64`: downloads, checks, and packs the apps in one `.pkg` with a choice per app | macOS |
| 3 | `scripts/3-gen-windows.py`: writes the Inno Setup script, with the URLs and SHA-256 of phase 1 | any |
| 4 | `scripts/4-build-windows.ps1`: compiles the installer with Inno Setup | Windows |
| 5 | `scripts/5-test-windows.ps1`: installs every app silently, and checks Settings > Apps | Windows |

The workflow also installs the Apple silicon package on a clean Mac and
checks that each app is in Applications.

To add or change an app, edit [apps.json](apps.json): the repository, and a
regular expression for the file of each platform. `"prerelease": true` takes
the newest release even when it is a pre-release, and `"default": false`
leaves the app unticked unless it is chosen (on both installers; on Windows it is not in "The standard apps").

## Licences

The scripts of this repository are under the MIT licence. Each app keeps
the licence of its project.
