# Manga for Windows, Linux and macOS

Manga is the desktop client for [dTalk](https://github.com/adrianosilveira13/dTalk), an experimental peer-to-peer protocol for voice, text, files and screen sharing.

**[Latest stable release](https://github.com/adrianosilveira13/dTalk-releases/releases/latest)** · [Changelog](CHANGELOG.md) · [Guia em português](https://github.com/adrianosilveira13/dTalk/blob/v2.4.0/docs/pt-BR/primeiros-servidores.md) · [Build from source](https://github.com/adrianosilveira13/dTalk/tree/v2.4.0) · [Report an issue](https://github.com/adrianosilveira13/dTalk/issues)

**Manga 2.4.0** lets you publish a folder, choose individual files to download and share large files in a private chat. In private groups, a message can reach people who reconnect after the author leaves.

[Windows installer](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.4.0/Manga-Setup-2.4.0-x64.exe) · [Windows portable ZIP](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.4.0/Manga-Windows-2.4.0-x64.zip) · [Linux x86-64](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.4.0/Manga-Linux-2.4.0-x86_64.tar.gz) · [Mac with Apple Silicon](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.4.0/Manga-macOS-2.4.0-arm64.dmg)

## Choose what to download

1. Open **File hub → New publication**. Add files or folders, write a title and description, and check the paths and audience before publishing. Search by name, title or tag, mark favorites and inspect which files are available.
2. Select the files or folders you want. Check the total and choose a destination. You can prioritize one file, pause the transfer or add more files later.
3. **New downloads seed automatically.** Other participants with access can receive verified pieces during a download. After completion, Manga keeps sharing while you are connected and the file remains in place. In **My uploads**, choose **Stop sharing** for a file or package to keep your copy and stop sending it. This choice survives a restart.

For a private transfer, use **+ → Send files** or drop a folder into the conversation. The file list and transfers stay within that conversation. A direct contact needs to be online to receive the initial offer. A private group can queue the message. To download an item, you need a connected participant with the data.

The hub and private transfers have no application size cap per file. Check available space and the destination file system. Each package supports up to 4,096 files and a 1 MiB index. Inline channel attachments retain the four-file limit of 10 MiB each.

[File hub guide](https://github.com/adrianosilveira13/dTalk/blob/v2.4.0/docs/windows.md#file-hub) · [Protocol and limits](https://github.com/adrianosilveira13/dTalk/blob/v2.4.0/docs/protocol/hub.md)

## Messages and replies

- In a fixed private group of three to ten people, send even if nobody else is online. **Pending delivery** becomes a count as devices acknowledge the message. A recipient can pass it on to another member once they connect. A receipt only means a device received the message.
- Choose **Reply** for a side thread. Click the reply count to reopen it. The conversation and thread keep separate drafts. The thread uses the chat column on narrow screens.
- Emoji and attachment menus open by the composer. Click the contact’s name in a private chat for people, files and links. Voice controls, reaction counts and avatar highlights have been realigned.

Update everyone to 2.4.0 for packages, private transfers and group delivery. Existing 2.x servers and invitations still work. Individual hub files remain compatible with 2.3.

**Privacy.** Each recipient verifies a group message with a pairwise authentication tag. The device key also serves for key agreement. Independent review of that choice is still pending. Private package headers still use device signatures and can associate the author, recipients, time and file metadata. See [group delivery and its limits](https://github.com/adrianosilveira13/dTalk/blob/v2.4.0/docs/protocol/chat.md#limits-and-pending-review).

## Trim a sound

In **Soundboard**, add an MP3, WAV or OGG recording up to 128 MiB. Drag the waveform handles or enter the start and end times. Zoom in and preview the selection privately. Only the selected clip, up to 60 seconds, joins the server library. The original recording stays intact.

The footer with playback tips is gone. Pause and resume your last sound on its tile. Right-click a tile to adjust its volume.

## Try the chat

- Reopen a thread from the reply count under the original message. Use the text toolbar for quotes, code and spoilers. Edit a message or save it with a personal reminder.
- Press **Ctrl+K** to start a private conversation. Create a private group of three to ten people from the members list. Each group has fixed membership.
- Press **Ctrl+F** to find a message in a conversation or **Ctrl+Shift+F** to search across the server. Private history is excluded until you opt in. **Ctrl+Shift+L** opens people, files and links. Use **⌘** instead of **Ctrl** on Mac.
- Type `/` to browse 24 commands. Start a poll, react with emoji, send a sticker or record a voice message. In channels, drag in up to four files of up to 10 MiB each. Reorder them and mark spoilers before sending.
- Adjust text size, spacing and notification preferences in the chat menu. Use **Ctrl+S** to choose whether the conversation keeps a draft between sessions.

## Private history

Private messages stay on participants’ devices after a disconnect. Each device keeps up to 1,000 messages per conversation per server. **Clear local history** removes your copy. Other participants keep theirs. You can choose which attachments to keep offline. Files saved to another folder stay there.

In one-to-one chats, the contact needs to be online when you send. In a group, the next recipient needs to connect with someone holding a copy. Groups moving from 1.x should upgrade together and request new invitations.

[Chat guide](https://github.com/adrianosilveira13/dTalk/blob/v2.4.0/docs/windows.md#text-chats) · [Storage and recovery](https://github.com/adrianosilveira13/dTalk/blob/v2.4.0/docs/local-privacy.md)

## Install and update

- **Windows 11 x64** — Use the installer. Close the guide before updating. For 1.19.0 or earlier, or if a check is blocked, quit Manga in the tray and run the installer once under the same account. The portable ZIP requires manual upgrades. The Moxim setup file is an identical compatibility copy.
- **Linux x86-64** — In 2.0.1 or later, use **Settings → Updates** while idle. For a manual install, extract the archive and run `bash instalar.sh` from its folder as your regular user. Video previews use the system FFmpeg.
- **macOS 14+ on Apple Silicon** — Use **Manga → Check for Updates…** in 2.1.0 or later with a writable copy in Applications. If using 2.0.2, quit and drag the app from the DMG to Applications. The experimental Mac build has an ad hoc signature and no Apple notarization. macOS may block it or request Keychain access again. The Mac ZIP is for the updater.

Keep your existing operating system account, keyring and profile when upgrading. Where automatic updates are enabled, checks wait for calls and screen sharing to finish. You can change this preference in **Settings → Updates**.

[Windows walkthrough](https://github.com/adrianosilveira13/dTalk/blob/v2.4.0/docs/windows.md) · [Linux guide](https://github.com/adrianosilveira13/dTalk/blob/v2.4.0/docs/linux.md) · [Mac guide](https://github.com/adrianosilveira13/dTalk/blob/v2.4.0/docs/macos.md) · [Archived Windows 1.19 guide](WINDOWS-1.19.0.md)

## Verify a download

Compare the digest of your file with the [SHA-256 list](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.4.0/Manga-2.4.0-SHA256SUMS.txt) for this release. In PowerShell, run `Get-FileHash -Algorithm SHA256 .\Manga-Setup-2.4.0-x64.exe`. On Linux use `sha256sum` and on Mac use `shasum -a 256` with the downloaded filename.

A checksum checks file integrity. Manga authenticates in-app updates through the signature on `windows-x64.json`, `linux-x64.json` or `macos-arm64.json`. If a check fails, see the [update guide](https://github.com/adrianosilveira13/dTalk/blob/v2.4.0/docs/updates.md).

## Source packages

The [application source ZIP](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.4.0/Manga-fonte-2.4.0.zip) contains the desktop client and protocol at [v2.4.0](https://github.com/adrianosilveira13/dTalk/tree/v2.4.0). GitHub’s automatic source archives here contain only the distribution repository. [FFmpeg 8.1.4 sources for Windows](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.4.0/FFmpeg-8.1.4-source.zip) include the build script and dependency sources. The Mac app includes FFmpeg 9.1 sources and its build script.

## For developers

Implementations of dTalk choose their own distribution channels. If you fork the client, use your own application identifier, release location and signing keys. Protocol compatibility does not require accepting updates from this repository.

Report suspected vulnerabilities [privately to the maintainers](https://github.com/adrianosilveira13/dTalk/security/advisories/new). Keep invitation codes, private keys, saved identities and personal chat history out of public reports.
