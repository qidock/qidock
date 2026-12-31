# QiDock Privacy Policy

Effective date: 31 December 2026

This policy covers QiDock, the free, open-source dock for Windows published at
https://github.com/qidock/qidock, in every version from 0.2.0 onwards.

## The short version

- QiDock has no accounts, no analytics, no telemetry, no ads and no crash reporting. The QiDock project runs no
  server and never receives any of your data.
- Everything QiDock reads or saves stays on your PC, in your own Windows user profile.
- QiDock connects to the internet only for features that need it (weather, currency, calendar, AI limits,
  wallpapers, updates). Each request goes straight from your PC to the service named below; nothing passes through
  the QiDock project.
- You can turn off every widget and feature listed here, and you can delete everything QiDock saved by deleting one
  folder.

## What QiDock reads on your PC

QiDock reads the following only to show it to you on your own screen. None of it is sent anywhere unless the
section "Internet connections" below says so.

| What | Why | Where it comes from |
|---|---|---|
| Windows notifications (app name, title, text, time) | To show notification banners and the Notification Center | A private copy of Windows' own notification database (`wpndatabase.db`). The original is never written to. |
| Installed apps and how often you open them | For the Apps screen and its "most used" row | The Start menu and Windows' own usage record (UserAssist) |
| Open windows and their thumbnails | For window previews and the window overview | Windows |
| What is playing (title, artist, cover) | For the music widget | Windows' media controls |
| The YouTube playlist in a Chrome tab | For the playlist on the back of the music card, only while that card is open | Chrome's accessibility interface, the same one screen readers use |
| Files and folders you open in the Files window or a folder widget | To list and preview them | Your disk |
| Battery, Wi-Fi, Bluetooth device batteries, volume, brightness, CPU and memory use | For the Control Center and system widgets | Windows |
| Claude Code, Codex, Gemini and OpenCode sign-ins and usage files | For the AI limits widget (see below) | Those tools' own files and Windows Credential Manager |
| Claude Code session transcripts (the last 30 minutes) | To list active Claude Code sessions, only while that card is open | `%USERPROFILE%\.claude\projects` |

## What QiDock saves on your PC

QiDock saves its own data in `%LOCALAPPDATA%\QiDock` on your PC:

- dock, widget, profile and theme settings;
- your notes, to-do items, reminders and timers;
- calendar (iCal) addresses you enter and the weather city you choose;
- the last AI usage percentages and reset times (no sign-in keys);
- the private copy of the notification database, refreshed while QiDock runs;
- downloaded wallpapers (`Wallpapers` folder) and a log file (`app.log`) with technical messages only.

Voice memos you record are saved as `.wav` files in `Documents\Ses Kayıtları`. QiDock only records when you press
the record button.

QiDock keeps this data until you delete it. It does not copy it to the cloud.

## Internet connections

QiDock connects only to the services below, and only while the matching feature is turned on and in use.
Each service receives your IP address as part of any internet request, plus the details listed here. Their own
privacy policies apply to what they do with it.

| Feature | Service | What is sent |
|---|---|---|
| Weather | Open-Meteo (`open-meteo.com`) | The city name you chose, then its coordinates |
| Currency converter | Frankfurter (`frankfurter.app`), European Central Bank rates | The currency codes |
| Calendar | The iCal address you entered (for example Google, Outlook or iCloud) | A request for that calendar file |
| AI limits: Claude | Anthropic (`api.anthropic.com`, `platform.claude.com`) | Your existing Claude Code sign-in, to read your own usage, and to renew it when it has expired |
| AI limits: Gemini | Google (`googleapis.com`) | Your existing Gemini sign-in, to read your own usage |
| AI limits: Codex, OpenCode | None | Read from local files only |
| Wallpaper gallery | Microsoft Bing (`bing.com`) | A request for the daily pictures of a few regions, only while the wallpaper page in Settings is open |
| Music playlist pictures | YouTube (`i.ytimg.com`) | The video ID of each picture shown |
| Updater | GitHub (`github.com`, `api.github.com`) | A request for the latest QiDock release once a day, and its download when you choose to install it |
| Web search boxes | Google, Bing, DuckDuckGo or YouTube, as you choose | Only what you type and send, opened in your browser |

AI sign-in keys are read from disk or Credential Manager only to call their own provider. QiDock keeps no copy of
them. When it renews an expired Claude Code sign-in, it writes the new keys back into Claude Code's own file so that
Claude Code keeps working.

## Your choices

- Every widget can be removed from the dock, the widget bar and the desktop; a removed widget makes no connections.
- QiDock reads new notifications while it runs. The top banners and their sound can be turned off with the gear in
  the Notification Center; the notifications then stay only in QiDock's own list on your PC.
- Claude Code sessions can be hidden with "Claude kartında Claude Code oturumları" in Settings.
- QiDock checks GitHub for a new version once a day. It only downloads and installs one when you choose to.
- To delete everything QiDock saved, quit QiDock and delete `%LOCALAPPDATA%\QiDock`. Voice memos are deleted by
  deleting their files in `Documents\Ses Kayıtları`.
- To uninstall, quit QiDock and delete `QiDock.exe` and the folder above. The normal Windows taskbar comes back when
  QiDock quits.

## Children

QiDock is a general-purpose desktop tool. It does not knowingly collect any information, from children or anyone
else.

## Changes

Changes to this policy are published in this file, with a new effective date. Its full history is in the
repository's commit log.

## Contact

Questions about privacy: open an issue at https://github.com/qidock/qidock/issues
