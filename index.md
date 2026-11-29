---
title: PeteAstro privacy statement
---

# PeteAstro privacy statement

Effective 28 November 2026. Applies to PeteAstro for Windows, both the Microsoft Store/MSIX package and the unpackaged build.

## Summary

PeteAstro runs entirely on your PC. It has no account and no cloud service, and it collects no telemetry, analytics or advertising data. Nothing you enter is sent to the developer or to anyone else, unless you choose to email feedback, a report or diagnostics yourself.

Before you save birth details for the first time, PeteAstro explains this and asks you to confirm. You can try a sample chart with made-up details first.

## What PeteAstro stores, and where

- **Birth profiles:** name, birth date and time, birth place, coordinates, time zone, zodiac system, and, when your birth time fell in a daylight-saving change, the offset you chose.
- **Goal paths:** the goals you choose, their steps and dates, progress, habit check-ins and notes.
- **Journal entries:** mood, energy, notes and completed daily steps. You can change or delete any entry from the Journal.
- **Settings:** for example the active profile, theme, display language, the morning reminder time, the local AI endpoint and model name, that you accepted the first-run notice, and the last edition (Free or Pro) Microsoft Store confirmed.
- **Error log:** technical details of errors (`errors.log`, and an older part `errors.log.1`), so problems can be diagnosed. It is capped at about half a megabyte, has your Windows user name removed, and you can view or clear it in Settings > Help & support.
- **Backups:** when an update changes the data format, and before you restore an export, PeteAstro first saves a copy of the database beside it (for example `peteastro.db.v0-backup` or `peteastro.db.before-import`). If the database is ever damaged, PeteAstro keeps the damaged file (`peteastro.db.damaged-<date>`) instead of overwriting it and starts with a fresh one.

All of this lives in your Windows user profile:

- Unpackaged build: `%LOCALAPPDATA%\PeteAstro`
- MSIX / Microsoft Store build: the app's private package folder, `%LOCALAPPDATA%\Packages\PreetamShenoy.PeteAstro_2rp36cd9831vm\LocalCache\Local\PeteAstro`

Profiles, goal paths and journal entries are encrypted with Windows Data Protection (DPAPI), so only your Windows account on that PC can read them. Backups hold them in the same encrypted form. Settings are stored unencrypted in the same file.

## Network use

PeteAstro makes no internet requests. All astrology calculations run on your PC.

If you buy PeteAstro Pro, Microsoft Store handles the purchase, and PeteAstro asks Windows whether your Microsoft account owns it. PeteAstro never sees payment details.

Local AI is optional, part of PeteAstro Pro, and off by default. If you turn it on, PeteAstro sends your daily reading, never your birth details, to an AI runtime that you installed and run on the same PC, such as Microsoft Foundry Local, Ollama, LM Studio or llama.cpp. PeteAstro only connects to loopback addresses (`localhost` / `127.0.0.1`) and refuses any other endpoint. What that runtime does with data is governed by its own terms. AI-written text is labelled and has a Report link. A report is only sent if you choose to email it.

## Notifications

If you turn on the morning check-in, PeteAstro asks Windows to show a notification each morning with that day's astro climate score, strongest and care areas, and first step. In the MSIX build, the next 30 mornings are computed on your PC and handed to Windows' notification system in advance, and each time you open PeteAstro the queue is renewed. If you don't open the app for 30 days, the reminders stop until you next open it. Turning the reminder off removes the queued notifications, and so does deleting all data or uninstalling the app.

## Support and diagnostics

Settings > Help & support can copy diagnostics for a support message: the app and Windows versions, the edition, record counts, and the last few logged errors with your Windows user name removed. They contain no birth details, names, places or journal text, and nothing is sent unless you paste them into a message yourself.

If a journal note mentions self-harm, PeteAstro shows where to find support before saving it. That check happens on your PC and nothing is reported anywhere.

## Your control

- **Export:** Settings > Privacy & data > Export my data writes everything in PeteAstro's database to a JSON file wherever you choose: your profiles, goal paths and journal entries, and your settings. The file also records the PeteAstro version and data-format version that wrote it. The error log isn't included. The export is not encrypted, so keep it somewhere private.
- **Restore:** Settings > Privacy & data > Restore from an export replaces what PeteAstro holds with the contents of an export, after checking the file and saving a backup of the current data.
- **Delete:** Settings > Privacy & data > Delete all data cancels queued reminders, closes PeteAstro's database and deletes its files: `peteastro.db`, its working files `peteastro.db-wal` and `peteastro.db-shm`, any backups and kept damaged copies, and the error log. PeteAstro then starts again with a new, empty database. Because the files themselves are deleted, no deleted content is left behind in unused space inside them. Windows deletes them as it deletes any file, so the disk space they used isn't overwritten straight away; profiles, goal paths and journal entries were only ever written there encrypted. If another PeteAstro window has the database open, your data is still deleted from the database, PeteAstro tells you which file it couldn't remove, and choosing Delete all data again removes it.
- **Delete one profile or journal entry:** Birth Chart > Delete profile removes that profile together with its goal paths and journal entries as a single change. Journal > select an entry > Delete this entry removes one day.
- **Remove everything:** uninstalling the MSIX deletes its whole private data folder. For the unpackaged build, delete the `%LOCALAPPDATA%\PeteAstro` folder.

Export, restore and delete are always available, in the Free edition too.

## Children

PeteAstro is not directed at children and does not knowingly collect information from them. Nothing leaves the PC in any case.

## Changes and contact

If this statement changes, the new version will be published at the same address with a new effective date.

For support or privacy questions, email [pete.studioz.ai@gmail.com](mailto:pete.studioz.ai@gmail.com). This contact is also shown in PeteAstro under Settings > Help & support.
