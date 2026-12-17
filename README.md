# Moxim for Windows

This repository is the distribution channel for **Moxim**, the Windows reference client for [dTalk](https://github.com/adrianosilveira13/dTalk), an experimental peer-to-peer protocol for voice, chat and live screen sharing.

**[Browse releases](https://github.com/adrianosilveira13/dTalk-releases/releases)** · [Build from source](https://github.com/adrianosilveira13/dTalk#build-the-windows-client) · [Report an issue](https://github.com/adrianosilveira13/dTalk/issues)

**No Moxim installer has been published yet.** The [source repository](https://github.com/adrianosilveira13/dTalk) contains the protocol, libraries, examples and reference client together.

## Choose a download

When a build is available, open its release and select `Moxim-Setup-X.Y.Z-x64.exe` under **Assets**. If you used Fluxo, read [the upgrade instructions](https://github.com/adrianosilveira13/dTalk/blob/main/docs/windows.md#upgrading-from-fluxo) first. The source archives that GitHub adds automatically contain this distribution repository. The implementation, build instructions and third-party notices live in [the source repository](https://github.com/adrianosilveira13/dTalk).

Read the release notes for the supported systems, exact source revision and upgrade instructions. The first installation requires a trusted installer. Once installed, a build with a configured key lets you enable automatic checks or check manually from **Início → Atualizações** (Home → Updates). Automatic mode installs verified downloads on exit. A restart requires an explicit request.

## Verify a download

Use the SHA-256 digest in the release to check whether a downloaded file arrived intact. In PowerShell, replace the example file name with the one you downloaded.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Moxim-Setup-X.Y.Z-x64.exe
```

If the digest differs, discard the file. A checksum alone cannot establish who published a build. Follow the signature verification steps in the release notes. The application uses the Ed25519 signature in `windows-x64.json` to verify the expected product, version, size and SHA-256 digest before installing an update. See [how updates are verified](https://github.com/adrianosilveira13/dTalk/blob/main/docs/updates.md#how-an-update-is-verified).

## For developers

Implementations of dTalk choose their own distribution channels. If you fork the client, use your own application identifier, release location and signing keys. Protocol compatibility does not require accepting updates from this repository.

Report suspected vulnerabilities [privately to the maintainers](https://github.com/adrianosilveira13/dTalk/security/advisories/new). Keep invitation codes, private keys, saved identities and personal chat history out of public reports.
