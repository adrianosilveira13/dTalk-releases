# Moxim for Windows changelog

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
