# Rewind

Rewind records every game session on Windows by itself, so a clip is always ready for Discord.

## [Download Rewind for Windows](../../releases/latest/download/Rewind-setup.exe)

Needs Windows 10 or 11, 64-bit.

## Installing

1. Open the downloaded `Rewind-setup.exe`. If your browser says the file is not commonly downloaded, choose **Keep**.
2. Windows shows a blue box, "Windows protected your PC", because Rewind is new and not signed. Click **More info**, then **Run anyway**.
3. That is all. Rewind sits in the tray and keeps itself up to date: an update installs when you quit Rewind, never during a recording.

## Something went wrong?

1. Press **Ctrl+F12** when it happens. It only marks the moment in Rewind's logs.
2. Right-click the Rewind icon in the tray and choose **Export diagnostics**. (Also in Rewind's Settings, About: **Export**.)
3. Send the zip that appears in your Downloads folder to whoever gave you Rewind.

The zip holds game names, the window titles of games Rewind recorded, your PC's details and your Windows user name. Rewind uploads nothing itself.

## Source and licences

Rewind is free software under the GNU General Public License, version 2 or later. Its complete source code is inside every installed copy, in `licenses\rewind-source.zip` in the folder Rewind is installed in (`%LOCALAPPDATA%\Rewind` unless you chose another). Rewind includes a build of FFmpeg; its source is in the `ffmpeg-source-…` release on this page's [Releases](../../releases). Questions and source requests go to this page's [Issues](../../issues).
