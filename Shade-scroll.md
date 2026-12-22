Hold **Z** and scroll to swap the block in your hand for a lighter or darker one.

![The shades of light blue concrete with a step of 3, 7, and 15.](images/shade-scroll-steps.png)

Scrolling up goes lighter, and scrolling down goes darker. A row above the hotbar shows the shades and outlines the current one. It has up to four shades on each side of the block you started with. Scrolling back returns to that block. The stack keeps its count.

**Scroll through shades (hold)** in the game's key binds changes the key. See [[Keys and commands]].

## Modes

**Shade scroll** in [[Settings]] has three choices:

| Choice | What scrolling does |
|---|---|
| **Lighter and darker** | Steps through shades of the held block. This is the default. |
| **Selected palette** | Steps through the blocks of the palette selected in [[Palettes]], in order. After the last block, it starts again from the first. |
| **Off** | Changes the hotbar slot as usual |

**Shade scroll step** sets how much lighter or darker each shade gets in **Lighter and darker**. It ranges from 2 to 20 out of 100, and the default is 7.

## Which blocks it picks

Shades have the same shape as the held block, so stairs stay stairs. They keep close to its hue where the game has such blocks. Every [[Match]] filter except the kind applies. With the default filters, the shades have no blocks that fall, change by themselves, or react.

Colours come from the biome and **Face** set in Match. **Side** uses North, and **Any** uses Top. For a log, **Top** compares the rings instead of the bark.

Plants, fluids, and blocks of the kind **Other** have no shades. Other blocks can have fewer than four on a side if no block is close enough. A looser filter or a different step can find more. **Selected palette** ignores the filters.

## Requirements

The shade scroll requires creative mode or operator rights. In creative mode, the block changes with each step. For operators in survival, it changes when you release the key, because the mod sends one `/item replace` command.

It refuses tools and items with a name or contents, such as a filled shulker box, because a swap would replace the whole stack. A message above the hotbar gives the reason.
