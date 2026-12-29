---
title: Privacy Policy
permalink: /privacy/
---
# NoteHaven Privacy Policy

_Last updated 2026-12-29 (the app is now called NoteHaven; nothing else changed)_

NoteHaven is a notes app. It is built so that we — the people who make it — never receive your notes or anything about you. There is no NoteHaven server and no NoteHaven account.

## What we collect

Nothing. NoteHaven has no analytics, no advertising, no tracking and no crash reporting of its own. If you've agreed to share diagnostics with app developers in your device's settings, Apple may pass along anonymous crash reports, as it does for any app.

## Where your notes are kept

- **On your devices.** Your notebooks, notes, pictures and attachments are stored by NoteHaven on each of your devices.
- **In your own iCloud, encrypted, if you turn on iCloud Sync.** Before anything leaves your device, NoteHaven encrypts it with a key that belongs to that notebook. Notebook names, icons and colours, folder names, note text, titles, properties and attachments are all encrypted, so Apple can't read them. Apple can see that you use NoteHaven, how many items you have, their rough size and when they change. The notebook keys are kept in iCloud Keychain, which is end-to-end encrypted, and travel only to your own devices.
- **Shared notebooks.** When you share a notebook, the people you invite get its key, encrypted for them, through iCloud, and only once they've accepted. Only people you've invited can read it. You can stop sharing at any time; anything written after someone leaves is encrypted with a new key they don't have.
- **The Trash.** Deleted notes, folders, files and notebooks stay in the Trash, encrypted the same way, for 30 days, then are deleted from your devices and iCloud.
- **On the device.** NoteHaven's own copy on your device is protected by the device's encryption (your passcode on iPhone and iPad, FileVault on the Mac), not by a separate NoteHaven password.
- **Backups.** Unless you turn on "Leave Out of Device Backups", your notes are part of your device's backups like any other app's.

With iCloud Sync off, nothing goes to iCloud. Your notes, AI settings and AI keys all stay on the device.

## AI

NoteHaven doesn't run an AI service. The assistant uses only the AI you choose:

- **Apple's on-device AI (Apple Intelligence).** It runs on your device. Nothing is sent anywhere.
- **Your own Claude (Anthropic), OpenAI or OpenRouter account.** When you ask the assistant something, the notes it needs for that question are sent to that company with your API key. Their privacy policy applies to that data, and they bill you directly. Your keys are stored in your Keychain.
- **Your own server** (for example Ollama on your home network). Requests go only to the address you enter.
- **Web search.** With Claude, the assistant can search the web for a question. The search is run by Anthropic on your key.
- **Apple Private Cloud** (when available). Apple's larger model on Apple's Private Cloud Compute servers, which use what's sent only for the answer and don't keep it.
- **Pictures you turn into diagrams, and Illustrate ▸ Draw.** A picture of the sketch, or the words and the paragraph around them, go to the AI you've set up, if the folder allows it.

You decide what AI can see. Hidden text is never sent to any AI. Locked notes are never sent to a cloud AI or your own server; Apple's on-device model can read one, on the device, only when you've unlocked it and ask about it, or turned on Include Locked Notes (which asks for Face ID). Each folder's AI Instructions can limit AI to `off`, `on-device`, `my-server`, `private-cloud` or `cloud`, and every feature follows that limit.

## Other things NoteHaven can connect to — only when you turn them on

- **Calendar and Reminders.** If you turn them on, the assistant reads your upcoming events and open reminders when you ask about them. It can add events and reminders only after you approve each one.
- **Pictures for notes.** When you ask for a picture, NoteHaven searches Wikimedia Commons and Wikipedia for freely licensed images. Only the search words are sent.
- **MCP.** NoteHaven can let AI apps on your own computer (such as Claude Desktop) read and edit your notes. This happens on the device, through a connection you set up. MCP servers you add can receive what the assistant sends them. Settings ▸ Connections shows what the assistant read or ran through each connection lately; that list stays on the device.
- **Face ID and Touch ID.** Used on the device to open locked notes. NoteHaven never sees your face or fingerprint data.
- **Siri, Shortcuts, Spotlight and widgets.** Apple's system features, which run on your device. You can turn off "Show Notes in Spotlight" and "Show Note Text in Widgets".

## Children

NoteHaven doesn't collect any information from anyone, including children.

## Changes

If this policy changes, the new version will be posted here with its date, and NoteHaven will tell you in the app.

## Contact

Questions: see the [support page](https://boblablaw.github.io/notehaven-site/), which is also linked from NoteHaven's App Store page.
