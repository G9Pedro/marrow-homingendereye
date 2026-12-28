# Homing Ender Eye (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Homing Ender Eye in the game](./docs/cover.webp)

![before](./docs/before.webp)

![portal](./docs/portal.webp)
<!-- /pictures -->

An eye of ender that breaks comes back, a few seconds later, in an end portal frame near you. For
Minecraft `26.4.1` with [Marrow](https://marrowmc.com), written in Blood. Server side: in
multiplayer only the server needs it.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [MarbleGateKeeper/HomingEnderEye](https://github.com/MarbleGateKeeper/HomingEnderEye)
> (commit `6fcc7a3d01b54d06014ee5b0a9b118fb69b21f23`, MIT). It is not made by, endorsed by, or affiliated with the upstream
> author or Mojang Studios. It was written new in Blood after the behaviour of the upstream mod.

## Use

Throw eyes of ender as usual. Each one that breaks is counted. In the Overworld, every five
seconds, each counted eye goes into one empty end portal frame within 64 blocks of a player. The
last eye of a ring opens the portal.

## Options

Options are in the settings screen of the mod list in singleplayer, and in
`config/homingendereye.bcfg` on a dedicated server. After editing the file,
`/marrow config reload` applies a change.

| Key | Default |
|---|---|
| `INDIVIDUAL_MODE` | `false`: any player's frames can take any broken eye. `true`: only frames near its thrower |
| `WARPING_PROBABILITY` | `100`, the chance in percent that a broken eye comes back |

## Differences to know

- An eye counts when it breaks, about four seconds after the throw, not at the throw.
- One broken eye fills one frame. The original fills every empty frame within 64 blocks once a
  single eye is waiting.
- Frames are not filled where you may not build (spawn protection, world border).
- An eye that is killed or unloaded in flight is not counted, nor is one that ends next to a player.

[`PARITY.md`](./PARITY.md) has the full comparison.

## Better than the original

- **One eye, one frame**, as the mod describes itself.
- **The chance works on every value** (the original's Fabric build treats 1 to 100 as always).
- **Changing the individual mode applies to worlds that already exist.**
- **A sound plays when a portal opens this way.**

## Install

In the Marrow launcher, or `marrow add homingendereye`.

## Status

Tested with the Marrow test host and a short fuzz run. Its in-game test, [`tests/e2e/homingendereye.json`](./tests/e2e/homingendereye.json), passes in the real Minecraft 26.4.1.

```
marrow test .
```

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream option names: MIT ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM),
  [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
