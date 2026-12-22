**Export** writes a palette as a schematic. Litematica can load it as a selected placement.

**Export** is available in **Palettes** and **Gradient**. **Export** in **Diorama** opens the dialog with the displayed house or wall. Saving a file does not require creative mode, operator rights, or Litematica.

**Layout** selects the next layout on a click and the previous layout on a right-click. The preview shows the layout in the palette's colours and gives its size in blocks. Hovering over a preview block shows its name. A house appears from the front. **Reroll** changes the random arrangement for **Noise clusters**, **Height gradient**, **Random dither**, and **House**. A layout's automatic size displays **auto**. Inapplicable settings display `—`.

## Formats and layouts

`.litematic` is for Litematica and Forgematica. Its metadata contains the palette name, your player name as author, and the share string as description. `.nbt` is a vanilla structure file. Both preserve block-state properties. Neither contains entities, inventories, or other block-entity data.

| Layout | What it writes |
|---|---|
| **Strip** | One block per entry, in palette order |
| **Wall** | One column per entry, three blocks high by default |
| **Patch grid** | One square per entry, 3 by 3 by default, in reading order from the top left |
| **Noise clusters** | A wall of clustered blocks, mixed by weight |
| **Height gradient** | A wall in palette order from bottom to top, with weights setting the shares |
| **Random dither** | A wall of randomly mixed blocks, by weight |
| **House** | A small house, 11 blocks wide, 10 high, and 9 deep. See [[Palettes|Palettes#house]]. |

Every layout except **House** is an upright wall, one block deep. Width runs east and height runs upward. **Noise clusters**, **Height gradient**, and **Random dither** start at 16 by 9. **Height** and **Width** allow up to 256 where applicable. **Patch size** allows 1 to 16. **Gap** adds one block of air between entries in **Strip**, **Wall**, and **Patch grid**. It does not apply to the mixed walls. **House** has a fixed size and no gap.

Weights affect the three mixed walls and the house. **Strip**, **Wall**, and **Patch grid** give each entry the same space.

The exporter omits unknown blocks, invalid states, entries past a layout's 256-block limit, and entries that a house has no place for. It reports the omissions. If no blocks resolve, it writes no file. Vanilla structure blocks have a smaller 48-block loading limit.

In `.nbt`, gap cells are omitted. Loading the structure does not clear existing blocks in its gaps.

## Files

The **Export folder** setting takes priority. A relative path starts in the game folder. When the setting is empty, files go to Litematica's configured schematics folder if available. Otherwise, they go to `<game>/schematics/`.

Names look like `chroma-castle-wall.litematic`. Spaces and punctuation in a palette name become hyphens. If the name exists, the next file is `chroma-castle-wall-2.litematic`, then `-3`. Export never silently overwrites a file.

## Load a vanilla structure

Vanilla does not search Chroma Studio's export folder. For a singleplayer world, an exported vanilla structure loads from `<game>/saves/<world>/generated/minecraft/structure/`. The folders can be created if needed. For example, a structure block in **Load** mode can load `chroma-castle-wall.nbt` there as `minecraft:chroma-castle-wall`.

On a server, the file belongs in the server world's corresponding folder. Loading structures requires permission to use structure blocks. The structure must fit the vanilla 48-block size limit.

## Litematica and Forgematica

**Export and place** writes a `.litematic` and loads it into Litematica as a selected schematic placement. Litematica's tools can move the placement. The default origin is the block you look at within reach, or your position if none is in reach. The **Litematica placement** setting also offers **Where you stand**.

The placement does not put blocks into the world. Litematica provides tools for building or pasting.

Fabric uses Litematica with MaLiLib. NeoForge uses Forgematica with MaFgLib. The integration is the same on every supported Minecraft line. The installed releases must match the Minecraft line.

**Export and place** is disabled without Litematica or Forgematica, for `.nbt`, or outside a world. The dialog explains why below the buttons. If loading fails, Chroma Studio reports the error and keeps the exported file. Litematica's menus can also load a file.

## Axiom

After a `.litematic` export on Fabric with the Axiom integration available, the export dialog shows **File > Import Schematic** below the saved path. Axiom reads `.litematic` files. Axiom's tools place the schematic and provide undo. See [[Axiom]].

## Commands

```
	/chroma export chroma1:stone,andesite/Castle wall litematic
	/chroma export "chroma1:stone,andesite/My wall" patch_grid nbt
	/chroma export chroma1:stone,andesite/Castle strip litematic place
	/chroma place chroma-castle-strip
```

`/chroma place` searches the export folder and accepts a file name with or without its extension. [[Keys and commands]] describes export options and quoting rules. Commands use the default wall height or mixed-wall size. The dialog allows other dimensions.
