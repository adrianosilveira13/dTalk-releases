# Manga changelog

## [2.4.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v2.4.0) · 2026-12-22

This update is available on Windows and Linux. Mac stays on [2.3.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v2.3.0).

Publish folders or multiple files with a title and description, choose what to download, and use the same transfers in private conversations. Verified downloads now seed automatically until stopped. Private groups can deliver pending messages through other members. Reply threads open beside the chat, the emoji and attachment menus stay inside it, and the contact name opens conversation details. [Privacy and review status](https://github.com/adrianosilveira13/dTalk/blob/v2.4.0/docs/protocol/chat.md#limits-and-pending-review)

## [2.3.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v2.3.0) · 2026-12-22

Each server has a file hub with seed and peer counts, verified transfers, a queue and resumable downloads. You can choose whether to keep seeding a completed file. The Soundboard lets you trim and preview up to 60 seconds of a longer recording before adding it. Playback controls stay on the tiles. [Source changes](https://github.com/adrianosilveira13/dTalk/compare/v2.2.0...v2.3.0)

## [2.2.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v2.2.0) · 2026-12-21

Follow threads, search across conversations, share attachments and send voice messages. Private history stays on each participant’s device with an option to clear it. Private groups have three to ten members. [Source changes](https://github.com/adrianosilveira13/dTalk/compare/v2.1.0...v2.2.0)

## [2.1.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v2.1.0) · 2026-12-20

Switch servers and control call audio from the room. The Mac app adds native controls and in-app updates. Each Soundboard user can pause and resume their most recent sound.

## [2.0.2](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v2.0.2) · 2026-12-20

Windows recognizes update history from earlier signing keys. The first experimental Apple Silicon package is available for macOS 14 or newer.

## [2.0.1](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v2.0.1) · 2026-12-19

Eight palettes apply across the desktop. Server owners can select a photo or symbol. Linux adds signed in-app updates.

## [2.0.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v2.0.0) · 2026-12-19

Manga 2 introduces the new desktop and dTalk Draft 2. Groups moving from 1.x need to upgrade together and replace old invitation codes.

## [1.20.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.20.0) · 2026-12-19

Manga comes to Linux x86-64. Windows 1.19.0 and older require a manual update to start using the new signing key.

## [1.19.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.19.0) · 2026-12-18

**Choose a different background for each voice channel.** Click the image icon beside **Convidar**. Pick a built-in scene, import a PNG, JPEG or WebP image, or select up to 12 slides. Your choices stay on this PC, separate for each server and channel.

The image fills the call area. A translucent card keeps the participants and call controls together over a blurred part of the image. You can adjust the brightness, set the slide interval, pause the slideshow or change slides manually. Slides pause while you watch a shared screen.

- The **Soundboard** opens just above the waveform button, including when the window is maximized. **Volume dos efeitos** controls all effects. **Este som** adjusts only the selected sound. Each slider runs from 0% to 200%. Double-click to reset it to 100%.
- Right-click a name or avatar and turn on **Silenciar efeitos sonoros**. This mutes effects triggered by that person on your PC. You can still hear their voice and shared screen. You can change the setting even when they are offline.
- Click a tile for a private preview. Choose **Tocar na chamada** to play it for others in the same voice channel. Each listener needs Manga 1.19.0 or later and a local copy of the sound. The server owner can manage playback permissions using the shield button.
- Manga downloads the library when you connect. An authorized member can supply a verified copy while the uploader is offline. You can turn automatic downloads and sharing on or off separately in **Armazenamento e dados → Cache**.

Manga 1.18.0 can still exchange library entries, download sounds directly from their uploader and play private previews. Call playback and sharing cached sounds require 1.19.0 or later.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/1f2917a88a131660ff7bf085c348097f73914b93...28c0355aef3d217d27db9879d13231f4705bd7f6) · [Voice backgrounds](https://github.com/adrianosilveira13/dTalk/blob/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/windows.md#voice-channel-backgrounds) · [Soundboard](https://github.com/adrianosilveira13/dTalk/blob/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/windows.md#soundboard) · [Protocol](https://github.com/adrianosilveira13/dTalk/blob/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/protocol/sessions.md#optional-soundboard) · [Test results in Portuguese](https://github.com/adrianosilveira13/dTalk/blob/28c0355aef3d217d27db9879d13231f4705bd7f6/docs/pt-BR/validacao.md)

## [1.18.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.18.0) · 2026-12-18

**Build a sound library with your server.** Join a voice channel and click the waveform next to screen sharing to open the **Soundboard**. Everyone can create categories and add sounds. Only the uploader can delete a sound, even when the server owner edits its name or icon.

- **Uploads.** Use **+** beside the tabs to create a category. Select **Adicionar** for a WAV, MP3 or OGG (Vorbis or Opus) of up to one minute and 128 MiB. Choose an emoji or crop a photo for the tile.
- **Private playback.** Click a tile to listen on this PC, click again to pause, and click once more to resume. Drag on the waveform to seek. Selecting a different tile cancels the previous sound, even during a pause. The next time you select it, playback starts at the beginning.
- **Ownership.** The owner can allow members to edit names, categories and icons through the shield button. Editing someone else’s sound requires their client to be online to sign the change. The original uploader keeps sole deletion rights.
- **Photo editor.** Drag, zoom, rotate, mirror and adjust brightness or contrast. Check the square sound icon or the circular preview under **Meu perfil**. Choose **Aplicar recorte** to save the crop. Cancel to keep the previous image. The original file stays untouched.

The library requires Manga 1.18.0 or later on both devices and access to a common channel. A first download requires the uploader to be online. A verified local copy can play from the cache. Previews play only on your PC. We tested voice, chat and direct profile photos with 1.16.0 and 1.17.0.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/03c1d0f552e5ecb335ada5498a6b0c4b47b4af46...1f2917a88a131660ff7bf085c348097f73914b93) · [Soundboard](https://github.com/adrianosilveira13/dTalk/blob/1f2917a88a131660ff7bf085c348097f73914b93/docs/windows.md#soundboard) · [Profile photos](https://github.com/adrianosilveira13/dTalk/blob/1f2917a88a131660ff7bf085c348097f73914b93/docs/windows.md#profile-photos) · [Protocol](https://github.com/adrianosilveira13/dTalk/blob/1f2917a88a131660ff7bf085c348097f73914b93/docs/protocol/sessions.md#optional-soundboard) · [Test results in Portuguese](https://github.com/adrianosilveira13/dTalk/blob/1f2917a88a131660ff7bf085c348097f73914b93/docs/pt-BR/validacao.md)

## [1.17.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.17.0) · 2026-12-18

**Your microphone now turns on by default when you join a voice call.** Opening a server or reading chat alone does not start microphone capture. If you mute yourself and return to the same call, you stay muted.

- **Microphone on entry.** Look for **Microfone ligado** in green or **Microfone silenciado** in red next to the participant count. Click the indicator or press **Ctrl + Shift + M** to toggle the microphone. Click **Entrada em 0%** to adjust a silent input. Push-to-talk, deafening and a private mic test still prevent automatic capture. If the input fails, Manga mutes the microphone and shows how to try again.
- **Call sounds.** Manga refreshes five sound files for joining, leaving and switching the microphone on or off. Both entry alerts use the same recording, with separate switches. Joining with the mic on plays just the entry alert.
- **Offline profile photos.** An authorized member can supply a verified thumbnail while its author is offline. Manga checks all three memberships, shared channel access, the original signature, the revision and the image digest. If no copy is available, the standard avatar appears until a source returns. Older revisions cannot replace a newer signed change or removal.
- **Cache controls.** Under **Armazenamento e dados**, **Baixar fotos de perfil** controls automatic downloads and **Compartilhar fotos em cache** controls whether this PC supplies copies to other authorized members of the same server. Both start enabled. **Meu perfil → Compartilhar foto** still controls your own picture.

Manga 1.16.0 and 1.17.0 can exchange voice, messages and direct profile photos. Both the helper and the recipient need 1.17.0 or later for cache exchange. Each person needs to update their own client for the new microphone default.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/2fec30f0f753c4244cada363187af6a60600d541...03c1d0f552e5ecb335ada5498a6b0c4b47b4af46) · [Voice and audio](https://github.com/adrianosilveira13/dTalk/blob/03c1d0f552e5ecb335ada5498a6b0c4b47b4af46/docs/windows.md#quick-audio-controls) · [Profile photos](https://github.com/adrianosilveira13/dTalk/blob/03c1d0f552e5ecb335ada5498a6b0c4b47b4af46/docs/windows.md#profile-photos) · [Cache exchange](https://github.com/adrianosilveira13/dTalk/blob/03c1d0f552e5ecb335ada5498a6b0c4b47b4af46/docs/protocol/sessions.md#optional-profile-photo-cache-exchange)

## [1.16.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.16.0) · 2026-12-18

- **Wind from one person.** Right-click their name under **Membros** and turn on **Reduzir vento**. Only their voice changes on your PC. The filter works with older senders and resets when the person disconnects.
- **Wind at your microphone.** With **Isolamento de ruídos** on, Manga reduces low rumble during gusts before sending your voice. **Voz focada** includes this by default. Game audio stays unchanged.
- **Share a profile photo.** Check **Compartilhar foto** under **Meu perfil** before choosing a PNG or JPEG. New profiles start with sharing enabled. Photos saved in 1.15.0 stay private until you turn it on. You can choose a different photo or keep it private in one server.
- **Verified thumbnails.** Authorized members who share channel access can download a 128 × 128 PNG directly from its author. Manga checks the signature, server, revision and image digest. A newer change or removal takes precedence over an older image.
- **Download settings.** Turn off **Baixar fotos de perfil automaticamente** under **Armazenamento e dados** to stop new downloads on this PC. Verified copies already in your cache can still appear while the author is offline.

Manga 1.15.0 and 1.16.0 can use voice and text together. Both people need 1.16.0 or later to exchange profile photos. Earlier clients keep the standard avatar. A first download requires the author to be online. Chat messages still have no image attachments.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/0f680fb454e067163c39f38c6da91c30cb11385d...2fec30f0f753c4244cada363187af6a60600d541) · [Profile photos](https://github.com/adrianosilveira13/dTalk/blob/2fec30f0f753c4244cada363187af6a60600d541/docs/windows.md#profile-photos) · [Wind reduction](https://github.com/adrianosilveira13/dTalk/blob/2fec30f0f753c4244cada363187af6a60600d541/docs/windows.md#wind-from-one-participant) · [Protocol](https://github.com/adrianosilveira13/dTalk/blob/2fec30f0f753c4244cada363187af6a60600d541/docs/protocol/sessions.md#optional-direct-profile-photos) · [Guia em português](https://github.com/adrianosilveira13/dTalk/blob/2fec30f0f753c4244cada363187af6a60600d541/docs/pt-BR/primeiros-servidores.md)

## [1.15.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.15.0) · 2026-12-18

- **All server members.** The count under **Membros** includes offline members. A returning device keeps one entry. A channel invitation only reveals people with access to that channel. Speaker controls remain in voice channels.
- **Away status.** After five minutes of inactivity in Windows, Manga shows **Ausente**. Using any application brings you back online, even while Manga is in the tray. Disconnecting changes the status to **Offline**.
- **Local profile photos.** Open **Meu perfil → Adicionar foto** and choose a PNG or JPEG. Choose one photo at Home or override it in a server. Replace it with **Trocar foto** or use the trash button to return to the standard avatar. Photos stay on this PC in 1.15.0. Other participants still see your standard avatar.
- **Storage controls.** Open **Armazenamento e dados → Cache**. The defaults are **256 MiB** and **30 days** since last use. Change both limits or clear temporary copies without losing selected photos, invitations, server access or chat history.
- **Space per server.** **Por servidor** breaks down images, sounds and other files. Identical files count once on disk. Separate protected indexes control which files each server can use. Moving the server folder also moves the photos and cache.

Manga 1.14.0 and 1.15.0 can join the same server. Update the owner to 1.15.0 to receive the names of people who were already offline when you joined. Without that connection, Manga shows the last known list. Older clients appear online while connected. Private chats still require both people to be connected.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/a19f1efe1391a27df52eb40e7be9ffd2b9ae5341...0f680fb454e067163c39f38c6da91c30cb11385d) · [Members](https://github.com/adrianosilveira13/dTalk/blob/0f680fb454e067163c39f38c6da91c30cb11385d/docs/windows.md#channels-and-members) · [Photos](https://github.com/adrianosilveira13/dTalk/blob/0f680fb454e067163c39f38c6da91c30cb11385d/docs/windows.md#local-profile-photos) · [Storage](https://github.com/adrianosilveira13/dTalk/blob/0f680fb454e067163c39f38c6da91c30cb11385d/docs/windows.md#storage-and-privacy) · [Guia em português](https://github.com/adrianosilveira13/dTalk/blob/0f680fb454e067163c39f38c6da91c30cb11385d/docs/pt-BR/primeiros-servidores.md)

## [1.14.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.14.0) · 2026-12-18

- **Private chats inside each server.** Click an online member to send a private message while you stay in the call. Press **Ctrl + K** to open an unread or recent chat in this server and **Esc** to return to the channel.
- **A resizable sidebar.** Drag the divider between channels and members, or focus it and use the up and down arrows. Double-click to give both lists equal space. Each list scrolls independently. Manga remembers the split for each server on this PC.
- **Unread messages.** When a name scrolls out of view, click the unread badge beside **Membros** to open the conversation. Right-click a name to view the profile or adjust that person's volume.
- **Quick audio controls.** Right-click the microphone or headphones beside your profile, or focus either button and press **Shift + F10**. The central call controls keep their arrows.
- **Redesigned settings.** Settings pages follow the Windows animation preference. Under **Rede e contribuição**, open **Repasse de vídeo** to set forwarding limits or **Métricas e conexão** for diagnostics. Isolated servers show diagnostics directly.
- **Optional session quota.** New memberships start with **Sem limite** under **Cota por sessão** unless you saved a different default at Home. Existing quotas stay in effect. Removing a quota preserves the PC and server speed limits and keeps the usage counter running.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/262dd108d7b52c6284b05ccc88ba13bfd7dd6a8d...a19f1efe1391a27df52eb40e7be9ffd2b9ae5341) · [Channels and members](https://github.com/adrianosilveira13/dTalk/blob/a19f1efe1391a27df52eb40e7be9ffd2b9ae5341/docs/windows.md#channels-and-members) · [Network settings](https://github.com/adrianosilveira13/dTalk/blob/a19f1efe1391a27df52eb40e7be9ffd2b9ae5341/docs/windows.md#personal-network-settings) · [Audio controls](https://github.com/adrianosilveira13/dTalk/blob/a19f1efe1391a27df52eb40e7be9ffd2b9ae5341/docs/windows.md#quick-audio-controls) · [Update behavior](https://github.com/adrianosilveira13/dTalk/blob/a19f1efe1391a27df52eb40e7be9ffd2b9ae5341/docs/updates.md)

## [1.13.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.13.0) · 2026-12-18

- **One upload limit per PC.** Open **Configurações → Rede e contribuição → Upload total para repasse**. Manga can use up to **50%** of estimated available upload to forward other people's video across all your servers. With 40 Mbps available, a 50% setting allows 20 Mbps.
- **Choose your own limit.** Use the minus and plus buttons to adjust the percentage in five-point steps. At 75%, the same connection allows 30 Mbps. Choose **Sem limite** to remove the PC's speed ceiling or **Usar 50%** to return to the default. Manga remembers the choice on this PC.
- **Voice takes priority.** When the call slows down or packets get lost, Manga reduces or pauses forwarding. The broadcaster can serve viewers directly. As the connection recovers, the volunteer resumes gradually during the same call. This protection also works with **Sem limite** and while Manga is in the tray.
- **Your previous choices stay in effect.** Existing per-server limits still apply. Select **Seguir o PC** above a saved Mbps value to remove that extra limit. The separate data allowance starts at 1 GiB per session. **Nunca** prevents forwarding and isolated rooms never use volunteers.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/271efb6adba3de3c41ca033e7c7ed85659ed6bc5...262dd108d7b52c6284b05ccc88ba13bfd7dd6a8d) · [Network settings](https://github.com/adrianosilveira13/dTalk/blob/262dd108d7b52c6284b05ccc88ba13bfd7dd6a8d/docs/windows.md#personal-network-settings) · [Connection check and privacy](https://github.com/adrianosilveira13/dTalk/blob/262dd108d7b52c6284b05ccc88ba13bfd7dd6a8d/docs/windows.md#connection-check) · [Update behavior](https://github.com/adrianosilveira13/dTalk/blob/262dd108d7b52c6284b05ccc88ba13bfd7dd6a8d/docs/updates.md)

## [1.12.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.12.0) · 2026-12-18

- **Live previews.** Open **Transmitir tela** to compare windows or monitors. Search by application or window title and check the icon and selection summary before you start. The preview fills its card with a centered crop. The stream includes the entire source.
- **Sound starts on.** New window shares include app audio, which can include other windows of the same app. Monitor shares include PC sound and can reveal notifications. Turn off **Som do app** or **Som do PC** before sharing for silence. The microphone has its own control.
- **Quality in plain language.** Choose resolution, frame rate and **Uso de internet** alongside the gallery. **Automático** can lower video quality when upload is limited. Hover over the other choices to compare their targets in Mbps.
- **Smoother transitions.** Channels, members and room chat slide in and out. The gallery animates source changes and separates adjacent choices. Manga follows the Windows animation preference.
- **Close to the tray.** **X** and **Alt + F4** hide the window. Your call, microphone state and screen share stay active. Click the tray icon or open Manga again to return. Right-click the icon and choose **Sair do Manga** to quit and apply a scheduled update.
- **Connection check.** Open **Início → Testar conexão** to see estimates of download, upload, latency, jitter, packet loss and congestion. Missing readings appear as dashes. The results stay in memory and leave your sharing limits unchanged.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/74b8129b2ed9045cf0bacf734d9c57c713c81803...271efb6adba3de3c41ca033e7c7ed85659ed6bc5) · [Sharing gallery](https://github.com/adrianosilveira13/dTalk/blob/271efb6adba3de3c41ca033e7c7ed85659ed6bc5/docs/windows.md#choose-a-screen) · [Connection check and privacy](https://github.com/adrianosilveira13/dTalk/blob/271efb6adba3de3c41ca033e7c7ed85659ed6bc5/docs/windows.md#connection-check) · [Update behavior](https://github.com/adrianosilveira13/dTalk/blob/271efb6adba3de3c41ca033e7c7ed85659ed6bc5/docs/updates.md)

## [1.11.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.11.0) · 2026-12-17

- **Centered call cards.** Participants and shared screens stay centered under the video as you open or close chat. When the row fills up, use the arrows, mouse wheel, Home or End to reach the other cards.
- **New artwork.** A glowing mango in a starry sky now appears in the app, guide, installer and Windows icons. The new valley landscape appears on Home, in profiles and in calls.
- **Server administration.** Only the server owner can open **Painel P2P**. Manga checks the device key, so changing a display name or avatar keeps the same permissions. **Ctrl + Shift + P** opens **Minha rede** for other participants.
- **Personal controls.** Open **Configurações → Rede e contribuição** to reduce your upload limit, change your session quota or stop forwarding video. Changes take effect during the call. Home settings apply to new memberships.
- **Local metrics.** Manga saves connection metrics only when you enable recording. You can review saved sessions, export a report or delete local records. Manga never sends reports to the owner automatically.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/8fccfe4e75b2821c6587ef9b8803ccdb817a1237...74b8129b2ed9045cf0bacf734d9c57c713c81803) · [Network settings](https://github.com/adrianosilveira13/dTalk/blob/74b8129b2ed9045cf0bacf734d9c57c713c81803/docs/windows.md#personal-network-settings) · [Update behavior](https://github.com/adrianosilveira13/dTalk/blob/74b8129b2ed9045cf0bacf734d9c57c713c81803/docs/updates.md)

## [1.10.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.10.0) · 2026-12-17

- **Moxim is now Manga.** Look for the mango icon on the taskbar, in the system tray and in the Start menu. The installer upgrades the existing application in place and reuses your profile, servers, invitations, history and settings.
- **Share and watch at the same time.** Several people can share their screens in one voice channel. Each live screen has a separate **Ao vivo** card next to its publisher. Scroll below the video with the mouse wheel or use the arrows, **Home** and **End**.
- **Choose what you receive.** Join for voice only. Choose **Assistir** to receive one screen and its game audio. Switch screens or select **Parar de assistir** without leaving voice. If the selected screen ends, the call stays open and waits for your next choice.
- **Control forwarding.** On hybrid and community servers, profiles without a saved choice start with **Enquanto assisto**. This forwards only the selected screen while you watch it. Existing preferences, including **Nunca**, are preserved. Isolated servers do not use volunteer forwarding.
- **Move your server files.** In **Configurações → Armazenamento e dados**, choose **Escolher pasta** and confirm with **Mover agora**. Manga verifies the copy before switching folders. **Voltar ao padrão** moves the files back.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/d2d6a6f234e6381b3b22abd87635c79620bce342...8fccfe4e75b2821c6587ef9b8803ccdb817a1237) · [Choosing a screen](https://github.com/adrianosilveira13/dTalk/blob/8fccfe4e75b2821c6587ef9b8803ccdb817a1237/docs/windows.md#choose-a-screen) · [Update behavior](https://github.com/adrianosilveira13/dTalk/blob/8fccfe4e75b2821c6587ef9b8803ccdb817a1237/docs/updates.md)

## [1.9.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.9.0) · 2026-12-17

- When you join a voice channel, you hear your own entry sound. People already there hear a different sound. Only those who stay hear a departure.
- Muting and unmuting play a sound only for you. Everyone in the call hears a broadcast start and end. Changing video quality during a broadcast leaves these alerts silent.
- A new private message alerts only the recipient, even outside a call. Reopening a conversation, typing, editing a message or posting in a channel is silent.
- Open **Configurações → Sons e avisos** to preview sounds and switch each one on or off. All eight start enabled at **50%** volume. The notification slider is independent of microphone, voice and game levels.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/7fb62182ca35e7bae8bcaeef49e038a594bfc51d...d2d6a6f234e6381b3b22abd87635c79620bce342) · [Notification sounds](https://github.com/adrianosilveira13/dTalk/blob/d2d6a6f234e6381b3b22abd87635c79620bce342/docs/windows.md#notification-sounds) · [Update behavior](https://github.com/adrianosilveira13/dTalk/blob/d2d6a6f234e6381b3b22abd87635c79620bce342/docs/updates.md)

## [1.8.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.8.0) · 2026-12-17

- Open the arrow beside the microphone to choose an input device and voice profile, adjust the volume and watch the live input meter. Opening the menu leaves a muted microphone off.
- Use the headphones arrow to choose an output device and change playback volume. Relative playback levels for voice, game audio and individual participants stay the same.
- Input and output each start at **100%** and range from **0% to 200%**. Double-click either slider to return it to 100%. Each server remembers your choices.
- The arrows are available in the call controls and the profile bar. A click on the microphone or headphones still mutes or deafens the call. Select **Configurações de voz** in either menu to open the corresponding settings.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/5dc4d35c01432b89334525218119f9f8856bcb72...7fb62182ca35e7bae8bcaeef49e038a594bfc51d) · [Quick audio controls](https://github.com/adrianosilveira13/dTalk/blob/7fb62182ca35e7bae8bcaeef49e038a594bfc51d/docs/windows.md#quick-audio-controls) · [Update behavior](https://github.com/adrianosilveira13/dTalk/blob/7fb62182ca35e7bae8bcaeef49e038a594bfc51d/docs/updates.md)

## [1.7.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.7.0) · 2026-12-17

- The compact sidebar shows server initials, unread messages and the active call. Hover to see a name and short ID. Right-click for server options.
- Open **Configurações** with the gear next to the headphones. You can change your microphone settings without leaving the call.
- **Voz focada** combines echo cancellation, noise isolation and automatic gain by default. **Entrada direta** bypasses the three effects. **Personalizado** remembers your choices for each effect. Existing servers with isolation turned off start in **Entrada direta**.
- Optional push-to-talk works while a game has focus. Hold **F6** to speak and release to mute. You can choose a different key or a side mouse button.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/6b22c29879184ad1c2e24809f290b4fb319d5f16...5dc4d35c01432b89334525218119f9f8856bcb72) · [Voice profiles](https://github.com/adrianosilveira13/dTalk/blob/5dc4d35c01432b89334525218119f9f8856bcb72/docs/windows.md#voice-profiles) · [Push-to-talk](https://github.com/adrianosilveira13/dTalk/blob/5dc4d35c01432b89334525218119f9f8856bcb72/docs/windows.md#push-to-talk) · [Update behavior](https://github.com/adrianosilveira13/dTalk/blob/5dc4d35c01432b89334525218119f9f8856bcb72/docs/updates.md)

## [1.6.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.6.0) · 2026-12-17

- Open **Configurações** and search the six sections with **Ctrl + F**. Search works with or without Portuguese accents, even at the minimum window size.
- Adjust the microphone, isolation, output and voice or game volume during a call. Change broadcast quality, encoder and cursor visibility while sharing. Video can pause briefly while the encoder restarts. Voice stays connected.
- Edits save automatically. Set defaults at **Início** and customize them per server. **Usar padrão do Moxim** restores just the open media section. Switching the microphone preserves mute.
- Starting with this client, **Reiniciar e atualizar** ends the current call and broadcast, installs the verified update and reopens Moxim. Downloading, postponing or choosing **Atualizar ao sair** leaves the call running.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/4fe0b213530ee1f3c4e29547ddae9a8627fca93b...6b22c29879184ad1c2e24809f290b4fb319d5f16) · [Settings](https://github.com/adrianosilveira13/dTalk/blob/6b22c29879184ad1c2e24809f290b4fb319d5f16/docs/windows.md#settings) · [Update behavior](https://github.com/adrianosilveira13/dTalk/blob/6b22c29879184ad1c2e24809f290b4fb319d5f16/docs/updates.md)

## [1.5.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.5.0) · 2026-12-17

- Microphone noise isolation is on by default. It reduces fan, wind, keyboard and mouse noise before voice transmission. The microphone still starts muted.
- Switch isolation on or off while talking. The change takes effect without rejoining the call. Choose an app default or save a different setting for a server.
- Record up to eight seconds in memory, watch the input meter and compare the same phrase with and without isolation. The sample stays on the PC and is cleared when you discard it or leave the tab.
- RNNoise starts immediately while the bundled low-latency DeepFilterNet3 model loads in the background. The lighter filter takes over when processing is too slow. Game audio and incoming voices stay separate.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/94f4558f0f3f39a6389badcb8a8a47f5acabcaaf...4fe0b213530ee1f3c4e29547ddae9a8627fca93b) · [Microphone controls](https://github.com/adrianosilveira13/dTalk/blob/4fe0b213530ee1f3c4e29547ddae9a8627fca93b/docs/windows.md#microphone-noise-isolation)

## [1.4.2](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.4.2) · 2026-12-17

- New Windows installations open directly on the home screen with automatic updates enabled. The first-run question is gone.
- Moxim keeps your saved preference, including manual mode. If the preference file is damaged, background checks stay off.
- Scheduled checks wait for calls, connection setup and screen capture to finish. Downloads run in the background. An update that finishes during a call waits for normal exit.
- Moxim picks up a completed download even when you close the window just before the screen refreshes. You can still postpone installation or request a restart.
- The installer and Portuguese guide explain the default and where to change it.

[Source changes](https://github.com/adrianosilveira13/dTalk/compare/2559b20cc25369018db9a51f1fb0126ead07ba1a...94f4558f0f3f39a6389badcb8a8a47f5acabcaaf) · [How updates work](https://github.com/adrianosilveira13/dTalk/blob/94f4558f0f3f39a6389badcb8a8a47f5acabcaaf/docs/updates.md)

## [1.4.0](https://github.com/adrianosilveira13/dTalk-releases/releases/tag/v1.4.0)

The first Moxim release introduced the new Windows client name and signed updates through GitHub Releases.
