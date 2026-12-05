# QuoteOnQuote MobileAudioFix

A Valenced plugin for Discord on Android, built to give you more control over microphone quality, Bluetooth audio routing and voice processing — all from one integrated settings panel.

## Features

- **Audio routing:** phone speaker, Bluetooth media playback, Bluetooth headset microphone and split audio routing.
- **Pure Audio:** disables Discord noise suppression and automatic microphone gain.
- **Microphone gain:** adjustable boost from -12 to +40 dB, with limiter, soft clipper or no peak protection, plus input/output level meters.
- **Microphone EQ:** built-in presets and a customizable four-band equalizer.
- **Voice tools:** pitch shifting, hall reverb, microphone monitoring and soundboard playback.
- **Advanced audio:** force mono, experimental stereo microphone and soundboard modes, bass-filter bypass, and (v1.0.1) adjustable 8–96 kb/s bitrate targets with VBR/CBR selection.
- **Discord Voice Gain (v1.0.1):** boosts the outgoing voice and soundboard mix by 1.0×–24.0× before Opus encoding. High settings can clip.
- **Additional call controls:** speaking-indicator and displayed voice-state options.

## Screenshots

<details>
<summary>Preview the plugin interface</summary>

<p align="center">
  <img src="assets/quick-settings.webp" alt="Advanced Quote Settings in Discord's call settings" width="370">
</p>
<p align="center"><sub>Quick access to Advanced Quote Settings and Force Mono.</sub></p>

<p align="center">
  <img src="assets/advanced-settings.webp" alt="Full QuoteOnQuote MobileAudioFix settings panel" width="370">
</p>
<p align="center"><sub>Audio routing, microphone processing, gain, voice tools and live audio diagnostics.</sub></p>

</details>

## Compatibility

- Android ARM64 (`arm64-v8a`) for native audio features.
- Discord **352.6** (exact version required by the plugin manifest).
- Valenced with `valenced.api` version `>=1 <2`.
- The optional **Preserve mic low end** capture preset requires a separate root helper (0.5.4), which is not included in this release. Ordinary in-app gain is separate from that helper.

Higher bitrate and stereo modes depend on the call, device and audio route. Some changes require rejoining the call. Other Discord versions and iOS are not supported by this release.

## Installation

1. Install [Valenced](https://valenced.app/docs/installation/) for the compatible Discord version.
2. Download the versioned `QuoteOnQuote-MobileAudioFix-*.zip` plugin asset from the [latest release](../../releases/latest). Do not download the automatically generated source-code ZIP.
3. In Discord, open **Settings > Valenced > Plugins**, then tap the settings gear.
4. Under **Advanced**, choose **Install from file** and select the downloaded plugin ZIP.
5. Confirm installation, enable the plugin and reload Discord if prompted.

See the [Valenced add-on guide](https://valenced.app/docs/installing-plugins/) for details. Sideloaded plugins do not update automatically.

## Notes

- Use headphones with microphone monitoring to avoid feedback. Start with low gain to avoid clipping.
- Fake mute/deafen can change displayed states without actually stopping microphone transmission; do not rely on them for privacy.
- Native audio hooks are version-specific. If you have problems, disable the plugin and reload Discord.

## Issues

When reporting a problem, include your Android device, Android version, Discord version, Valenced version, audio route and steps to reproduce it. Remove any personal information from logs.

## Third-party licensing

The plugin includes Frida 17.27.6 (Android ARM64 Gadget). See [third-party notices](THIRD_PARTY_NOTICES.md) and the bundled license texts. This repository documents the packaged plugin; original development source and build instructions are not included. No separate license for the plugin's own code has been specified here.

## Star History

Thanks to everyone testing the plugin, sharing feedback and reporting issues. <3

<a href="https://www.star-history.com/#quoteonquote/QuoteOnQuote-MobileAudioFix&amp;Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=quoteonquote/QuoteOnQuote-MobileAudioFix&amp;type=Date&amp;theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=quoteonquote/QuoteOnQuote-MobileAudioFix&amp;type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=quoteonquote/QuoteOnQuote-MobileAudioFix&amp;type=Date" />
  </picture>
</a>

## Credits & Contributors

<p>
  <a href="https://github.com/quoteonquote"><img src="https://github.com/quoteonquote.png?size=96" width="48" alt="Quote"></a>
  <a href="https://github.com/codex"><img src="https://github.com/codex.png?size=96" width="48" alt="OpenAI Codex"></a>
</p>

- **Author & maintainer:** [Quote (QuoteOnQuote)](https://github.com/quoteonquote)
- **AI coding contributor:** [OpenAI Codex (@codex)](https://github.com/codex) — AI-assisted plugin development.
- **AI documentation contributor:** [ChatGPT](https://chatgpt.com/) — README, release preparation, repository setup and documentation improvements.

<sub>Built by Quote with help from Codex and ChatGPT. AI assistance is credited separately from human authorship and project ownership.</sub>

---

<sub>QuoteOnQuote MobileAudioFix is an independent, unofficial project. It is not affiliated with, endorsed by, or sponsored by Discord, Valenced, OpenAI or their respective developers. Client modifications may violate Discord's terms; use at your own discretion.</sub>
