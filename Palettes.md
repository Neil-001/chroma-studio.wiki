**Palettes** stores ordered block lists and provides tools to create, inspect, and use them.

![The Medieval preset with its entries, weights, and toolbar.](images/palettes.png)

## Palette list and entries

The left-hand list shows palettes above **Presets**, each with its block count and a strip of its colours. Each colour's width follows its weight. The search field filters palettes and presets by name and tags. Every search word must match, regardless of case. The list says **No palettes match** when there are no matches. A hidden palette remains selected.

**New** starts an empty palette. **Rename** changes its name. Palette names must be nonempty and unique, ignoring case. **Delete** shows the palette’s name and block count before removing the palette and its file. **Cancel** has focus when the confirmation opens, so Enter keeps the palette. **Import** reads a [[share string, palette card, or JSON file|Sharing palettes]]. **Share** copies a share string and can save a palette card. **Copy** makes an editable copy.

The ten presets are Medieval, Gothic, Rustic wood, Modern clean, Desert, Nether, End, Ocean, Cherry, and Industrial. The header marks presets **Read-only** when there is room for the badge. **Copy to edit** in the header and **Copy** below the list make editable copies.

The header shows the palette's name and, when space permits, its block count. Each entry shows its icon, name, state properties, colour, weight, and share. Share is the entry's weight as a percentage of the total. Row arrows change the entry's order. The weight field changes its weight, and the remove button deletes it. Preset weights appear as plain numbers. Weights start at 1, and the spinner allows 1 to 999. The wheel scrolls the list unless a weight field has focus. In a mixed wall or WorldEdit pattern, weight 3 makes a block occur about three times as often as weight 1.

**Tags** accepts comma-separated tags, and **Notes** accepts free text. Hovering over a field shows its full contents. Edits save automatically. Names, tags, and notes can be any length. Unknown blocks remain in a palette for use in a game that has them. Exports omit and report those blocks.

**+** on a **Match** result adds a block. Adding a block while a preset is selected starts an editable palette. See [[Sharing palettes]] for the saved files.

### Replace missing blocks

![Suggested replacements for four missing blocks.](images/palettes-missing.png)

A palette can contain blocks that your game doesn't have, for example after a mod is removed. A line above the entries counts them. **Replace…** beside it suggests the closest blocks your game has.

Each button steps through up to six blocks and **Keep as it is**. The dialog shows six missing blocks at a time. Nothing changes until you press **Replace**. The replacement keeps the entry's weight. If the palette already has that block, the weights are added together.

A block that Minecraft has renamed comes first. The others are the closest in colour, and they keep a shape such as stairs or a door. Share strings and palettes last saved before 1.4.0 have no colours for missing blocks, so their suggestions go by name.

## Generate

**Generate** starts with the **Match** target’s colour. Enter six hex digits, such as `#FF8800`, to use another colour. **In hand** selects the held block’s colour. **Harmony** selects the harmony, and **Colours** selects the number of colours, six by default. Lightness varies around the seed automatically. There is no separate lightness ramp control.

The preview shows the blocks **Generate** will save, ordered by hue, with their colours. Hovering over a block shows its name. **Generate** saves those blocks. **Cancel** closes the dialog without saving.

| Harmony | Hues used |
|---|---|
| Similar | The seed and nearby hues, 15° either side |
| Analogous | The seed and hues 30° either side |
| Complementary | The seed and its opposite |
| Split complementary | The seed and hues 150° and 210° away |
| Triadic | Three hues 120° apart |
| Tetradic | The seed and hues 60°, 180°, and 240° away |
| Square | Four hues 90° apart |
| Monochromatic | The same hue at different lightnesses |

**Random** selects a random colour and harmony and updates the preview. It makes small random hue changes on each use. It does not save until **Generate** is pressed.

**Generate** chooses blocks that pass every **Match** filter, as [[Gradient]] does. If none pass, the preview says so and **Generate** is disabled. **Generate** and **Image** rank eligible blocks using the face, viewing distance, biome, colour difference, and shading settings. **Side** uses **North** in these tools. **Any** compares candidate faces but uses **Top** for a held block's colour. Each block ID appears at most once, so the result can contain fewer blocks than requested.

## Capture

**Capture** closes the window and starts corner selection. **Pick a block’s colour**, bound to **X** by default, selects the first corner and the opposite corner of a box. An outline shows the box while aiming, a blue outline marks the first corner, and the top prompt shows its size. When no block is targeted, the prompt says so and the corner is your block position.

When capture finishes, **Palettes** opens on the new palette. The confirmation appears after the window closes. It gives the box size and the key that opens the window again.

Capture counts block states in loaded chunks inside the inclusive box, excluding air. It keeps the twelve most common by default. **Captured blocks** in **Settings** allows 1 to 64. Weights express relative frequency rather than raw counts. Capture lists a block once however it is turned, and counts both halves of a door or bed as one block. States that look different, such as a lit furnace, stay separate.

**Escape**, leaving the world, or changing dimension cancels capture. Reopening **Palettes** and pressing **Capture** again also cancels it. Capture works in survival without operator rights. The maximum box volume is 4,000,000 blocks.

`/chroma capture x1 y1 z1 x2 y2 z2` accepts six absolute integer coordinates.

## Image

**Image** accepts a file path in **File**, and **Browse…** opens a file picker. Supported formats are PNG, JPEG, GIF, and BMP. The path field also works when the system dialog does not open.

Image groups the main colours in pixels that are at least half opaque. **Palette size** starts at six and allows 2 to 32. Image uses every active [[Match]] filter, like **Generate** and [[Gradient]]. The dialog shows the number of active filters. If no blocks qualify, the filters can be adjusted in **Match**.

The preview shows the image and its matched blocks. Each swatch pairs the image colour on the left with the block colour on the right. Each row rates the match as **Close**, **Fair**, or **Loose**. Hovering over a row or strip colour shows both hex values and the colour difference, ΔE. The list scrolls to show more matches.

The palette name starts as the file name and can be edited before **Create palette**. The button is enabled when the dialog shows a valid preview. If the image cannot be read, the file field turns red and the dialog explains why.

On Linux, system dialogs for image and palette imports on 26.2, 1.21.11, and 1.21.1 need a dialog program such as `zenity` or `kdialog`. The path fields work on every version.

## Analyse

![Analyse's lightness strip and findings for the Medieval palette.](images/palettes-analyse.png)

**Analyse** replaces the entries with the palette's blocks, darkest first, and a card for each finding. Hovering over a block shows its name. Analyse checks for darks, highlights, lightness gaps, a hue harmony, chroma balance, an accent, and texture variety. It also reports palettes with fewer than three or more than twelve entries.

Hovering over a finding dims unrelated blocks. Findings about darks, highlights, or the accent show the block concerned, an arrow, and a suggested colour. A line says whether to go lighter or darker. **Find blocks** opens **Match** with the suggested colour and a suitable filter. It does not edit the palette. Size findings have no suggested colour or **Find blocks** button.

**Show on Explore** outlines the palette's blocks on [[Explore]]. **Back** or **Escape** returns to the entries. Analyse treats each entry equally, regardless of weight.

## Diorama

**Diorama** replaces the entries with a small house or a wall built from the palette. Clicking the layout button selects the next layout, and right-clicking selects the previous one. It starts on **House**. **Reroll** changes the arrangement.

**Export** opens the export dialog with the current layout and arrangement. Keeping its dimensions reproduces what you see. **Back** or **Escape** returns to the entries.

### House

![The Medieval palette built as a house, with the block for each part on the right.](images/palettes-house.png)

**House** is 11 blocks wide, 10 high, and 9 deep, and always appears in 3D. Chroma Studio picks a block for the walls, frame, roof, base, windows, and door. Heavier weights are more likely to become the walls. Similar blocks mix into the walls and base. The roof uses the material's stairs and slabs if it has them.

The list beside the house names the parts. Clicking a part uses the next suitable block, and right-clicking uses the previous one. **Shift**-clicking returns to the automatic choice. Choices save with the palette, except on a preset.

A house needs at least one full block. The windows use plain glass if the palette has none. The doorway stays empty if no block in the palette has a matching door.

### Walls

![The Medieval palette as a flat wall of noise clusters, with each block's share.](images/palettes-wall.png)

The other three layouts make a 16 by 9 wall, one block deep. **Noise clusters** groups similar blocks in patches. **Height gradient** follows palette order from bottom to top. **Random dither** mixes blocks throughout the wall. All three respect weights.

**Flat** tiles the selected face textures. **3D** draws the block models. Dragging the 3D view turns the wall or house with the cursor. Dragging down shows more of its top, and dragging right shows more of its left side. Double-clicking returns it to the starting angle.

The legend lists each block's share of the wall, largest first. Hovering over a legend entry in either view shows its name, share, and block count. In **Flat** view, hovering over a wall tile outlines all tiles of that block and dims the others.

The 3D view uses orthographic projection by default, with far blocks as large as near blocks. **Diorama projection** in [[Settings]] offers **Perspective**, with a 50° field of view. Perspective draws near blocks larger and far blocks smaller. The wall sits further back to keep its near end visible. The flat view does not change.

## Toolbar actions

**Export** opens [[Export and Litematica]]. **WorldEdit** opens the [[WorldEdit]] command builder. **Hotbar** opens [[Hotbar fill]] with **Fill** and **Undo**. On Fabric with Axiom, **Axiom script** makes a script for Axiom's Script Brush from the palette. See [[Axiom]].

When the toolbar does not fit on one row, it wraps into two rows of labelled buttons. If two rows do not fit, it shows only icons. Hovering over an icon shows its name. With no palette selected, or an empty palette, the entries area identifies tools that need one. Inapplicable controls remain visible with tooltips explaining why.
