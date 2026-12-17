# Moxim for Windows

This repository is the distribution channel for **Moxim**, the Windows reference client for [dTalk](https://github.com/adrianosilveira13/dTalk), an experimental peer-to-peer protocol for voice, chat and live screen sharing.

**[Download the latest release](https://github.com/adrianosilveira13/dTalk-releases/releases/latest)** · [Changelog](CHANGELOG.md) · [Build from source](https://github.com/adrianosilveira13/dTalk#build-the-windows-client) · [Report an issue](https://github.com/adrianosilveira13/dTalk/issues)

## Install Moxim

1. Open the latest release. Under **Assets**, choose `Moxim-Setup-X.Y.Z-x64.exe` for Windows 11 x64. The application and guide are in Brazilian Portuguese. An [English walkthrough](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md) is available.
2. Verify the installer. Close Moxim or Fluxo and its guide, then run the installer. Existing Fluxo users can [upgrade in place](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#upgrading-from-fluxo) on the same Windows account.
3. Open Moxim. Starting in 1.4.2, the official installation checks GitHub automatically on startup and every six hours when idle. Verified updates install when you exit. A restart requires an explicit request. Change **Atualizações automáticas** under **Início → Atualizações** (Home → Updates).

**Upgrading from 1.4.0, 1.4.2 or 1.5.0.** Let the automatic download finish, close the local guide, then close and reopen the app. For manual checks, use **Início → Atualizações → Verificar e baixar** and choose **Atualizar ao sair** to keep talking. For an immediate restart on these older clients, leave the call first. Once you have 1.6.0, **Reiniciar e atualizar** can end the call and broadcast for you, install the update and reopen Moxim.

The first installation and upgrades from earlier builds without the public key require a manual download. The application checks the signed `windows-x64.json` manifest itself. The ZIP that starts with `FFmpeg-` contains the corresponding FFmpeg sources and build instructions. You only need the installer to run Moxim.

GitHub's automatic source archives contain this distribution repository. The [dTalk source repository](https://github.com/adrianosilveira13/dTalk) contains the protocol, libraries, examples and reference client together. Each release links to the exact revision used for that installer.

## Find a setting

Open **Configurações** with the gear next to your name. Press **Ctrl + F** and try **ruido**, **volume do jogo** or **60 fps**. Settings save automatically. Set defaults from **Início** or adjust the current server during a call. See [the settings panel](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#settings) for details.

## Try microphone noise isolation

During a call, use the sliders button next to hang up and toggle **Isolamento de ruídos**. To compare your voice privately, mute the microphone, keep sound on and open **Configurações → Microfone**. Choose **Testar**, speak, then choose **Concluir → Ouvir**. Toggle isolation during playback. The [microphone guide](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#microphone-noise-isolation) explains how to save a default or a server preference.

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
