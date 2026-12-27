# Vinyl

**An iPad turntable for your Spotify library.** Hold and rotate the record to scrub a track, pull down the lid to loop it, or flip through sleeves to find the next thing to play.

[Open the web app](https://vinyl-app-spotify.vercel.app/) · [How it works](#how-it-works) · [Run locally](#run-locally)

![Vinyl on iPad: a black record with track information around its rim, the album sleeve, a tonearm, and a volume fader](docs/screenshots/turntable.jpeg)

I built Vinyl to bring the physical gestures of a record player to Spotify. It runs as a Home Screen web app on iPad and controls playback on an active Spotify device instead of streaming audio itself.

## A look around

| Cover flow | Liner notes | Artwork-driven color |
| --- | --- | --- |
| ![Cover-flow browser with a selected album and a thumbnail strip](docs/screenshots/cover-flow.jpeg) | ![Open album insert with a lyric sheet and listening stats side by side](docs/screenshots/liner-notes.jpeg) | ![Turntable styled with purple tones from the current album art](docs/screenshots/artwork-theme.jpeg) |
| Browse saved tracks and playlists like a record crate. Tap a sleeve to play. | Hold the sleeve to open lyrics and local per-track listening stats. | The sleeve, center label, and ambient background change with the track. |

## How it works

- **Gesture-driven playback.** React Native Gesture Handler and Reanimated keep disc rotation responsive while Spotify seek requests are throttled. Playback polling briefly defers to the gesture after release so a stale response doesn't snap the record back.
- **A turntable that stays in sync.** The record and tonearm reflect Spotify play/pause state. The lid controls track repeat, and the deck has a shuffle switch and a volume fader.
- **A browsable library.** The crate loads saved tracks and playlists from Spotify and fetches additional pages as needed. Cover flow makes the album art the main navigation surface.
- **Client-side integration.** Spotify sign-in uses Authorization Code with PKCE, without bundling a client secret. Lyrics come from LRCLIB, and the app caches lyrics and stores listening stats locally with AsyncStorage. Expo exports the web app as a static build for Vercel.

**Built with:** TypeScript, Expo, React Native Web, Reanimated, React Native Gesture Handler, Spotify Web API, and Vercel.

**Code tour:** [Turntable, gestures, and library](src/app/index.tsx) · [Spotify configuration](src/spotify.ts) · [Listening stats](src/hooks/useTrackStats.ts) · [Lyrics cache](src/hooks/useLyrics.ts)

## Try it on iPad

Open the [deployed app](https://vinyl-app-spotify.vercel.app/) in Safari and choose **Share → Add to Home Screen** for the standalone view. Start playback on a Spotify device before connecting Vinyl.

Spotify playback controls require Premium. The hosted app's sign-in may be limited to approved accounts under [Spotify's access rules](https://developer.spotify.com/personal/documentation/web-api/concepts/rate-limits-personal). The screenshots above show the experience without a login.

## Run locally

1. Create an app in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) and register `http://127.0.0.1:8081` as its [redirect URI](https://developer.spotify.com/personal/documentation/web-api/concepts/redirect_uri), without a trailing slash. Use an account authorized for that app.
2. Set your app's client ID and the matching redirect in `.env`:

   ```dotenv
   EXPO_PUBLIC_SPOTIFY_CLIENT_ID=your_spotify_client_id
   EXPO_PUBLIC_SPOTIFY_REDIRECT_URI=http://127.0.0.1:8081
   ```

3. Install dependencies and start Expo:

   ```sh
   npm ci
   npm run web
   ```

4. Open `http://127.0.0.1:8081` (not `localhost`), then connect Spotify.

For your own Vercel deployment, register its HTTPS origin in Spotify and set the matching environment variables in Vercel. `npm run build` exports the site to `dist/`.
