<p align="center">
  <img src="https://raw.githubusercontent.com/Pi-in-Go/pig-music/main/assets/card.webp" alt="pig-music — PiG Piglet" width="100%">
</p>

# pig-music

[![CI](https://github.com/Pi-in-Go/pig-music/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Pi-in-Go/pig-music/actions/workflows/ci.yml)

Standalone [PiG](https://github.com/Pi-in-Go/PiG) Piglet for the pig-music player: `/music` (or `alt+m`) opens a full-screen YouTube Music player that keeps playing while it is hidden. `yt-dlp` resolves tracks and a detached `mpv` plays them. Nothing starts until you type `/music` or press `alt+m`.

The Package lives in [`Pi-in-Go/pigpen`](https://github.com/Pi-in-Go/pigpen/tree/main/components/pig-music/README.md); this Piglet only selects it and fuses it into a Binary. Built for `PiG 0.9.6` against `Pi-in-Go/PiG` commit `6815f23d4601e255972e07a11c15347d7f618311`.

## Build

Requires Go 1.26+ and a `pig` binary built from a git checkout of the PiG source.

```sh
PIG_HOME="$(mktemp -d)" PIG_SOURCE_ROOT=<pig git checkout> \
  pig piglet build piglets/pig-music/piglet.yaml --format binary --targets <os>/<arch> --out ./pig-music
./pig-music --version
```

Or validate the manifest before building:

```sh
pig piglet validate piglets/pig-music/piglet.yaml
```

## Layout

```text
piglets/pig-music/   Piglet manifest selecting the pinned pig-music Package from Pi-in-Go/pigpen
```

## License

Licensed under [MIT](LICENSE).
