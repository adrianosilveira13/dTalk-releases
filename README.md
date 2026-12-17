# Moxim for Windows

This repository is the distribution channel for **Moxim**, the Windows reference client for [dTalk](https://github.com/adrianosilveira13/dTalk), an experimental peer-to-peer protocol for voice, chat and live screen sharing.

**[Download the latest release](https://github.com/adrianosilveira13/dTalk-releases/releases/latest)** · [Changelog](CHANGELOG.md) · [Build from source](https://github.com/adrianosilveira13/dTalk#build-the-windows-client) · [Report an issue](https://github.com/adrianosilveira13/dTalk/issues)

## Install Moxim

1. Open the latest release. Under **Assets**, choose `Moxim-Setup-X.Y.Z-x64.exe` for Windows 11 x64. The application and guide are in Brazilian Portuguese. An [English walkthrough](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md) is available.
2. Verify the installer. Close Moxim or Fluxo and its guide, then run the installer. Existing Fluxo users can [upgrade in place](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#upgrading-from-fluxo) on the same Windows account.
3. Open Moxim. Starting in 1.4.2, the official installation checks GitHub automatically on startup and every six hours when idle. Verified updates install when you exit. A restart requires an explicit request. Change **Atualizações automáticas** under **Início → Atualizações** (Home → Updates).

**Upgrading to 1.9.0.** For a manual check, open **Início → Atualizações → Verificar e baixar**. Once the download finishes, close the local guide. On 1.6.0, 1.7.0 and 1.8.0, **Reiniciar e atualizar** ends the call and broadcast, installs the update and reopens Moxim. If you are on 1.4.0, 1.4.2 or 1.5.0, leave the call first for an immediate restart. To keep talking, choose **Atualizar ao sair** and exit normally when you are ready.

The first installation and upgrades from earlier builds without the public key require a manual download. The application checks the signed `windows-x64.json` manifest itself. The ZIP that starts with `FFmpeg-` contains the corresponding FFmpeg sources and build instructions. You only need the installer to run Moxim.

GitHub's automatic source archives contain this distribution repository. The [dTalk source repository](https://github.com/adrianosilveira13/dTalk) contains the protocol, libraries, examples and reference client together. Each release links to the exact revision used for that installer.

## Notification sounds

Open **Configurações → Sons e avisos** to [preview or mute the eight sounds](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#notification-sounds). The notification volume starts at 50% and is independent of your call volume. You can set a default at Home and choose different settings in each server.

You hear a different sound when you join a channel than when someone joins you. Only you hear your own microphone changes and incoming private messages. Everyone in the call hears broadcasts start and end. Moxim plays the built-in recordings on your PC.

## Quick audio controls

Use the [arrows beside the microphone and headphones](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#quick-audio-controls) in the call controls or the profile bar. Right-clicking either icon opens its menu too.

- **Microphone** — Select an input device, switch voice profiles and check the level while speaking.
- **Headphones** — Choose a playback device and adjust the combined volume of voices and game audio.

Each slider starts at 100% and ranges from 0% to 200%. Double-click to reset it. Select **Configurações de voz** to open more options. Clicking the microphone or headphones icon still toggles mute or deafen.

## Navigate and set up voice

Hover over a server to see its name or right-click for options. In a server, click the gear next to the headphones for **Configurações**. At **Início**, click your avatar to set defaults. Press **Ctrl + F** to [search settings](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#settings). Changes save automatically.

- **Perfil de voz** — [Choose a voice profile](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#voice-profiles). **Voz focada** combines echo cancellation, noise isolation and automatic gain. **Entrada direta** bypasses processing. **Personalizado** lets you switch each effect independently.
- **Atalhos → Apertar para falar** — Enable [push-to-talk](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#push-to-talk) and hold **F6** to speak. Choose another key or a side mouse button if your game uses F6.

## Try microphone noise isolation

Mute the microphone and keep sound on. Open **Configurações → Microfone** and choose **Testar**. Speak for a few seconds, then choose **Concluir → Ouvir**. Toggle isolation during playback to [compare the same recording](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#microphone-noise-isolation).

The installer includes the model. Processing runs on your PC. Other voices, including TV dialogue, can still be audible.

## Verify a download

Use the SHA-256 digest in the release to check whether a downloaded file arrived intact. In PowerShell, replace the example file name with the one you downloaded.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Moxim-Setup-X.Y.Z-x64.exe
```

If the digest differs, discard the file. A checksum alone cannot establish who published a build. Follow the signature verification steps in the release notes. The application uses the Ed25519 signature in `windows-x64.json` to verify the expected product, version, size and SHA-256 digest before installing an update. See [how updates are verified](https://github.com/adrianosilveira13/dTalk/blob/main/docs/updates.md#how-an-update-is-verified).

## For developers

Implementations of dTalk choose their own distribution channels. If you fork the client, use your own application identifier, release location and signing keys. Protocol compatibility does not require accepting updates from this repository.

Report suspected vulnerabilities [privately to the maintainers](https://github.com/adrianosilveira13/dTalk/security/advisories/new). Keep invitation codes, private keys, saved identities and personal chat history out of public reports.
