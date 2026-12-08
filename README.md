# Kinetic Lyrics Pulse

A personal modification of **[Kinetic Lyrics by Il-Kikkinu](https://steamcommunity.com/sharedfiles/filedetails/?id=3837239839)** for Wallpaper Engine.

The original kinetic typography, layouts, and wallpaper are Il-Kikkinu's work. Pulse extends that project; it is not an official release or an endorsement by the original author.

## Status and maintenance

This repository is intended to make the changes available for review by the original author. **Pulse has not been published to Steam Workshop.** Permission for a separate Workshop release has not yet been obtained. If the author does not respond, the plan is to keep using the wallpaper personally rather than publish it to Workshop.

This is a personal hobby modification, developed with AI assistance, not an actively maintained product. Updates may happen when I need them myself; there is no release schedule or promise to fix issues. I would welcome the original author reviewing and incorporating useful changes into Kinetic Lyrics instead of maintaining a separate version.

## What Pulse changes

- Audio-reactive edge waves, ambient contours, and a fine spectrum, with all-edge, side, or bottom placement.
- Gentle visualization alongside lyrics; stronger movement when synced lyrics are unavailable, with separate activity and sensitivity controls.
- Playback handling for track changes, delayed timeline events, seeking, pauses, and rapid lyric requests. The wallpaper waits for a timeline before positioning lyrics and attempts recovery when timeline events go stale.
- English, Russian, and Simplified Chinese interface/settings translations, with English as the default. Settings labels follow Wallpaper Engine's language. The on-wallpaper Auto option follows the browser-reported system language. Group headers remain English to avoid encoded-character display issues.
- Settings grouped into Style, Camera, Background & Colors, Lyrics & Sync, Music & Mood, Song Info & Clock, Screens, Performance, Interface, and Visualizer.
- No hardcoded personal monitor arrangement; idle clock and existing pause modes retained.

![Edge wave demonstration](docs/wave-demo.gif)

This preview uses simulated audio, not a recording of a live music player, and demonstrates one visualizer mode.

## Review or run locally

1. Download the repository ZIP from GitHub's **Code** menu and extract it.
2. In Wallpaper Engine, open the wallpaper editor and import `3837239839/index.html`. Keep it with `project.json` and `preview.gif` in the same folder.
3. Apply the local wallpaper, enable audio recording/media integration, and play music in a player supported by Wallpaper Engine.

The numeric folder name is the original Workshop item ID retained for traceability. The project is named **Kinetic Lyrics Pulse** and does not carry the original item's publishing ID.

## Known limitations

- Some players, including Yandex Music in our testing, can report a cached position of zero when the wallpaper attaches mid-song. Retrying the listener cannot manufacture a fresh player timestamp. Automatic recovery improves several cases but does not guarantee correct initial synchronization for every player.
- Lyrics depend on external providers and may be missing, incorrect, or out of sync. Network/provider failures remain possible.
- Browser tests simulate Wallpaper Engine events. They do not prove live behavior with every player, GPU, or monitor setup.
- The original preview thumbnail is retained; it is not a new Pulse-specific cover.

## Validation

With Python installed:

```sh
python -m pip install -r requirements-dev.txt
python -m playwright install chromium
python test_wallpaper.py
```

Alternatively set `BROWSER_PATH` to an installed Chromium-based browser executable. The regression suite covers playback event ordering, stale timeline protection, seeks, pause/clock behavior, visualizer modes, translation keys, and browser exceptions. Tests stub network responses and do not require a music account.

## Credits and permissions

Original wallpaper: **Il-Kikkinu**, [Kinetic Lyrics](https://steamcommunity.com/sharedfiles/filedetails/?id=3837239839).

No redistribution license was found in the downloaded original project. This repository does not claim ownership of the original work or relicense it under MIT or another open-source license. Author permission for a separate Workshop release is pending; public availability of this repository is not a grant of rights to the original code or assets.
