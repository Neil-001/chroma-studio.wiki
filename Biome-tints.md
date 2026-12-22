Biome controls compare grass, leaves, water, and other tinted blocks in a chosen location.

A green corner on a result's icon marks a texture the game tints. A tint can also depend on block state, such as redstone power, rather than biome.

The default [[Match]] filters leave out leaves, plants, and water, which aren't full blocks, and grass blocks, which change by themselves. **All kinds** adds the first group. Turning off **Changes** under **Leave out** adds grass blocks.

| Match control | What it uses |
|---|---|
| **Here** | Your position in the world, including Minecraft's biome blending |
| **Chosen** | One biome selected from the world's registry |
| **All** | Your position for matching, plus each tinted result's range across biomes |

The biome button opens the picker from any mode and switches to **Chosen**. The picker shows biome names and grass and leaf colours. It opens at the current biome and accepts names or IDs, such as `minecraft:swamp`, in search. Modded biomes appear too. In Settings, the modes are named **Where you stand**, **Chosen**, and **All biomes**.

**All** draws a strip beneath each tinted result's name. The strip shows how its tint varies between biomes. Matching uses your position rather than the best biome or an average across biomes. A line under the results explains the strips.

## Find a biome for a block

**Find biome** compares a tinted target block's face with the last flat colour matched. It lists the five biomes that bring the face's average colour closest to that colour. The panel's first line names the block and colour. Clicking a result selects that biome in **Chosen** mode. The target can come from the item slot, eyedropper, or a command.

An eyedropper target keeps the tint at the sampled block's position. The biome control changes candidate blocks, allowing a match to the sample in a different biome.

Palettes and Gradient use the biome selected in Settings. In **All biomes**, they use your position. A palette stores blocks and states without a fixed biome or sampled RGB colour.
