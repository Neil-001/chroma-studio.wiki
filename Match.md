Match lists the blocks whose textures come closest to a colour or another block's face. Its filters also decide which blocks the rest of the mod picks from.

![The target controls and closest blocks in Match.](images/match-list.png)

## Target controls

The colour square controls saturation and brightness, and the hue bar controls hue. The OKLCH sliders change lightness, chroma, and hue. Their coloured parts show what your screen can display. Grey parts are outside the sRGB colour range. The picker lowers chroma when a colour needs to fit that range.

The **Colour sliders** setting replaces them with red, green, and blue sliders or HSL hue, saturation, and lightness sliders. Matching works the same either way.

Hover over a colour field to see its format. Hex takes six digits, such as `#FF8800`. RGB values range from 0 to 255. HSL uses hue from 0 to 360 and saturation and lightness from 0 to 100. With RGB or HSL sliders, the field accepts OKLCH instead. Lightness ranges from 0 to 1, chroma from 0 to 0.4, and hue from 0 to 360. An example is `0.60,.078,190`. Hover over a recent swatch for its hex code. Click the swatch to match that colour again.

The item slot selects the block in hand as the target. Scrolling over it steps through the hotbar. The slot accepts a click on the held block rather than a dragged item.

**Block** closes the window for an eyedropper sample with **X**. The window returns with the sampled face as its target. **Screen** selects a colour from the game picture. [[Eyedropper and screen picker]] explains the difference. On Fabric with Axiom, the **Axiom** button at the end of the hex row matches [[Axiom's active block|Axiom#axioms-active-block-in-match]].

**Dye…** opens a list of dyeable items in the target colour, which the first line names. Selecting an item gives it to you. This requires creative mode or operator rights. The list includes leather armour, leather horse armour, wolf armour, and items other mods put in `minecraft:dyeable`.

## Comparison controls

The face, colour difference, and biome tint buttons show their names, such as **Face: Side**, when the row has room. In longer languages they show only the value.

| Control | What it does |
|---|---|
| **Face** | **Side** selects the best of the four sides. **Any** selects the best of all six. **Top**, **Bottom**, **North**, **South**, **West**, and **East** choose one face. **Side** is the default. |
| **Colour difference** | **OKLab** is the default. **CIEDE2000**, **CIE76**, **sRGB**, and **Map colour** are also available. A smaller ΔE means a closer match. Each method uses a different scale. |
| **Viewing distance** | Chooses how much texture detail matters. The slider starts at 24 blocks away. See [[Texture and viewing distance]]. |
| **Biome tint** | **Here** uses your position. **Chosen** uses a selected biome. The biome button shows the biome and opens its list in **Chosen** mode. **All** uses your position and shows tinted blocks' ranges. See [[Biome tints]]. |
| **Shading** | Compares faces with the game's usual face darkening. It starts off. |
| **Find biome** | Finds five biomes that bring a tinted target block closest to the last flat colour you matched. |
| **List**, **Grid**, or **Mixes** | **List** shows rows. **Grid** shows texture tiles with block icons and colour differences. [Mixes](#mixes) pairs two blocks that average to the colour. |

## Filters

The kind control starts on **Block**, which lists full blocks that give no light. It also offers **All kinds**, **Slab**, **Stairs**, **Wall**, **Fence**, **Fence gate**, **Pane**, **Trapdoor**, **Door**, **Shelf**, **Carpet**, **Glass**, **Leaves**, **Plant**, **Fluid**, **Light**, and **Other**.

On 1.21 and 1.21.1, **Shelf** has no matches because those versions have no shelves. They also have no pale moss carpet. On the other supported versions, pale moss carpet counts as **Carpet**.

**Cube** lists full cubes of any kind. **Solid** lists blocks you cannot walk through. **Opaque** lists blocks you cannot see through. These start off unless their defaults change in Settings.

**More…** opens the remaining filters. Its button lights up and counts active filters, such as **More… (2)**. **Leave out** counts only when its chips differ from the defaults in Settings. The tooltip names the chips that are on.

**More…**, **Dye…**, **Find biome**, and the biome list open above the results. At least two rows remain visible below and update as settings change. **Escape** or **×** closes a panel.

| Filter | Choices |
|---|---|
| **Same texture all round** | Only blocks with the same texture on every face. Off by default. |
| **Tinted by biome** | **Any**, **Only**, or **Leave out** |
| **Creative-only blocks** | **Any**, **Only**, or **Leave out**. **Survival blocks only** in Settings starts this on **Leave out**. |
| **Light sources** | **Any**, **Only**, or **Leave out**. Unavailable while the kind is **Block**, which has no light sources. |
| **Technical blocks** | Includes blocks outside the ordinary creative tabs. It follows the **Block index** setting. |
| **Chests and banners** | Includes chests, banners, shulker boxes, and heads, whose colour is a particle-texture guess. It also includes bells, whose model only shows the support frame. It starts off. Listing all of them also requires **All kinds**, with **Reacts** off under **Leave out**. |
| **Tone** | **Any tone**, **Warm**, **Cool**, or **Neutral** |
| **Lightness** | A minimum and maximum from 0 to 1 |
| **Chroma** | A minimum and maximum from 0 to 0.4. A maximum of 0.4 removes the upper limit. |
| **Texture** | **Flat**, **Grainy**, or **Busy**. Multiple selections include each selected type. With none selected, all pass. |
| **Leave out** | Removes blocks by how they behave or look. See [Leave out](#leave-out). |
| **Mods** | Includes or excludes a mod's namespace. With none included, all namespaces can pass. |

**Reset filters** restores the defaults in Settings and clears the extra filters.

The filters apply across the mod. [[Explore]] plots only blocks that pass them. [[Gradient]], [[Shade scroll]], and **Generate** and **Image** in [[Palettes]] choose only from those blocks. Gradient shows the same kind control and its own **More…** button. Changes in either tab apply to the other. [[Resource packs and modded blocks]] explains **Technical blocks** and **Creative-only blocks**.

### Leave out

![The Leave out chips in the More… panel, with Falls, Changes, and Reacts on.](images/match-leave-out.png)

A lit chip leaves its blocks out. [[Settings]] has the default for each.

| Chip | Blocks it leaves out | Default |
|---|---|---|
| **Falls** | Blocks that fall with nothing under them, such as sand, gravel, and concrete powder | On |
| **Changes** | Blocks that age, melt, grow, or die by themselves, such as ice, grass blocks, live coral, and unwaxed copper. Waxed and oxidized copper stay. | On |
| **Reacts** | Blocks that do something when used, powered, or touched, such as note blocks, pistons, crafting tables, and slime blocks | On |
| **Gaps** | Blocks that are mostly empty space, such as chains | Off |
| **Mixed sides** | Blocks whose sides differ in colour, such as logs | Off |

An amber corner marks a listed block that has any of these traits. Its tooltip says which.

## Results

A row has the item icon, block name, differing state properties, colour difference, texture badge, kind, colour swatch, and matched face's texture. The texture shows the detail at your viewing distance. A green corner on the icon marks a block tinted by the game. Its tooltip identifies the matched face and other facts.

Blocks that look the same on the matched face share a row. **×3** after the name means three blocks share it. The row shows the plainest one, and its arrow lists the others.

The list fills the window. In a small window it still holds twelve results, which **Results at least** in Settings changes to between 3 and 60. Each block normally appears once, with its closest indexed state. **List states separately** shows those states as separate results.

| Action on a result | What happens |
|---|---|
| Click | Gives the block's item, in creative mode or with operator rights |
| Shift-click | Copies its block ID and differing state properties |
| Right-click | Adds it as a stop and opens Gradient |
| Ctrl-click, or the + button | Adds it to the current palette |
| **R** while hovering | Opens its recipe in an installed recipe viewer |
| Arrow beside the row | Opens the blocks that look the same and its material set |

The line under the results names the palette **+** adds to, or says that it starts a new one for a preset. Adding with no palette selected also starts an editable palette. When **Find blocks** in **Analyse** opens Match, that line also links back to the palette. Getting an item doesn't reproduce every state property, such as a log's placed orientation.

## Mixes

![Pairs of blocks that average to the target colour.](images/match-mixes.png)

**Mixes** pairs two blocks that average to the target colour from a distance. It can reach a colour that no single block has.

Each row shows a small wall of the pair beside the target colour, how many of each block to use, and the colour difference of their average. The mixes are 1 to 1, 2 to 1, or 3 to 1. Hovering over a row shows the average colour, the ΔE of the best single block, and the distance from which the pair reads as one colour. A single block can still be the closer match.

Mixes uses the same filters, face, and biome as the list. It pairs only blocks that are close enough to blend at the viewing distance. A greater distance allows pairs that differ more.

| Action on a mix | What happens |
|---|---|
| Click | Makes a palette of the two blocks, with the mix as their weights |
| Shift-click | Copies a [[WorldEdit]] pattern |

## Material sets

![Cherry planks with the other cherry blocks below the result.](images/match-material-set.png)

Below any blocks that look the same, the arrow opens related blocks, such as a material's slab, stairs, wall, fence, or log. **Make a palette of these blocks** creates and selects a new palette named after the material, such as Cherry.

The mod groups sets by block names and a table of common exceptions. Modded blocks can join a set when their IDs follow those names.
