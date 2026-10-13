# Getting started

## Install a build

Tagged fork builds are available from
[GitHub Releases](https://github.com/dahjin/kenku-fm/releases). Builds for the
latest `main` and feature branches are available from the **Artifacts** section
of a successful [build workflow run](https://github.com/dahjin/kenku-fm/actions/workflows/build-fork.yaml).

Choose the package for your system:

- Linux x64 ZIP, Debian (`.deb`), or RPM (`.rpm`) package.
- Windows x64 Squirrel installer (`.exe`).
- macOS ZIP for Intel or Apple Silicon.

These fork packages are unsigned. Your operating system may ask you to confirm
that you trust the downloaded application.

## Build on Arch Linux

Install Node.js 22 through `nvm`, Yarn 1, and the `zip` package, then build:

```bash
cd ~/kenku-fm
nvm install 22
nvm use 22
npm install --global yarn@1.22.22
sudo pacman -S zip

unset ELECTRON_RUN_AS_NODE
yarn install --frozen-lockfile
yarn make:linux
```

The Linux ZIP is written beneath `out/make/zip/linux/x64/`.

For development, use `yarn start`. Run the full feature and type checks with
`yarn check:ci`.

## Configure Discord and local playback

Kenku FM can play through **This Computer** without connecting a bot. To send
audio to Discord, create a Discord application and bot, enter its token under
**Settings > Discord**, connect it, and select a voice channel.

The **Share current song on Discord bot** switch controls whether playlist
track titles appear as the bot's Listening activity. See
[Discord Now Playing](Discord-Now-Playing) for its privacy and playback rules.

## Enable remote control

Open **Settings > Remote**, keep the default address `127.0.0.1` unless LAN
access is intentional, and select **Start Remote**. The default port is `3333`.

Continue with [Stream Deck integration](Stream-Deck-Integration) or the
[Remote API reference](Remote-API).
