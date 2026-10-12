# Stream Deck integration

The compatible plugin is maintained in
[dahjin/kenku-fm-stream-deck](https://github.com/dahjin/kenku-fm-stream-deck).
Version 1.1 adds controls for this fork's version 2 Remote API while retaining
the original version 1 actions.

## Requirements

- Kenku FM 1.9 or newer for scenes, tags, sound groups, library selectors, and
  playlist stop.
- Stream Deck 6.4 or newer.
- Kenku FM Remote running under **Settings > Remote**.

## Connect the plugin

1. Download the `.streamDeckPlugin` file from the plugin's
   [Releases page](https://github.com/dahjin/kenku-fm-stream-deck/releases) or a
   successful [Actions run](https://github.com/dahjin/kenku-fm-stream-deck/actions/workflows/build.yml).
2. Open the downloaded file to install it in Stream Deck.
3. Start Kenku FM Remote. Its default address is `127.0.0.1` and its default
   port is `3333`.
4. Add a Kenku FM action to a Stream Deck button and enter the same address and
   port in its property inspector.
5. Choose a playlist, track, soundboard, sound, scene tab, tag, or sound group
   from the selector provided by that action.

The plugin listens to `/v2/events` so titles and active states update without
waiting for the older polling interval. Legacy Play Playlist, Control Playlist,
and Play Soundboard actions fall back to `/v1` when necessary.

The Remote server has no authentication. Keep it on `127.0.0.1` unless every
device with access to the selected network interface is trusted.
