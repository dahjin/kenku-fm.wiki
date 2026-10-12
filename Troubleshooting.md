# Troubleshooting

## Dolphin recognizes a drop but imports nothing

Use a current fork build and start it normally. On a Wayland session the Linux
launcher selects native Wayland so Dolphin and Electron use the same display
protocol. See [Wayland file imports](Wayland-File-Imports) for implementation
details and diagnostic flags.

The file picker remains a useful comparison: if clicking the upload area works
but dropping does not, confirm the app is the current packaged build and that
`ELECTRON_RUN_AS_NODE` is unset.

## Pause restarts a track or the timeline stops updating

Install a current fork build rather than an older output directory. Stop the
track, restart Kenku FM, and reproduce once with a newly imported local file.
When reporting the issue, include the platform, package commit shown in the
artifact name, file format, and whether crossfade markers are set.

## The Stream Deck plugin cannot connect

1. Open **Settings > Remote** in Kenku FM and select **Start Remote**.
2. Confirm the plugin uses the same address and port. Defaults are
   `127.0.0.1:3333`.
3. Open `http://127.0.0.1:3333/v2` locally. A compatible server returns its API
   version and capabilities.
4. Use Kenku FM 1.9 or newer for version 2 selectors and actions.

## A scene or tag produces no music

Playlist tag filters use AND matching: a track must contain every selected tag.
Clear the filter with **All tracks**, then add tags one at a time. Scenes also
skip deleted playlist, sound, and group references; open the scene editor to
replace missing items.

## Protected media does not play

Fork artifacts are unsigned development builds and may not provide the same
protected-media behavior as official packages. Spotify and other services can
require Widevine Verified Media Path, which is not available on Linux.

## Report a reproducible problem

Open an issue in [dahjin/kenku-fm](https://github.com/dahjin/kenku-fm/issues)
with the operating system, display protocol, app version or commit, exact steps,
and the smallest media file or configuration that demonstrates the problem.
