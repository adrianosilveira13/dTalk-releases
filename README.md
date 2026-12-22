# Manga for Windows, Linux and macOS

Manga is the desktop client for [dTalk](https://github.com/adrianosilveira13/dTalk), an experimental peer-to-peer protocol for voice, text, files and screen sharing.

**[Latest stable release](https://github.com/adrianosilveira13/dTalk-releases/releases/latest)** · [Changelog](CHANGELOG.md) · [Guia em português](https://github.com/adrianosilveira13/dTalk/blob/v2.3.0/docs/pt-BR/primeiros-servidores.md) · [Build from source](https://github.com/adrianosilveira13/dTalk/tree/v2.3.0) · [Report an issue](https://github.com/adrianosilveira13/dTalk/issues)

**Manga 2.3.0** adds a **File hub** to each server. Members can share large files directly, see who has a complete copy and resume a download when someone comes back online. You can also trim a recording while adding a sound to the **Soundboard**.

[Windows installer](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.3.0/Manga-Setup-2.3.0-x64.exe) · [Windows portable ZIP](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.3.0/Manga-Windows-2.3.0-x64.zip) · [Linux x86-64](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.3.0/Manga-Linux-2.3.0-x86_64.tar.gz) · [Mac with Apple Silicon](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.3.0/Manga-macOS-2.3.0-arm64.dmg)

## Share a file with your server

1. Open **File hub** in the sidebar. Search by file or member. Select **Share a file**, check the server and file details, then publish. You become the first seed. Keep Manga connected and the original file in place until someone else can supply it.
2. Select a file to see **Seeds** with the whole file and **Peers** downloading it. Peers can share pieces they have already verified. A download can finish without a seed if the connected peers have all the pieces between them.
3. Choose a destination. Pause and resume with your progress saved, or join the queue when pieces are missing. Manga checks the complete file before saving it. Keeping it available as a seed after completion is optional and off by default.
4. Manage your uploads or withdraw a file you published. People who already saved a copy keep it.

Update both devices to 2.3.0 to use the hub. Existing 2.x servers and invitations still work. The hub has no file size cap. Available disk space and the destination file system determine what fits. Each device can list up to 256 files per server. Chat attachments still allow up to four files of 10 MiB each.

[File hub guide](https://github.com/adrianosilveira13/dTalk/blob/v2.3.0/docs/windows.md#file-hub) · [How transfers work](https://github.com/adrianosilveira13/dTalk/blob/v2.3.0/docs/protocol/hub.md)

## Trim a sound

In **Soundboard**, add an MP3, WAV or OGG recording up to 128 MiB. Drag the waveform handles or enter the start and end times. Zoom in and preview the selection privately. Only the selected clip, up to 60 seconds, joins the server library. The original recording stays intact.

The footer with playback tips is gone. Pause and resume your last sound on its tile. Right-click a tile to adjust its volume.

## Try the chat

- Reply to a message and open its thread. Use the text toolbar for quotes, code and spoilers. Edit a message or save it with a personal reminder.
- Press **Ctrl+K** to start a private conversation. Create a private group of three to ten people from the members list. Each group has fixed membership.
- Press **Ctrl+F** to find a message in a conversation or **Ctrl+Shift+F** to search across the server. Private history is excluded until you opt in. **Ctrl+Shift+L** opens people, files and links. Use **⌘** instead of **Ctrl** on Mac.
- Type `/` to browse 24 commands. Start a poll, react with emoji, send a sticker or record a voice message. Drag in up to four files of up to 10 MiB each. Reorder them and mark spoilers before sending.
- Adjust text size, spacing and notification preferences in the chat menu. Use **Ctrl+S** to choose whether the conversation keeps a draft between sessions.

## Private history

Private messages stay on participants’ devices after a disconnect. Each device keeps up to 1,000 messages per conversation per server. **Clear local history** removes your copy. Other participants keep theirs. You can choose which attachments to keep offline. Files saved to another folder stay there.

Everyone in a private conversation must be online to send. A pending message requires a manual retry. Groups moving from 1.x should upgrade together and request new invitations.

[Chat guide](https://github.com/adrianosilveira13/dTalk/blob/v2.3.0/docs/windows.md#text-chats) · [Storage and recovery](https://github.com/adrianosilveira13/dTalk/blob/v2.3.0/docs/local-privacy.md)

## Install and update

- **Windows 11 x64** — Use the installer. Close the guide before updating. For 1.19.0 or earlier, or if a check is blocked, quit Manga in the tray and run the installer once under the same account. The portable ZIP requires manual upgrades. The Moxim setup file is an identical compatibility copy.
- **Linux x86-64** — In 2.0.1 or later, use **Settings → Updates** while idle. For a manual install, extract the archive and run `bash instalar.sh` from its folder as your regular user. Video previews use the system FFmpeg.
- **macOS 14+ on Apple Silicon** — Use **Manga → Check for Updates…** in 2.1.0 or later with a writable copy in Applications. If using 2.0.2, quit and drag the app from the DMG to Applications. The experimental Mac build has an ad hoc signature and no Apple notarization. macOS may block it or request Keychain access again. The Mac ZIP is for the updater.

Keep your existing operating system account, keyring and profile when upgrading. Where automatic updates are enabled, checks wait for calls and screen sharing to finish. You can change this preference in **Settings → Updates**.

[Windows walkthrough](https://github.com/adrianosilveira13/dTalk/blob/v2.3.0/docs/windows.md) · [Linux guide](https://github.com/adrianosilveira13/dTalk/blob/v2.3.0/docs/linux.md) · [Mac guide](https://github.com/adrianosilveira13/dTalk/blob/v2.3.0/docs/macos.md) · [Archived Windows 1.19 guide](WINDOWS-1.19.0.md)

## Verify a download

Compare the digest of your file with the [SHA-256 list](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.3.0/Manga-2.3.0-SHA256SUMS.txt) for this release. In PowerShell, run `Get-FileHash -Algorithm SHA256 .\Manga-Setup-2.3.0-x64.exe`. On Linux use `sha256sum` and on Mac use `shasum -a 256` with the downloaded filename.

A checksum checks file integrity. Manga authenticates in-app updates through the signature on `windows-x64.json`, `linux-x64.json` or `macos-arm64.json`. If a check fails, see the [update guide](https://github.com/adrianosilveira13/dTalk/blob/v2.3.0/docs/updates.md).

## Source packages

The [application source ZIP](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.3.0/Manga-fonte-2.3.0.zip) contains the desktop client and protocol at [v2.3.0](https://github.com/adrianosilveira13/dTalk/tree/v2.3.0). GitHub’s automatic source archives here contain only the distribution repository. [FFmpeg 8.1.4 sources for Windows](https://github.com/adrianosilveira13/dTalk-releases/releases/download/v2.3.0/FFmpeg-8.1.4-source.zip) include the build script and dependency sources. The Mac app includes FFmpeg 9.1 sources and its build script.

## For developers

Implementations of dTalk choose their own distribution channels. If you fork the client, use your own application identifier, release location and signing keys. Protocol compatibility does not require accepting updates from this repository.

Report suspected vulnerabilities [privately to the maintainers](https://github.com/adrianosilveira13/dTalk/security/advisories/new). Keep invitation codes, private keys, saved identities and personal chat history out of public reports.
