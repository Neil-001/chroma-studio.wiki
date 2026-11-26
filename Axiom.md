With [Axiom](https://modrinth.com/mod/axiom), the building editor, Chroma Studio adds five tools to Axiom's editor, copies palettes and gradients as Script Brush scripts, and fills Axiom's hotbars. This needs Chroma Studio 1.3.0 on Minecraft 26.3 with Fabric.

![The palette brush's preview of a stone house recoloured into the Desert palette, keeping its shading. The outlined blocks change on Apply.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/palette-brush-house-desert.png)

The tools change blocks only when you use them, and only through Axiom. Each stroke or Apply is one entry in Axiom's history, Axiom's undo takes it back, and Axiom's permissions and server checks decide whether it's allowed. The rest of Chroma Studio still places nothing.

## Install

Put Chroma Studio, Axiom and Fabric API in the same Fabric instance's `mods` folder. Chroma Studio 1.3.0 was made with Axiom 6.1.5. Axiom has no NeoForge release, so on NeoForge, and on Fabric without Axiom, Chroma Studio shows none of the Axiom controls, settings or commands. If Axiom is installed but its version isn't supported, or the tools stop after an error, the controls stay and are greyed out with the reason.

Chroma Studio adds nothing on the server. To use Axiom's editor there, the server needs what Axiom itself needs.

## Using the tools

Open Axiom's editor. Chroma's five tools are the last five in its Tools window, each with its own icon. Hover one for its name. A tool's options show under Tool Options.

| Tool | What it does | Changes blocks |
|---|---|---|
| Chroma palette brush | Recolours a build into a palette keeping its shading, or scatters a palette | Yes |
| Chroma gradient | Lays a gradient across a build between two ends | Yes |
| Chroma shade brush | Turns blocks a shade darker or lighter | Yes |
| Chroma build sampler | Turns a build into a palette | No |
| Chroma eyedropper | Makes a block's colour the Match target | No |

Use a tool with Axiom's use-tool button, the right mouse button unless you rebound it. A brush shows its stroke while you hold the button and sends it when you let go. A tool with Apply shows its result in the world first, with the blocks it covers outlined, and changes nothing until you press Apply or Axiom's confirm key. Cancel, or Axiom's delete key, clears the preview.

The panels of the three tools that change blocks end the same way: a line on the tool masks, one status line, and the buttons. The status line says what to do next, what will change, or, after a change, how many blocks changed. Hover it for details, such as how many blocks a mask keeps out.

A stroke or Apply changes exactly what you saw, or nothing. When you let go or press Apply, the tool works the change out again from the world, its options and the tool masks as they are then, and sends it only if the result is the same. If not, nothing changes and the status line says why, such as the blocks or options having changed, or you having left the editor partway. Use the tool again for a fresh preview.

Leaving the editor or picking another tool drops a stroke and hides a preview. The preview comes back when you return to the tool, unless Axiom's option to clear a tool when swapping is on. Changing world or dimension clears it. If another tool's preview is showing, as Axiom's Text tool's can, a Chroma preview can't show: finish or cancel that tool first.

The tools wait for Chroma Studio to finish reading the blocks' colours, which takes a moment after you join a world or change resource packs.

## Palette brush

![The palette brush outlines a house, previews its new colours, and recolours it. Undo restores the original blocks.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/palette-brush-whole-build-recolour.gif)

Choose a palette, then a mode.

**Recolour** gives each block the brush touches a block of the palette in the same shape. Stairs stay stairs with the same facing and half, and the same goes for slabs, walls, fences, doors and trapdoors. Glass becomes one of the palette's see-through blocks, so windows stay windows. A block stays as it is when the palette has no block of its shape. With Keep shading, a block the palette already has stays too.

To recolour a whole build at once, tick **Whole build**. Pointing at a build outlines all of it. Right-click any block of the build, and it shows recoloured in the world. The status line counts the blocks that change. Hover it to see how many stay because the palette already has them. Press Apply to send it. Right-click another block to choose another build.

| Control | Choices | What it does |
|---|---|---|
| Whole build | Off | Recolour only. Recolours the whole build you right-click, with a preview and Apply. |
| Radius | 0 to 16, starting at 4 | The brush's size. Greyed out with Whole build. |
| From | This build, Any block but the ground, or a palette | Which blocks change, and what sets the shading. |
| Match | Keep shading or Closest colour | How each block chooses its palette block. |

From:

- **This build**, the default, changes the blocks joined to the one you use the tool on. A build ends at the ground and at loose blocks such as grass and torches. Its darkest and lightest blocks set the range the palette is spread over. Open **Build materials** to see the build's blocks from darkest to lightest.
- **Any block but the ground** changes any block the brush can recolour except the ground, such as grass, dirt and bedrock, shaded against every block in the game. A small palette then keeps fewer distinct blocks than with This build.
- **A palette**, such as one you [sampled](#build-sampler) from the build, changes only the blocks it lists and their stairs, slabs and other shapes, on any build the brush reaches.

Match:

- **Keep shading** hands the build's shades, darkest to lightest, to the palette's blocks in order, so the build's light and dark parts stay light and dark. The build's main material goes to one of the palette's main blocks. When the palette already has the main material, the other materials keep their difference from it, so a grey trim stays grey.
- **Closest colour** gives each block the palette block nearest in colour. With a small palette, much of a build can become one block.

**Scatter** paints the palette's blocks at random inside the brush, each as often as its weight says, into air too unless a [tool mask](#tool-masks) limits it. It places whole blocks: stairs and slabs go in as their material's full block, and blocks with none, such as lanterns and flowers, are left out, as are blocks that fall or hold items. The panel lists what it left out. Leaves go in persistent, so they don't decay.

What the palette brush never changes:

- Air and liquids, in Recolour.
- Blocks that hold items or text, such as chests and signs.
- In Scatter, blocks you put something in, such as a potted plant, and either half of a door or tall plant.
- A block with water in it, unless its new block keeps the water.

A door changes as a whole. Where the brush reaches one half, the other half changes too, and if a tool mask or the edge of the build keeps one half out, neither changes.

A build bigger than 100,000 blocks takes only the part nearest where you clicked. The brush remembers its palette, mode, From, Match, radius and Whole build between sessions.

## Gradient tool

![The gradient tool previews a gradient across a wall, swaps the ends, then applies and undoes the change.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/gradient-tool-two-ends.gif)

Choose a gradient: the one on the [[Gradient]] tab now, or one you saved there. Right-click the block where the gradient starts, then the block where it ends. Each block of the build takes the step for where it sits along the line between the two ends. The result shows in the world, and Apply sends it. Right-click another block to move the nearer end there, and press **Swap ends** to run the gradient the other way. The steps along the top of the panel show which end comes next, and the strip under the list shows the steps from start to end in the order they'll be painted.

The Gradient tab's gradient shows in the list once you've opened that tab this session. **Open Gradient tab** opens that tab to make or change one. A gradient with fewer than two blocks the tool can use is marked in the list and can't be applied. Steps that aren't full blocks, or that this game lacks, are left out, and the panel says how many.

With both ends set, the panel says how many blocks will change, how many already have their step's block, and how long the gradient is. Hover the **(?)** after the count for more, such as whether it runs straight. After Apply, Undo in Axiom puts the blocks back.

| Control | Choices | What it does |
|---|---|---|
| Blend between steps | 0 to 100%, starting at 75% | How far neighbouring steps fade into each other. 0% gives hard bands. |
| Reach from the line | 1 to 64 blocks, starting at 16 | How far from the line between the ends a block can be and still change. |
| Only the first block's material | On | Changes only the material of the block you started on, with its stairs, slabs and walls. Off, the gradient also takes the ground and other materials joined to the build. |

With Only the first block's material, start on the build, not the ground. The gradient spreads through that material from every block of it on the straight line between the ends, so a band of trim across a wall doesn't cut the wall off. A part of that material that reaches the line only through another material stays as it is, and so does a build beyond a gap in the line. Blocks like the first are its material in every shape, such as stone bricks with their stairs, slabs and walls, and a glass with its pane.

When the two ends are nearly in line, within about 20° of straight across or straight up, the gradient runs straight, so its bands lie square to the build. Ends further off line keep the slant. Blocks past either end stay as they are.

Stairs, slabs, walls, fences, fence gates and trapdoors take their step's block in the same shape. When the step's material has no such shape, as concrete has no stairs, the shape comes from the block of that shape closest in colour. A glass pane changes only in a gradient of glass. Doors, blocks that hold items, and waterlogged blocks whose new block can't keep the water stay as they are.

The blend scatters the next step's blocks in a fixed pattern, so the same build, ends and settings always give the same blocks. A build bigger than 100,000 blocks takes only the part nearest the start. The tool's choices last for the game session.

## Shade brush

![The shade brush darkens stone bricks. Undo restores the wall.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/shade-brush-wall.gif)

Each block the brush touches becomes its next shade darker or lighter: a block close to it in hue and texture, mined with the same tool. Stone bricks darken to tuff bricks, then deepslate bricks, and lighten to polished andesite, then smooth stone. Brushing again steps again. Brushing the other way usually steps back. A plain block never turns mossy, cracked, chiseled or infested. Stairs, slabs, walls and fences keep their shape, facing and half.

Point at a block to see it under Pointed block, beside the block it becomes or why it stays. Last stroke below it counts the blocks your last stroke changed.

| Control | Choices | What it does |
|---|---|---|
| Darker or Lighter | Darker | The way each stroke shades. |
| Radius | 0 to 16, starting at 3 | The brush's size. |
| Shade step | 1 to 5, starting at 3 | How far each stroke shades. A small step stays closest to the block's own colour and texture. |
| Coverage | 10 to 100%, starting at 100% | The share of blocks under the brush a stroke changes. Below 100%, strokes blend like an airbrush. |
| Palette | Any building block, or one of your palettes | The blocks it may use. A palette keeps the shading to your build's materials. |
| Block shapes | All | The shapes it changes: Block, Slab, Stairs, Wall, Fence and Fence gate. |

Any building block means plain blocks from the Building blocks and Coloured blocks tabs, without lights, storage blocks such as blocks of iron or coal, copper that weathers, blocks that fall, and chiseled blocks. With Palette set to one of your palettes, a step goes to the palette's next block that way, however far, as long as the hue stays close: with Desert, sandstone darkens to yellow terracotta.

The brush leaves these as they are: air, liquids, the ground, see-through blocks, doors, trapdoors, blocks that hold items, and full blocks that face a way, such as logs, pillars and glazed terracotta. It also leaves a block with no shade close enough that way, and a waterlogged block whose shade can't keep the water. The tool's choices last for the game session.

## Build sampler

![The build sampler with Whole build: a right-click on a tower lists the build's 914 blocks of 11 kinds, Save as palette keeps them, and Open in Chroma Studio shows the new palette.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/build-sampler-to-palette.gif)

The sampler turns a build into a weighted palette. It never changes a block.

Choose **Brush** and sweep over the blocks you want, or **Whole build** and right-click a build to take every block joined to it. Each block counts once, however often you pass over it. Radius goes from 0 to 16, starting at 3. Whole build never spreads into the ground or plants. With Brush, tick Include the ground and plants to count them too. A build bigger than 100,000 blocks adds only the part nearest where you clicked.

Stairs, slabs, walls and other shapes count as their material's full block. Air, liquids and blocks that hold items or text never count.

The panel lists the sample, most common first, with each block's count and share. The list keeps its order while you hold the button and sorts again when you let go. Hover a block in the list to show where it is in the world. Untick a block, or click its name, to leave it out of the palette. It stays in the list, greyed, and shows red in the world until you tick it again or press Clear.

Type a name and press **Save as palette**. Each block's weight is its count, scaled down to fit when a block was counted more than 999 times, and every block keeps at least 1, so a rare accent isn't lost. Saving never replaces a palette: a name already in use gets another. **Open in Chroma Studio** saves first if needed and shows the palette on the [[Palettes]] tab. Clear empties the sample and keeps what you saved. Undo, which appears after Clear, brings the sample back until you sample again.

The sample stays while you switch tools. In another world or dimension, it starts over with the first block you sample there.

## Eyedropper tool

Point at a block. **Under the pointer** shows its name, the face you’re pointing at and that face’s average colour. An outline marks the block in the world.

Right-click to set the face colour as the Match target and copy its hex code. **Picked colour** shows the swatch and up to three other materials that pass your Match filters. Use **Copy hex** to copy the code again, or **Find matches in Chroma Studio** to open Match with this pick.

Select any of the last five colours under **Recent picks** to use it again.

## Tool masks

The palette brush, the gradient tool and the shade brush keep to Axiom's tool masks, as Axiom's own brushes do. Set a mask under Tool Masks in Axiom's menu bar, such as only air or only existing blocks. With a selection, the tools change only blocks inside it.

Axiom applies tool masks only while its Tool Masks window is open, docked or minimised. The line above each panel's status says whether they're on. While the window is closed, only the selection limits the tools.

The tools never ignore a mask. If Chroma Studio can't read the masks, or a mask fails during a stroke or Apply, nothing changes and the status line says why. While the window is open:

- A Lua mask script with an error stops the tools. Fix the script, or close the error under Tool Masks.
- A Lua mask script that doesn't compile stops the tools too, though Axiom's own brushes then go unmasked. Fix the script, or use the Mask tab.
- An invalid expression on the Mask tab makes Axiom keep the last mask that worked, and the tools do the same.

Axiom doesn't tell a tool when a mask changes, so a preview isn't redrawn then, but Apply checks the masks again. The shade brush's preview says when a mask keeps the block you point at out. It can't ask a Lua mask before the stroke, so under one the preview says the block changes if the mask's script allows it.

Axiom gives each run of a mask its own noise seed. A mask script that uses `getSimplexNoise` or `getVoronoiEdgeNoise` needs a seed of its own as the fourth argument, such as `getSimplexNoise(x*0.7, y*0.7, z*0.7, 42) > 0.5`. Without one it can answer differently each time it's checked, and the tools then refuse the stroke.

## Chroma Studio's window in the editor

Open Chroma Studio's window in Axiom's editor and the window leaves the editor first, as Axiom's own key does, since the editor's 3D view is too small for it. Close the window and the editor comes back, with your selection, tool, views and camera as they were. It doesn't come back if you left creative mode, opened another screen or opened the editor yourself in between. If it doesn't come back, press Axiom's editor key.

In the editor, X reads the block under the mouse, since the editor hides the crosshair. See [[Eyedropper and screen picker]].

## Axiom's active block in Match

The Axiom button in Match's hex row makes Axiom's active block, the one its tools paint with, the Match target. Axiom says which block is active only while its editor is open, so the button takes the last active block seen there, and its tooltip names it. Until you've opened the editor this session, it is greyed out. `/chroma axiom block` does the same and opens Match.

## Script Brush scripts

![The Axiom script dialog for the Medieval palette: Mode, From and Match, what the script changes, its length against the server limit with what to do about it, and the rules below a line.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/script-dialog.png)

Axiom's Script Brush runs a small script for each block it touches. Press **Axiom script** in the Palettes toolbar or along the bottom of the Gradient tab, choose the options, and press Copy. Then open the Script Brush in Axiom's editor and paste the script into it.

For a palette:

| Control | Choices | What it does |
|---|---|---|
| Mode | Recolour or Scatter | As the palette brush's Recolour and Scatter. |
| From | Any block but the ground, or a palette | Recolour only. Which blocks change. |
| Match | Keep shading or Closest colour | Recolour only. As in the palette brush. |

For a gradient, **Along** chooses the axis, x, y or z. The gradient starts where you stand when you copy it, two blocks to a step. In the Script Brush, Bottom and Top move its ends on y, from -64 to 319, and Length sets its length on x or z, running the other way when negative. Blend, from 0 to 2, mixes neighbouring steps at their edges. Beyond its ends, the script keeps painting its first or last step.

Paint air lets a script fill air and cave air. It starts off for a gradient and on for a scatter. Axiom's Script Brush never runs a script on void air, so void air stays empty.

A script leaves alone the blocks its tool would. A gradient script also leaves stairs, slabs, walls, the ground, plants and blocks with a facing, such as glazed terracotta, as a script can't reshape a block. Within the brush, it paints every solid full block it doesn't leave alone, logs included, on any build. A script can't see Axiom's tool masks, so when a mask cuts a door in two, a recolour script still changes both halves.

The dialog says what the script changes and how long it is, then lists the rules it follows below a line. Scroll through the details if the list is too long to fit. Two limits:

- **Servers.** A server can refuse a script over 1,000 characters, as it counts them, from a player without permission to import blocks. Every scatter and gradient script is longer, and so are most recolour scripts. When a script is over, the dialog shows its length in orange with what to do instead. A From palette sampled from your build makes a recolour script much shorter. The palette brush and the gradient tool have no such limit.
- **Clipboard.** A script over 40 KB is too long to copy safely, so Copy is greyed out. Choose a From palette or a smaller palette.

`/chroma axiom recolour <palette>`, `remap "<from palette>" <to palette>`, `scatter <palette>` and `gradient <x|y|z> <saved gradient>` copy the same scripts. Recolour and remap use Keep shading. See [[Keys and commands]].

## Hotbar fills into Axiom's hotbars

A hotbar fill can put a palette or gradient's blocks past the ninth into the Axiom hotbars after the one you hold, nine to each. Turn on Axiom hotbars under Overflow in the fill dialog, or in [[Settings]]. See [[Hotbar fill]].

![The fill dialog for a 25-block palette with Axiom hotbars on: 9 blocks to the hotbar and 16 to Axiom hotbars 2 to 3.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/hotbar-fill-axiom.png)

## Import an exported schematic

[[Export|Export and Litematica]] a palette or gradient as `.litematic`, then in Axiom's editor choose File > Import Schematic. The export dialog says so below the saved path. Axiom puts the schematic on its clipboard to place with its own tools and undo.

## Limits

- The Axiom features need Minecraft 26.3 with Fabric. The other Minecraft lines don't have them.
- They were tested only with Axiom 6.1.5, and not on a multiplayer server. Chroma Studio reaches some parts of Axiom outside its public interface: the hotbars, leaving and returning to the editor, the tool masks and the tools' icons. Each part can fail on its own in another Axiom version: the hotbars and the editor's state turn off with a reason, the tools change nothing while the masks can't be read, and the icons fall back to Axiom's pencil or show another icon. If the tools can't be added at all, every Axiom feature is off for the session and a message says so.
- On a slow server, the editor might not come back after the window closes. Press Axiom's editor key then.
- If Axiom's hotbars stop taking changes partway through a fill and Chroma Studio can't put them back, some slots stay changed. The message names up to three of them, the log lists them all, and Undo puts them back once Axiom's hotbars take changes again. See [[Hotbar fill]].
- Some shade steps go only one way. With Any building block, sandstone and cut sandstone have no darker step, and terracotta and pink terracotta both darken to red terracotta. Steps between concrete and terracotta can swap one for the other, as few blocks share their hues.
