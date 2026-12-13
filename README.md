# FMLOOP for the M-VAVE FM-1

A chip band in a loop pedal. Four parts (drums, bass, chords, lead) live on the FM-1's screen as pixel creatures.
You play, press REC and keep playing: the loop closes on the bar by itself, and you stack layers on top. The chord
keys light up what fits, the band can play a progression with you and improvise on your loops, the song has sections
A, B and C with fills between them, and sixteen punch-in effects sit on the keys.

![FMLOOP on the FM-1](docs/card.png)

**The manual is [fmloop/README.md](fmloop/README.md)**: the first minute, every control, the sounds, the band and
its styles, and what changed in each version.

## Install

- On [The Firmware Hub](https://thefirmwarehub.com/): FMLOOP's card, **Install**, in Chrome or Edge with the FM-1 on
  USB. Or take the `.fwsc` from this repository's newest release.
- To leave it: install any other firmware the same way (the package carries the update loader), or the hub's
  **Back to the official firmware**.
- FMLOOP keeps its song and its arp bank in its own flash. It does not read other firmwares' projects or samples.
  From 2.2 a computer can keep them as files too, and put them back: the
  [companion page](https://evanlusky.com/fm1/companion/) (Chrome or Edge, the FM-1 on USB).
  Installing PIKOVIBE erases a song FMLOOP saved, because PIKOVIBE's app slot reaches over it.

## On the VIBE FM

FMLOOP for the VIBE FM, with a TAPE that loops IN 1, the pads, touch and a big stage, is in
[ewlusky/megamloop](https://github.com/ewlusky/megamloop) (`fmloop/vibe/`). It plays in your browser at the
[VIBE FM Playground](https://play.thefirmwarehub.com/) and in the VIBE FM plugin.

## This repository

The FM-1 edition's complete source, the same files as in ewlusky/megamloop at each release (`fmloop/`), so that the
FM-1 card and the VIBE FM entry can each have a repository of their own on the hub.

    sh fmloop/build.sh check                          # the tests that need no FM-1
    sh release.sh 2.2.1                               # the .fwsc in fmloop/out/, as a release builds it

`release.sh` fetches fm1-base, felucca-bsp, JieLi's toolchain and Python at pinned versions, each checked by hash. A
version tag (`v2.2.1`) has the hub's shared workflow run it and sign the package (`.github/workflows/release.yml`);
`ci.yml` runs the checks and the same build on every push.

Built with [fm1-base](https://github.com/charlesvestal/fm1-base) by Charles Vestal (MPL-2.0) and felucca-bsp, both
fetched at the commits `fmloop/build.sh` pins. dicebox, the dice and harmony code in `fmloop/app/db_*.h`, is mine.

## Licence

MIT, see [LICENSE](LICENSE). fm1-base and felucca-bsp keep their own licences.
