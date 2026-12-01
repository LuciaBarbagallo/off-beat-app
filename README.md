# Off-beat app

Live at https://luciabarbagallo.github.io/off-beat-app/

A soundtrack for today's weather and how you feel. Version one (MVP) of the Off-beat wellbeing companion. It is not a medical tool.

## What it does

1. Gets your local forecast from your phone's location (GPS). There is no typed town: if location is off, the page explains how to allow it, offers Try again, and you can still choose music.
2. Asks how you're feeling: Tired, Flat, Calm, Restless or Fine.
3. Asks what you want from music: Lift my mood, Make me more active, Match my mood or Help me reflect.
4. Optionally takes a few favourite styles of music ("Your sounds").
5. Suggests three of 16 curated playlists, each opening in Spotify or Apple Music.

Choices are remembered on your device only. Location is used once and never stored. No accounts, no tracking.

## Running it

It's a single file, `index.html`, with no build step. Open it in a browser, or publish it with GitHub Pages.
Location needs the page to be served over HTTPS (GitHub Pages does this). Opened as a local file, most browsers won't share location.

## Install it on your phone

Off-beat is an installable web app: no app store needed.

- **iPhone (Safari):** open the site, tap Share, then "Add to Home Screen".
- **Android (Chrome):** open the site and tap "Install Off-beat" at the bottom of the page, or use the browser menu's "Install app".

Once installed it opens full-screen from its own icon. The app itself works offline; the weather needs a connection.

Files: `manifest.webmanifest` (name, colours, icons), `sw.js` (offline support; change `VERSION` in it whenever you update the app so phones pick up the new version), and `icons/`.

## Playlists

The catalogue is the `PLAYLISTS` list near the top of the script in `index.html`. Each entry has an intention (`i`), the weather it suits (`w`), the moods it suits (`m`) and a search phrase (`q`).

For now the buttons open a search for public playlists matching that phrase. To pin an exact public playlist, add its share link as `spotify: 'https://open.spotify.com/playlist/...'` and/or `apple: 'https://music.apple.com/...'` on that entry.

## Weather

Forecasts come from [Open-Meteo](https://open-meteo.com/) (no key needed; free for non-commercial use with attribution). If the service can't be reached, the page shows a clearly labelled sample forecast.

## Product requirements

See the Off-beat PRD: Weather × Mood × Music.
