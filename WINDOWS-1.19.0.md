# Manga for Windows

**Manga**, formerly Moxim, is the Windows reference client for [dTalk](https://github.com/adrianosilveira13/dTalk), an experimental peer-to-peer protocol for voice, chat and screen sharing. This repository distributes the Windows installer and updates.

**[Download Manga for Windows 11 x64](https://github.com/adrianosilveira13/dTalk-releases/releases/latest)** · [Changelog](CHANGELOG.md) · [Guia em português](https://github.com/adrianosilveira13/dTalk/blob/main/docs/pt-BR/primeiros-servidores.md) · [Build from source](https://github.com/adrianosilveira13/dTalk#build-the-windows-client) · [Report an issue](https://github.com/adrianosilveira13/dTalk/issues)

## Install Manga

1. Under **Assets** in the latest release, choose `Manga-Setup-X.Y.Z-x64.exe`. Older versions of Moxim need the identical file under the `Moxim-Setup-` name. Download and run just one installer.
2. [Verify the download](#verify-a-download). Quit Manga, Moxim or Fluxo and close the guide. From 1.12.0 onward, right-click the tray icon and choose **Sair do Manga**. Run the installer on the same Windows account to [upgrade in place](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#upgrading-from-moxim-or-fluxo). Keep the existing profile folder.
3. Open **Manga** in the Start menu. The app and its guide are in Brazilian Portuguese. An [English walkthrough](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md) is available.

To upgrade to **Manga 1.19.0**, open **Início → Atualizações → Verificar e baixar**. Once the download finishes, close the local guide. From version 1.6.0 onward, **Reiniciar e atualizar** ends your call and screen share, installs the update and opens Manga. On 1.4.0, 1.4.2 and 1.5.0, leave the call first for an immediate restart. Choose **Atualizar ao sair** to finish your call before installing.

Starting with 1.4.2, new installations check GitHub automatically at startup and every six hours when idle. Verified updates install when you exit. Change **Atualizações automáticas** under **Início → Atualizações**. Portable copies and builds without the public key require manual installation.

The application verifies the signed `windows-x64.json` manifest. The ZIP beginning with `FFmpeg-` contains the corresponding FFmpeg sources and build instructions. GitHub's automatic archives contain the distribution repository. Each release links to the exact revision of the [client and protocol](https://github.com/adrianosilveira13/dTalk).

## Voice channel backgrounds

**Choose a different background for each voice channel.** Click the image icon beside **Convidar**. Pick a built-in scene, import a PNG, JPEG or WebP image, or select up to 12 slides. Your choices stay on this PC, separate for each server and channel.

The image fills the call area. A translucent card keeps the participants and call controls together over a blurred part of the image. You can adjust the brightness, set the slide interval, pause the slideshow or change slides manually. Slides pause while you watch a shared screen.

![Slide order, interval and darkening controls for Gameplay](https://raw.githubusercontent.com/adrianosilveira13/dTalk/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/pt-BR/guide/fundo-canal.png)

## Soundboard controls

**Build a sound library with your server.** Join a voice channel and click the waveform next to screen sharing to open the **Soundboard**. Everyone can create categories and add sounds. Only the uploader can delete a sound, even when the server owner edits its name or icon.

The **Soundboard** opens just above the waveform button, including when the window is maximized. **Volume dos efeitos** controls all effects. **Este som** adjusts only the selected sound. Each slider runs from 0% to 200%. Double-click to reset it to 100%.

![Soundboard at 71% with one effect set to 200%](https://raw.githubusercontent.com/adrianosilveira13/dTalk/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/pt-BR/guide/soundboard.png)

Right-click a name or avatar and turn on **Silenciar efeitos sonoros**. This mutes effects triggered by that person on your PC. You can still hear their voice and shared screen. You can change the setting even when they are offline.

Click a tile for a private preview. Choose **Tocar na chamada** to play it for others in the same voice channel. Each listener needs Manga 1.19.0 or later and a local copy of the sound. The server owner can manage playback permissions using the shield button.

Manga downloads the library when you connect. An authorized member can supply a verified copy while the uploader is offline. You can turn automatic downloads and sharing on or off separately in **Armazenamento e dados → Cache**.

### Add and preview sounds

Use **+** beside the tabs to create a category. Select **Adicionar** for a WAV, MP3 or OGG (Vorbis or Opus) of up to one minute and 128 MiB. Choose an emoji or crop a photo for the tile.

Click a tile to listen on this PC, click again to pause, and click once more to resume. Drag on the waveform to seek. Selecting a different tile cancels the previous sound, even during a pause. The next time you select it, playback starts at the beginning.

The owner can allow members to edit names, categories and icons through the shield button. Editing someone else’s sound requires their client to be online to sign the change. The original uploader keeps sole deletion rights.

Manga 1.18.0 can still exchange library entries, download sounds directly from their uploader and play private previews. Call playback and sharing cached sounds require 1.19.0 or later.

[Soundboard guide](https://github.com/adrianosilveira13/dTalk/blob/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/windows.md#soundboard) · [Protocol extension](https://github.com/adrianosilveira13/dTalk/blob/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/protocol/sessions.md#optional-soundboard)

## Join a voice call

**Your microphone turns on by default when you join a voice call.** Opening a server or reading chat alone does not start microphone capture. If you mute yourself and return to the same call, you stay muted.

Look for **Microfone ligado** in green or **Microfone silenciado** in red next to the participant count. Click the indicator or press **Ctrl + Shift + M** to toggle the microphone. Click **Entrada em 0%** to adjust a silent input.

![Gameplay with the green microphone indicator beside the participant count](https://raw.githubusercontent.com/adrianosilveira13/dTalk/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/pt-BR/guide/microfone-ligado.png)

Push-to-talk, deafening and a private mic test still prevent automatic capture. If the input fails, Manga mutes the microphone and shows how to try again. Leaving and joining again or switching voice channels starts a new call.

## Leave Manga running

**X** and **Alt + F4** put Manga in the Windows notification area. Calls and streams continue, and the microphone keeps its current state. Click the tray icon or launch Manga again to return. To exit completely and install a scheduled update, right-click the icon and choose **Sair do Manga**.

## See who is in the server

**Membros** shows everyone you have permission to see, including people who are offline. **Online** means connected and active. Five minutes without input in Windows changes the label to **Ausente**. Activity in any app clears it, even with Manga in the tray. Disconnecting changes it to **Offline**. Manga sends the status without keyboard or pointer details.

An owner running 1.15.0 or later can tell you who was already offline when you joined. Without that connection, Manga shows the last known list. Private chats require both people to be connected.

## Send a private message

Click a connected member under **Membros** to [open a private chat](https://github.com/adrianosilveira13/dTalk/blob/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/windows.md#channels-and-members) while you stay in the call. Press **Ctrl + K** for an unread or recent conversation in this server and **Esc** to return to the channel. Right-click a name to view the profile or adjust that person's volume.

![A private conversation with Caio, an unread message from Nina and an active voice call in Equipe Norte](https://raw.githubusercontent.com/adrianosilveira13/dTalk/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/pt-BR/guide/conversa.png)

Both people must be connected to the same server. Manga keeps private messages and drafts in memory and clears them when either person disconnects.

Drag the divider between channels and members to resize the two lists, or focus it and use the up and down arrows. Double-click to give both lists equal space. Manga remembers the split separately for each server on this PC.

## Choose a screen

Open **Transmitir tela** and compare the live previews. Search by app or title. The preview fills the card, and the stream shows the whole source. **Som do app** and **Som do PC** start on for new shares. Turn sound off before confirming if you want to share silently. Review the selected source, resolution, frame rate and **Uso de internet** in the footer.

![Sharing gallery with four example windows and the video controls](https://raw.githubusercontent.com/adrianosilveira13/dTalk/main/docs/pt-BR/guide/qualidade.png)

Several people can share at once. Update everyone to 1.10.0 or later for the full experience. Joining voice leaves all remote screens off. Choose **Assistir** on an **Ao vivo** card below the video to [watch a screen and hear its game audio](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#choose-a-screen). Select a different card to switch. You can share while watching another person.

The row centers people and shared screens under the video. Use the arrows, mouse wheel, Home or End when the row fills up.

![Three participants on the centered card with chat open](https://raw.githubusercontent.com/adrianosilveira13/dTalk/main/docs/pt-BR/guide/participantes.png)

## Network settings

**Início → Testar conexão** shows [estimates of network quality](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#connection-check). At launch, Manga reads Windows network estimates locally. Eligible Internet-enabled profiles on unmetered connections can also test against [Cloudflare](https://github.com/cloudflare/speedtest). The provider sees your public IP. Each run uses up to 4 MiB of test data plus protocol overhead. The test sends no chat, screen or audio data. Turn off **Testar a internet ao abrir o Manga** to skip automatic Internet tests. Isolated servers use only the local check.

Open **Configurações → Rede e contribuição → Repasse de vídeo** from Home or a server that allows forwarding. [Upload total do PC](https://github.com/adrianosilveira13/dTalk/blob/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/windows.md#personal-network-settings) limits how fast your PC forwards other people's video across all servers. At the default **50%**, 40 Mbps of estimated available upload gives you a 20 Mbps ceiling. Manga can reduce or pause forwarding to protect the call and resume gradually as conditions improve.

![Video forwarding settings with separate controls for PC upload, server speed and session data](https://raw.githubusercontent.com/adrianosilveira13/dTalk/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/pt-BR/guide/contribuicao.png)

**Cota por sessão** controls how much data you forward in one server during a session. New memberships start with **Sem limite** unless you saved a different default at Home. Existing quotas stay in effect. Choosing **Sem limite** on the quota row keeps the usage counter running and preserves both speed limits. Select **Seguir o PC** beside the Mbps field to remove the extra server speed limit.

**Enquanto assisto** forwards only the screen you are watching. **Nunca** opts out. Isolated servers never use volunteers. To review or record local metrics, choose **Métricas e conexão**. In isolated servers these controls appear directly under **Rede e contribuição**. Recording is off by default.

Only the owner can use **Painel P2P**. Press **Ctrl + Shift + P** to open that panel as the owner or **Minha rede** as a participant.

## Choose a profile photo

Open **Configurações → Meu perfil** and check **Compartilhar foto**. New profiles start with this switch on. A photo you saved with Manga 1.15.0 stays private until you turn it on. Choose **Adicionar foto** or **Trocar foto** and select a PNG or JPEG of up to 16 MiB and 25 megapixels.

Drag, zoom, rotate, mirror and adjust brightness or contrast. Check the square sound icon or the circular preview under **Meu perfil**. Choose **Aplicar recorte** to save the crop. Cancel to keep the previous image. The original file stays untouched.

![Adjusting a profile picture with a circular preview](https://raw.githubusercontent.com/adrianosilveira13/dTalk/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/pt-BR/guide/recorte-perfil.png)

![Profile image, sharing switch, replacement and removal controls](https://raw.githubusercontent.com/adrianosilveira13/dTalk/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/pt-BR/guide/configuracoes.png)

A server follows your Home selection until you change the image or sharing switch in that server. Use the curved arrow to follow Home again. Disable sharing to keep your photo private or use the trash icon to remove it. Connected members return to your standard avatar. Offline members learn of the change from you or another authorized member with the signed update. They may have kept earlier copies.

Authorized members with overlapping channel access receive a [verified 128 × 128 thumbnail](https://github.com/adrianosilveira13/dTalk/blob/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/windows.md#profile-photos) directly from you. It can appear next to your name in calls, chat and private conversations.

An authorized member can supply a verified thumbnail while its author is offline. Manga checks all three memberships, shared channel access, the original signature, the revision and the image digest. If no copy is available, the standard avatar appears until a source returns. Older revisions cannot replace a newer signed change or removal.

Direct photo transfer requires 1.16.0 or later. Both the helper and the recipient need 1.17.0 or later for cache exchange. Chat messages still have no image attachments.

## Manage storage

Under **Armazenamento e dados**, **Baixar fotos de perfil** controls automatic downloads and **Compartilhar fotos em cache** controls whether this PC supplies copies to other authorized members of the same server. Both start enabled. **Meu perfil → Compartilhar foto** still controls your own picture.

Open **Configurações → Armazenamento e dados → Cache**. Adjust the **256 MiB** limit and the **30 days** since last use. **Limpar cache → Confirmar limpeza** clears temporary copies while preserving your selected photos, channel backgrounds, sound uploads, identities, access and history. Manga can regenerate a thumbnail the next time it opens a profile.

![Storage use, automatic profile photo downloads and cache sharing](https://raw.githubusercontent.com/adrianosilveira13/dTalk/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/pt-BR/guide/cache.png)

**Por servidor** shows image, sound and other file sizes per server. Each server has a [separate protected index](https://github.com/adrianosilveira13/dTalk/blob/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/windows.md#storage-and-privacy). Multiple memberships can reference one encrypted object. The total counts each file once.

## Move server data

Open **Configurações → Armazenamento e dados → Pasta → Escolher pasta**. Choose a location, then select **Mover agora**. Manga verifies the copy before switching to the new folder. The [protected files](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#storage-and-privacy) remain tied to your Windows account.

## Notification sounds

Open **Configurações → Sons e avisos** to [preview or mute the eight sounds](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#notification-sounds). The notification volume starts at 50% and is independent of your call volume. You can set a default at Home and choose different settings in each server.

Manga refreshes five sound files for joining, leaving and switching the microphone on or off. Both entry alerts use the same recording, with separate switches. Joining with the mic on plays just the entry alert. Only you hear your own microphone changes and incoming private messages. Everyone in the call hears broadcasts start and end. Manga plays the built-in recordings on your PC.

## Quick audio controls

Right-click the microphone or headphones next to your profile to open the [audio menus](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#quick-audio-controls). You can also focus either button and press **Shift + F10**. The central call controls still have arrows beside both icons.

- **Microphone** — Select an input device, switch voice profiles and check the level while speaking.
- **Headphones** — Choose a playback device and adjust the combined volume of voices and game audio.

Each slider starts at 100% and ranges from 0% to 200%. Double-click to reset it. Select **Configurações de voz** to open more options. Clicking the microphone or headphones icon still toggles mute or deafen.

## Navigate and set up voice

Hover over a server to see its name or right-click for options. In a server, click the gear next to the headphones for **Configurações**. At **Início**, click your avatar to set defaults. Press **Ctrl + F** to [search settings](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#settings). Changes save automatically.

- **Perfil de voz** — [Choose a voice profile](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#voice-profiles). **Voz focada** combines echo cancellation, noise isolation and automatic gain. **Entrada direta** bypasses processing. **Personalizado** lets you switch each effect independently.
- **Atalhos → Apertar para falar** — Enable [push-to-talk](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#push-to-talk) and hold **F6** to speak. Choose another key or a side mouse button if your game uses F6.

## Reduce wind during a call

If one person has wind hitting their microphone, right-click their name under **Membros** and enable [**Reduzir vento**](https://github.com/adrianosilveira13/dTalk/blob/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/windows.md#wind-from-one-participant). The filter affects only their voice on your PC. It starts off and resets when that person disconnects. The sender can be on an older version.

![Local volume and wind reduction for one participant](https://raw.githubusercontent.com/adrianosilveira13/dTalk/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/pt-BR/guide/vento.png)

If the noise comes from your microphone, turn on **Isolamento de ruídos**. **Voz focada** enables it by default. The filter adapts to low-frequency rumble during gusts. Moving the microphone out of the airflow can help if the sound is distorted.

## Try microphone noise isolation

Mute the microphone and keep sound on. Open **Configurações → Microfone** and choose **Testar**. Speak for a few seconds, then choose **Concluir → Ouvir**. Toggle isolation during playback to [compare the same recording](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#microphone-noise-isolation).

The installer includes the model. Processing runs on your PC. Other voices, including TV dialogue, can still be audible.

## Verify a download

Use the SHA-256 digest in the release to check whether a downloaded file arrived intact. In PowerShell, replace the example file name with the one you downloaded.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Manga-Setup-X.Y.Z-x64.exe
```

If the digest differs, discard the file. A checksum alone cannot establish who published a build. Follow the signature verification steps in the release notes. The application uses the Ed25519 signature in `windows-x64.json` to verify the expected product, version, size and SHA-256 digest before installing an update. See [how updates are verified](https://github.com/adrianosilveira13/dTalk/blob/main/docs/updates.md#how-an-update-is-verified).

## For developers

Implementations of dTalk choose their own distribution channels. If you fork the client, use your own application identifier, release location and signing keys. Protocol compatibility does not require accepting updates from this repository.

Report suspected vulnerabilities [privately to the maintainers](https://github.com/adrianosilveira13/dTalk/security/advisories/new). Keep invitation codes, private keys, saved identities and personal chat history out of public reports.
