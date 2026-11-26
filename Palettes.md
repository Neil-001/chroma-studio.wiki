Palettes keeps ordered block lists and gives you tools to make, inspect and use them.

![The Medieval preset with its entries, weights and toolbar.](https://raw.githubusercontent.com/Neil-001/chroma-studio/main/listing/gallery/04-palettes.jpg)

## The list and entries

Your palettes sit above the Presets section on the left, each with its number of blocks. Type in the search field above the list to keep only the palettes and presets whose name or tags contain every word you type. Case doesn't matter. The list says No palettes match when none do. A palette the search hides stays selected.

New starts an empty palette. Rename changes its name. Each palette needs its own name, so the name dialog refuses an empty name or one another of your palettes uses, ignoring case. Delete shows the palette’s name and block count before removing it and its file. Cancel has focus when the question opens, so pressing Enter immediately keeps the palette. Import reads a [[share string or JSON file|Sharing palettes]]. Share copies a share string. Copy makes an editable copy.

The ten presets are Medieval, Gothic, Rustic wood, Modern clean, Desert, Nether, End, Ocean, Cherry and Industrial. The header marks presets Read-only when there is room for the badge. Press Copy to edit in the header, or Copy below the list, to change one.

The header above the entries shows the palette's name, with a block count when space permits. Each entry shows its icon, name, state properties, colour, weight and share. Share is the entry's weight as a percentage of the palette's total. Use the arrows at the left of a row to move it up or down, the weight field to change its weight, or the remove button at the right to delete it from the list. Preset weights show as plain numbers. Weights start at 1. The spinner allows 1 to 999. The wheel scrolls the list, so click into a weight first to change it with the wheel. A weight of 3 makes a block occur about three times as often as one with weight 1 in a mixed wall or WorldEdit pattern.

Enter tags separated by commas in Tags and anything you want to keep in Notes. Hover a field to read all of it. Edits save automatically. Names, tags and notes can be any length. Unknown blocks stay in a palette so you can bring it back to a game that has them. Exports leave those blocks out and report them.

Add blocks with + on a Match result. Adding while a preset is selected starts an editable palette. See [[Sharing palettes]] for the saved files.

## Generate

Generate starts with the Match target's colour. Type another hex colour or press In hand for the held block's colour. Choose a Harmony and a number of Colours, six by default. Generate also spreads lightness around the seed automatically. There is no separate lightness-ramp control.

The preview under the controls shows the blocks Generate will save, ordered by hue, each with its colour. Point at a block to see its name. Generate saves exactly those blocks. Cancel closes the dialog without saving.

| Harmony | Hues used |
|---|---|
| Similar | The seed and nearby hues, 15° either side |
| Analogous | The seed and hues 30° either side |
| Complementary | The seed and its opposite |
| Split complementary | The seed and hues 150° and 210° away |
| Triadic | Three hues 120° apart |
| Tetradic | The seed and hues 60°, 180° and 240° away |
| Square | Four hues 90° apart |
| Monochromatic | The same hue at different lightnesses |

Random fills in a random colour and harmony and updates the preview. It doesn't save anything until you press Generate. Small random hue changes make each Random differ.

Generate chooses only blocks that pass all of the Match tab's filters, as [[Gradient]] does. If none pass, the preview says so and Generate stays greyed out until you loosen them. Generate and Image use the settings' face, viewing distance, biome, colour difference and shading to rank eligible blocks. Side uses North in these tools. Any compares candidate faces but uses Top when reading a held block's colour. Each block id appears at most once, so the answer can have fewer blocks than requested.

## Capture

Capture closes the window. Press X on the first corner and the opposite corner of a box. An outline shows the box while you aim, a blue outline marks the first corner, and the prompt at the top shows the box's size. If you point at no block, the prompt says so and the corner is your own block position.

When the capture finishes, Palettes opens on the new palette. The confirmation waits until you close the window, and gives the box size and the key that opens it again.

Capture counts the block states in loaded chunks inside the inclusive box, leaving out air. It keeps the twelve most common by default. Captured blocks in Settings allows 1 to 64. Weights express their relative frequency, rather than their raw counts. State properties stay as placed.

Escape cancels. Leaving the world or changing dimension cancels too. You can reopen Palettes and press Capture again to cancel. Capture works in survival without operator rights. The maximum box volume is 4,000,000 blocks.

You can also give six absolute integer coordinates with `/chroma capture x1 y1 z1 x2 y2 z2`.

## Image

Image opens a file picker through Browse… or takes a file path in its File field. It accepts PNG, JPEG, GIF and BMP. Type a path if the system dialog doesn't open.

Image groups the main colours in pixels that are at least half opaque. Palette size starts at six and allows 2 to 32. Image uses every active [[Match]] filter, just like Generate and [[Gradient]]. The dialog shows the number of active filters. If no blocks qualify, loosen the filters in Match.

The preview shows the image and its matched blocks. Each swatch pairs the image colour on the left with the block colour on the right. Each row rates the match as Close, Fair or Loose. Point at a row or a colour in the strip to see both hex values and the colour difference (ΔE). Scroll the list to see more matches.

The palette name starts as the file name. You can edit it before choosing Create palette. The button becomes available when the dialog shows a valid preview. If the image cannot be read, the file field turns red and the dialog explains why.

On Linux, the system dialogs for image and palette imports on 26.2, 1.21.11 and 1.21.1 need a dialog program such as zenity or kdialog. The path fields work on every version.

## Analyse

![Analyse's lightness strip and findings for the Medieval palette.](https://raw.githubusercontent.com/Neil-001/chroma-studio/main/listing/gallery/06-analyse.jpg)

Analyse replaces the entries with the palette's blocks, darkest first, and a card for each finding. Point at a block to see its name. It looks for darks, highlights, lightness gaps, a hue harmony, chroma balance, an accent and texture variety. It also reports palettes with fewer than three or more than twelve entries.

Point at a finding to dim the blocks it isn't about. Findings about darks, highlights or the accent show the block concerned, an arrow and the suggested colour, with a line saying whether to go lighter or darker. Find blocks opens Match on the suggested colour and a suitable filter, ready for you to choose a block. It doesn't edit the palette automatically. Size findings have no suggested colour or Find blocks button.

Show on Explore outlines the palette's blocks on [[Explore]]. Back or Escape returns to the entries. Analyse treats each entry equally, regardless of its weight.

## Diorama

![The Medieval palette drawn as a 3D wall.](https://raw.githubusercontent.com/Neil-001/chroma-studio/main/listing/gallery/05-diorama.jpg)

Diorama replaces the entries with a 16 by 9 wall, one block deep. Flat tiles the selected face textures. 3D draws the block models. Drag the 3D view to turn it: the wall follows the cursor, so dragging down shows more of its top and dragging right brings its left side round. Double-click it to return to the starting angle.

The legend beside the wall lists each block's share of the wall, largest first. Point at a legend entry in either view to see its name, share and block count. In Flat view you can also point at a wall tile. All tiles of that block gain an outline and the others dim.

The 3D view is orthographic by default, with far blocks as big as near ones. Set Diorama projection to Perspective in [[Settings]] to draw near blocks bigger and far ones smaller, with a field of view of 50°. The wall sits a little further back in that view, so its near end stays in the picture. The flat view doesn't change.

Noise clusters makes patches of similar blocks. Height gradient runs through the palette order from bottom to top. Random dither mixes blocks throughout the wall. All three respect weights. Click the layout button for the next layout or right-click it for the previous one. Reroll changes the arrangement.

Export opens the export dialog with this layout and arrangement. Keep its dimensions to reproduce the wall. Back or Escape returns to the entries.

## The other toolbar actions

Export opens [[Export and Litematica]]. WorldEdit opens the [[WorldEdit]] command builder. Hotbar opens [[Hotbar fill]] with Fill and Undo. On 26.3 with Fabric and Axiom, Axiom script makes a script for Axiom's Script Brush from the palette. See [[Axiom]].

When the toolbar doesn't fit on one row, it wraps into two rows of labelled buttons. If two rows don't fit either, it shows only icons. Hover one for its name. With no palette picked, or an empty one, the entries area says which tools need one. Controls that can't apply stay visible with a tooltip explaining why.
