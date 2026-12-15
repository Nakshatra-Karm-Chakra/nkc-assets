# nkc-assets

Audio for the Nakshatra Karm Chakra app's Bhakti section.

- **Audio files** live as GitHub Release assets, one release per group: `audio-mantra`, `audio-chalisa`,
  `audio-aarti`, `audio-stotra`, `audio-bhajan`, `audio-puja`, `audio-planets`, `audio-life`,
  `audio-festival`, `audio-instrumental`, `audio-band-style`. No audio is committed to git.
- **Format:** AAC in .m4a, 160 kbps, 44.1 kHz stereo, faststart.
- **Logical path:** `<type>/<deity-or-situation>/<id>.m4a`. Release assets are flat, so the asset name is the path
  with `/` replaced by `__`. `manifest.json` maps each track to its path and download URL.
- **Multi-part songs** list their parts in order under `parts[]` (each with its own URL); `url` is then null.
- **Tiers:** `main` is the current take; `low` with `tag: "band-style"` is an older band-style take kept for reference.
- `lyricsBy`: `ours` = sung with the exact traditional / written words; `flow` = the generator changed the words.

Manifest: https://raw.githubusercontent.com/Nakshatra-Karm-Chakra/nkc-assets/main/manifest.json
