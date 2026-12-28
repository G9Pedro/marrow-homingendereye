# Parity with Homing Ender Eye

Upstream: [MarbleGateKeeper/HomingEnderEye](https://github.com/MarbleGateKeeper/HomingEnderEye),
commit `6fcc7a3d01b54d06014ee5b0a9b118fb69b21f23`, MIT.

## Features

| Upstream | Here |
|---|---|
| A thrown eye that will not drop is counted, with the chance `WARPING_PROBABILITY` | The eye is followed with `.EntityTrack`; one that ends without leaving an item is counted |
| Shared count, or one per player (`INDIVIDUAL_MODE`) | Same, saved per world |
| Every 100 ticks, frames within 64 blocks of each Overworld player are filled | Same; the blocks are read a few sections each tick, about three seconds for one player, longer when several wait |
| A completed ring makes the end portal | Same |

## Differences

| Upstream | Here | Why |
|---|---|---|
| Counted at the throw | Counted when the eye breaks | Whether an eye will drop cannot be read in flight |
| All frames in range filled while at least one eye waits (`ScanningForEndPortal.java`: `forEach` over every frame) | One frame per eye | Bug |
| Frames found through a point of interest type | Frames found by reading the blocks, only while an eye waits | A mod cannot add a point of interest |
| Spawn protection is not asked | `player_may_interact` for each frame | It is a change made for a player |
| An eye that is never seen to end is counted at the throw | Not counted | It cannot be told whether it dropped |
| An eye ending within 1.5 blocks of a player is counted | Not counted | The player may have picked the drop up already |

## Better than the original

| Upstream | Here | Proof |
|---|---|---|
| `decreaseCount` runs per frame and stops at 0 while frames go on being filled | One eye fills one frame | test "a broken eye comes back in one frame near a player" |
| Fabric compares `Math.random()` below a whole number 0 to 100 (`ConfigurationFabric.java`), so any value from 1 is always | A percentage | test "in individual mode ... a chance of zero gives none" covers 0 and 100 |
| `EnderEyeDestroyData` stores `shared` once per world | The option is followed | `read_options` |
| Portal opens silently | The portal sound plays | `open_portal` |

## Cost

With no eye in flight and none waiting, a tick only counts. While eyes wait, at most 8 chunk
sections are read per tick.
