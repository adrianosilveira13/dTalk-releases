# dTalk reference client downloads

This repository hosts Windows builds and release notes for the reference client of [dTalk](https://github.com/adrianosilveira13/dTalk), an experimental peer-to-peer protocol for voice, chat and live screen sharing.

**[Browse releases](https://github.com/adrianosilveira13/dTalk-releases/releases)** · [Build from source](https://github.com/adrianosilveira13/dTalk#build-the-windows-client) · [Report an issue](https://github.com/adrianosilveira13/dTalk/issues)

## Choose a download

When a build is available, open its release and select the Windows x64 installer under **Assets**. The source archives that GitHub adds automatically contain this distribution repository. The implementation, build instructions and third-party notices live in [the source repository](https://github.com/adrianosilveira13/dTalk).

Each published build should identify its source revision, supported systems and upgrade instructions. Read the release notes before installing a preview or upgrading from a previous client.

## Verify a download

Use the SHA-256 digest in the release to check whether a downloaded file arrived intact. In PowerShell, replace the example file name with the one you downloaded.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\installer.exe
```

If the digest differs, discard the file. A checksum alone cannot establish who published a build. Follow any additional signature verification steps in the release notes.

## For developers

Implementations of dTalk choose their own distribution channels. If you fork the client, use your own application identifier, release location and signing keys. Protocol compatibility does not require accepting updates from this repository.

Report suspected vulnerabilities [privately to the maintainers](https://github.com/adrianosilveira13/dTalk/security/advisories/new). Keep invitation codes, private keys, saved identities and personal chat history out of public reports.
