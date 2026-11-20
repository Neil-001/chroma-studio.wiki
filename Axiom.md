Since Chroma Studio 1.3.0, on Minecraft 26.3 with Fabric, Chroma works with [Axiom](https://modrinth.com/mod/axiom), the building editor. It adds five tools to Axiom's editor, copies palettes and gradients as Script Brush scripts, and can fill Axiom's hotbars.

![The palette brush's preview of a stone house recoloured into the Desert palette, keeping its shading. The outlined blocks change on Apply.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/palette-brush-house-desert.png)

Chroma still places nothing by itself. Its tools in Axiom's editor change blocks only when you use them, and only through Axiom. Each stroke or Apply is one step in Axiom's history, Axiom's undo takes it back, and Axiom's permissions and server checks decide whether it's allowed. Everything else in Chroma Studio works as before.

## Install

Put Chroma Studio and Axiom in the same Fabric instance's `mods` folder, with Fabric API. Chroma Studio 1.3.0 was made with Axiom 6.1.5 for Minecraft 26.3. Axiom has no NeoForge release, so on NeoForge the Axiom controls stay greyed out with "Needs the Axiom mod, which is made for Fabric only."

Without Axiom, the Axiom controls are greyed out with "Needs the Axiom mod, which isn't installed."

To use Axiom's editor on a server, the server needs what Axiom itself needs. Chroma Studio adds nothing on the server.

## Chroma's tools in Axiom's editor

Open Axiom's editor and look in its Tools window. Chroma's five tools sit at the end of the list, the ones that change blocks first, each with its own icon: a scribble with a pencil for the palette brush, two twisted strands for the gradient, a framed picture for the shade brush, a hand for the build sampler and a marker pen for the eyedropper. Hover one to read its name. With an Axiom version whose tool list Chroma Studio doesn't know, they all show Axiom's pencil instead. Its options show under Tool Options.

| Tool | What it does | Changes blocks |
|---|---|---|
| Chroma palette brush | Scatters a palette, or recolours a build into it keeping its shading | Yes |
| Chroma gradient | Lays a gradient across a build between two ends you choose | Yes |
| Chroma shade brush | Turns blocks a shade darker or lighter | Yes |
| Chroma build sampler | Turns a build into a palette | No |
| Chroma eyedropper | Makes a block's colour the Match target | No |

Use a tool with Axiom's use-tool button, the right mouse button unless you rebound it in Axiom. A brush shows its stroke while you hold the button, and sends it to Axiom when you let go. A tool with Apply shows the result in the world first, outlined, and changes nothing until you press Apply.

A stroke or Apply changes exactly what you saw, or nothing. When you let go of a stroke or press Apply, the tool works its change out again from the world and the tool masks as they are then, and sends it only if it comes out the same. Otherwise nothing changes, and the panel says "Nothing changed:" and why: some blocks, the tool's options or the tool masks changed meanwhile so that the result would differ, the brush's radius changed, the masks failed, you changed world or dimension, or the block index was rebuilt. After a refused Apply the preview goes away: use the tool again for a fresh one. Leaving the editor or picking another Axiom tool partway through a stroke drops it: nothing changes, and the panel says you left the editor or the tool partway. Picking another tool also puts a preview away. The preview comes back when you return to the Chroma tool, unless Axiom's option to clear a tool when swapping clears it. If another tool's preview, such as Axiom's Text tool's, is showing in the world, a Chroma preview can't show. The panel says so: go back to that tool and finish or cancel it, then use the Chroma tool again.

Undo any change with Axiom's own undo, under Edit or with its key. One undo takes back one stroke or one Apply. Chroma Studio's own Undo buttons don't touch world blocks.

The tools need the block index. Until it's built, they say "Chroma Studio is still reading the blocks' colours. Its tools work once that's done."

### Palette brush

![The palette brush's preview of a whole stone house recoloured into Desert, with the count of blocks that change, and Apply and Cancel.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/palette-brush-whole-build.png)

Choose a palette in the list. Its blocks show as swatches below it. Hover one for its name and weight. Then choose a mode.

**Scatter** paints the palette's blocks at random inside the brush, each as often as its weight says. It places whole blocks that stay put. Stairs, slabs, walls, fences, fence gates, trapdoors and doors go in as their material's full block. Blocks with no full block, such as lanterns, carpets and flowers, are left out, and so are blocks that fall or hold items. The panel lists what it left out. Leaves go in as persistent leaves, so they don't decay. Scatter replaces whatever the brush touches, air included, unless a [tool mask](#tool-masks) limits it. Doors, tall plants, blocks that hold items or text, such as chests, signs and brewing stands, and blocks you put something in, such as flower pots, candle cakes, cauldrons and composters, stay as they are.

**Recolour** gives each block the brush touches a block of the palette in the same shape. Stairs stay stairs and keep their facing and half, and the same goes for slabs, walls, fences, doors and trapdoors. When no palette material comes in that shape, the block is left alone. With Keep shading, a block the palette already has stays as it is, so a stroke over a wall of the palette's own blocks changes nothing: the panel says so under the brush's instructions. A door always changes as a whole: where the brush reaches one half, the other half changes too, so a door never ends up in two materials. If a tool mask or the edge of the build keeps one half out, neither half changes. See-through blocks such as glass become one of the palette's see-through blocks, or stay as they are, so windows stay windows. A solid block becomes see-through only when the palette has nothing solid at all. Air, liquids and blocks that hold items, such as chests, are never changed, and a block with water in it, such as a waterlogged slab or copper grate, changes only into a block that keeps the water, or stays as it is.

| Control | Choices | What it does |
|---|---|---|
| Whole build | Off | Recolour only. On, the tool recolours a whole build at once instead of acting as a brush. |
| Radius | 0 to 16, starting at 4 | The brush's size. Greyed out with Whole build. |
| From | This build, Any block but the ground, or a palette | Recolour only. Which blocks change, and what sets the shading. |
| Match | Keep shading or Closest colour | Recolour only. How each block chooses its palette block. |

From:

- **This build**, the default, changes the blocks joined to the one you use the tool on. The build's own blocks set the shading range. Its main material goes to one of the palette's main blocks. The panel lists the build's blocks from darkest to lightest. A build ends at the ground and at loose blocks such as grass and torches.
- **Any block but the ground** changes every block but grass, dirt, sand and gravel, shaded against every block in the game. A small palette then keeps fewer distinct blocks than with This build.
- **A palette**, such as one you [sampled](#build-sampler) or captured from the build, changes only the blocks it lists, with the stairs, slabs, walls, fences, doors and trapdoors of the full blocks it lists. So a palette sampled from a whole build changes much the same blocks as This build, though on any build the brush reaches, not only the one you started on.

Match:

- **Keep shading** sorts the build into shades from darkest to lightest and hands them out in order to the palette's blocks, so the build's light and dark parts stay light and dark, with these exceptions. A block the palette already lists stays as it is. The build's main material goes to one of the palette's main blocks, even when it's the build's darkest or lightest, as long as it makes up most of the build. When the palette has the main material, the other materials keep their difference from it and take the palette's nearest block, so a grey trim stays grey.
- **Closest colour** gives each block the palette block nearest in colour. With a small palette, much of a build can become one block.

**Whole build.** Tick it, then right-click any block of the build. The build shows recoloured in the world, with the blocks that will change outlined. The panel says how many blocks will change and how many kinds of block the build will have, and how many blocks stay because the palette already has them. Recolouring 30,000 stone bricks into a palette that lists stone bricks, for example, changes only the other blocks, and the panel says the 29,400 stone bricks stay. Press Apply, or Axiom's confirm key, to send it to Axiom. Cancel, or Axiom's delete key, clears it. Right-click another block to choose another build. A build bigger than 100,000 blocks takes only the part nearest where you clicked.

Leaving the editor or picking another tool hides the preview, and it comes back when you return, unless Axiom clears the tool on a swap. Changing world or dimension clears it.

The brush remembers its palette, mode, From, Match, radius and Whole build between sessions.

### Gradient tool

![The gradient tool's preview of the Tower gradient across a sixty-block stone brick wall, at the default blend of 75%, before Apply.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/gradient-tool-wall.png)

Choose a gradient in the list. It has the one on Chroma Studio's [[Gradient]] tab now, as "On the Gradient tab now", and each one you saved there. The Gradient tab's gradient shows once you've opened that tab this session. Until then the panel says so, with a button that opens it: close the window to come back. The gradient's steps show as swatches. Steps that aren't full blocks, or that this game lacks, are left out, and the panel says how many.

Right-click the block where the gradient starts, then the block where it ends. Each block of the build takes the step for where it sits along the line between the two ends. When the ends are nearly in line, within about 20° of east–west, north–south or up–down, the gradient is straightened to run that way, so its bands lie square to a build that does too, and the panel says so. Ends further apart in another direction keep the slant, and blocks past either end stay as they are. The result shows in the world, with the blocks it covers outlined. The panel gives the length, the blocks to a step, and how many blocks change. Right-click another block to move the nearer end there. If you start on a block that isn't a full block, such as a pane or stairs, only blocks like it take the gradient, and the panel says so: untick Only blocks like the first to include the rest of the build.

| Control | Choices | What it does |
|---|---|---|
| Blend | 0 to 100%, starting at 75% | How far neighbouring steps fade into each other, as a share of a step. 0% gives hard bands. 100% fades across the whole step. |
| Only blocks like the first | On | Changes only the material of the block you started on, with its stairs, slabs and walls, so other materials touching the build stay as they are. Start on the build, not the ground. Off, the gradient also follows the ground and other blocks joined to the build within the reach. |
| Reach | 1 to 64, starting at 16 | How far from the line between the ends a block can be and still change. |

Apply, or Axiom's confirm key, sends the change to Axiom. Swap ends runs the gradient the other way along the same line. Cancel, or Axiom's delete key, clears both ends. Apply is greyed out until there is something to change.

The blend scatters the next step's blocks across the zone in a fixed pattern, so the same build, ends and settings always give the same blocks.

Stairs, slabs, walls, fences, fence gates and trapdoors take their step's block in the same shape, keeping their facing and half. When the step's material has no such shape, as concrete has no stairs, the shape comes from the block of that shape closest in colour. A glass pane follows a glass step and otherwise keeps its glass. Doors, blocks that hold items and waterlogged blocks the step can't keep the water in are left alone, and the panel counts them. Air and liquids are never part of the build.

Only the build joined to the first block changes, between the two ends and within the reach. A build bigger than 100,000 blocks takes only the part nearest the start.

Leaving the editor or picking another tool hides the preview, and it comes back when you return, unless Axiom clears the tool on a swap. The tool's choices last for the game session.

### Shade brush

![A stone-brick tower brushed darker, on the left, and then lighter again, on the right, back to plain stone bricks with no moss.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/shade-brush-round-trip.png)

Each block the brush touches becomes its next shade a step darker or lighter: a block close to it in hue and texture, and mined with the same tool. Stone bricks go to tuff bricks then deepslate bricks going darker, and to polished andesite then smooth stone going lighter. The brush never turns a plain block into a mossy, cracked, chiseled or infested one, though it can shade one that already is. A stroke over the same spot steps again. A stroke the other way usually steps back, though not always, and less often at the two largest steps. Stairs, slabs, walls and fences keep their shape, facing and half.

| Control | Choices | What it does |
|---|---|---|
| Darker or Lighter | Darker | The way each stroke shades. |
| Step | 1 to 5, starting at 3 | How far each stroke shades. A small step stays closest to the block's own colour and texture. |
| Strength | 10 to 100%, starting at 100% | The share of the blocks under the brush a stroke changes. Below 100%, strokes blend into each other like an airbrush, and brushing again fills in more. |
| Radius | 0 to 16, starting at 3 | The brush's size. |
| Shades | Any building block, or a palette | The blocks it may use. Any building block means plain blocks from the Building blocks and Coloured blocks tabs, without lights, ores, storage blocks, falling blocks, copper that weathers, blocks that face a way, and chiseled blocks. A palette keeps the shading to your build's materials, and a step then reaches the palette's next block that way, however far, as long as it keeps the hue close, stays a grey if it was one, and is mined with the same tool. With Desert, sandstone darkens to yellow terracotta. |
| Changes | Block, Slab, Stairs, Wall, Fence, Fence gate, all on | The kinds of block it shades. |

Point at a block to see in the panel what the brush makes of it, or why it stays as it is. Air, liquids, the ground, see-through blocks, blocks that hold items, doors, trapdoors and full blocks that face a way, such as logs and glazed terracotta, whose sides look different, are never changed, and neither is a block with no shade close enough that way, nor a waterlogged block whose shade can't keep the water.

The tool's choices last for the game session.

### Build sampler

![The build sampler after Whole build on a stone house, listing its 914 blocks of eight kinds with their counts and shares.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/build-sampler.png)

The sampler turns a build into a weighted palette. It never changes a block.

Choose **Brush** and hold the use button to sweep over the blocks you want, or **Whole build** and right-click a build to take every block joined to it. Each block counts once, however often you pass over it. Radius goes from 0 to 16, starting at 3. Whole build never spreads into the ground or plants. With Brush, Include the ground and plants also counts grass, dirt, sand, gravel and plants from the next stroke on. A build bigger than 100,000 blocks adds only the part nearest where you clicked.

Stairs, slabs, walls, fences, fence gates, trapdoors and doors count as their material's full block, when the game has one. Air, liquids, and blocks that hold items or text, such as chests and signs, never count.

The panel lists the sample as it grows, most common first, with each block's count and share. Press **x** to leave a block out. More sampling won't bring it back until you put it back from the left-out list or press Clear. With more than 24 kinds the panel suggests leaving out the ones you don't want.

Type a name and press **Save as palette**. Each block's weight is its count, scaled down to fit when a block was counted more than 999 times, and every block keeps at least 1, so a rare accent isn't lost. Saving never replaces a palette: a name you already use gets another. The palette shows on the [[Palettes]] tab and in the palette brush. **Open in Chroma Studio** saves first if needed and shows it on the Palettes tab. Clear empties the sample and keeps what you saved.

The sample stays while you switch tools. In another world or dimension, it starts over with the first block you sample there.

### Eyedropper tool

Right-click a block to make its face the Match target, as the X key does. It copies the colour's hex code and shows the readout. The panel names the last block picked, and Open Chroma Studio opens Match.

## Tool masks

The palette brush, the gradient tool and the shade brush keep to Axiom's tool masks, as Axiom's own brushes do. Set a mask under Tool Masks in Axiom's menu bar, such as only air or only existing blocks. With a selection, they change only blocks inside it. Their panels say "Follows Axiom's tool masks", and the gradient tool and Whole build also say how many blocks a mask keeps out. Axiom applies the masks you set under Tool Masks only while that window is open, docked or minimised. While it's closed, the panel says no tool mask applies. Axiom doesn't tell a tool when a mask changes, so a preview isn't redrawn then, but Apply checks the masks again.

The masks fail safe, and the tools never ignore them. If Chroma Studio can't read them, or they fail while checking a stroke or Apply, the tools change nothing and the panel says why. While a mask's script has an error, the panel shows Axiom's error and the tools change nothing. Fix the script, or close the error under Tool Masks. A mask script error at any point in a stroke ends the stroke at once, with nothing sent. A mask script that doesn't compile also stops Chroma's tools, with the panel saying so (on an Axiom where Chroma Studio can read that), though Axiom's own brushes then go unmasked. Fix the script, or switch Tool Masks to its Mask tab. When the expression on Axiom's Mask tab has an error, Axiom keeps applying the last mask that worked and shows the error in its Tool Masks window. Chroma's tools do the same, and their panel doesn't mention it.

Axiom gives each run of a mask a random noise seed. So a mask script that uses `getSimplexNoise` or `getVoronoiEdgeNoise` needs a seed of its own as the fourth argument, such as `getSimplexNoise(x*0.7, y*0.7, z*0.7, 42) > 0.5`. Without one it can answer differently each time it's checked, and then the tools refuse the stroke.

## Chroma Studio's window in the editor

Axiom's editor leaves the game only its 3D view, too small for Chroma Studio's window. So when you open the window in the editor, the window leaves the editor first, as Axiom's own key does. Your selection, tool, views and camera stay as they were. When you close the window, the editor comes back, unless you changed something in between: left creative mode, opened another screen, or switched the editor back on yourself. A pinned window stays over the world, and the editor comes back when you put it away.

If the editor doesn't come back, press Axiom's editor key. If this version of Axiom doesn't say whether its editor is open, a message says so once. The window then opens inside the editor's 3D view, so close the editor first. X reads the crosshair, the Axiom button in Match takes whatever Axiom answers, which is stone outside the editor, and the tools change nothing.

In the editor, the X key reads the block under the mouse, since the editor hides the crosshair. See [[Eyedropper and screen picker]].

## Axiom's active block in Match

The Axiom button at the end of Match's hex row makes Axiom's active block, the one its tools paint with, the Match target. Axiom says which block is active only while its editor is open, so the button takes the last active block seen there, and its tooltip names it. Until you have opened the editor this session, it is greyed out with the reason, unless this version of Axiom doesn't say whether its editor is open, as described above. `/chroma axiom block` does the same and opens Match.

## Script Brush scripts

![The Axiom script dialog for the Nether palette: what the script recolours, its size, the server note, and how many kinds of block stay because the palette already has them.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/script-dialog.png)

Axiom's Script Brush runs a small script for each block it touches. Chroma Studio writes those scripts for you. Press Axiom in the Palettes toolbar, or Axiom along the bottom of the Gradient tab. Choose the options, then press Copy. In Axiom's editor, open the Script Brush and paste the script into it.

For a palette:

| Control | Choices | What it does |
|---|---|---|
| Script | Recolour or Scatter | Recolour works as the palette brush's Recolour. Scatter paints the palette's blocks at random by weight. |
| From | Any block but the ground, or a palette | Recolour only. Which blocks change. |
| Match | Keep shading or Closest colour | Recolour only. As in the palette brush, though a script can't see Axiom's tool masks, so it changes both halves of a door even when a mask cuts it in two. |

For a gradient, Along chooses the axis, x, y or z, starting on y. The gradient starts where you stand when you copy it, two blocks to a step. In the Script Brush, Bottom and Top move its ends on y, and Length sets its length on x or z, running the other way when negative. Blend, from 0 to 2 and starting at 0.5, mixes neighbouring steps at their edges. Paint air lets the script fill air too: off by default for a gradient, on for a scatter. Like the gradient tool, the gradient script leaves out steps that aren't full blocks, and says how many, and leaves alone every block the tool would: doors, blocks that hold items, such as chests, brewing stands and heads, and blocks that aren't full cubes, such as flower pots and carpets. Unlike the tool, it also leaves stairs, slabs, walls, the ground, plants and blocks that face a way, such as glazed terracotta, as they are, and it paints any other solid block the brush reaches, logs included, not just one build. A scatter script places the same whole blocks as the brush's Scatter, and leaves the same blocks alone. Beyond its ends, the gradient script keeps painting its first or last step. Bottom and Top go from -64 to 319.

The dialog says what the script does, how many kinds of block it leaves as they are because the palette already has them, its size, and its length as servers count it.

- **Servers.** A server refuses a script over 1,000 characters, as it counts them, from a player without permission to import blocks. Most recolour scripts are longer, and so is every scatter and gradient script, as each names the blocks it leaves alone. A From palette captured from your build makes one much shorter. The palette brush and the gradient tool do the same without that limit, and the dialog says so when a script is over it.
- **Clipboard.** A script over 40 KB is too long to copy safely, so Copy is greyed out. Choose a From palette or a smaller palette.

`/chroma axiom recolour <palette>`, `remap "<from palette>" <to palette>`, `scatter <palette>` and `gradient <x|y|z> <saved gradient>` copy the same scripts. Recolour and remap use Keep shading. See [[Keys and commands]].

## Hotbar fills into Axiom's hotbars

Axiom has more hotbars than the game's one. A hotbar fill can put a palette or gradient's blocks past the ninth into the Axiom hotbars after the one you hold, nine to each. Turn Axiom hotbars on in the fill dialog or in [[Settings]]. See [[Hotbar fill]].

![The fill dialog before a 22-block fill, with Axiom hotbars on, naming Axiom hotbars 2 to 3 for the blocks past the ninth.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/hotbar-fill-axiom.png)

## Import an exported schematic

[[Export|Export and Litematica]] a palette or gradient as `.litematic`. With Axiom installed, the export dialog reminds you: in Axiom's editor, File > Import Schematic. Axiom puts the schematic on its clipboard to place with its own tools and undo.

## What is greyed out, and why

| Control | Greyed out when |
|---|---|
| Every Axiom control | Axiom isn't installed. `/chroma axiom` answers the same. |
| Match's Axiom button | You haven't opened Axiom's editor yet this session, on an Axiom that says when it's open |
| Axiom hotbars in Settings | This version of Axiom's hotbars is one Chroma Studio doesn't know |
| Axiom hotbars in the fill dialog | The same, or not in creative mode, Axiom is off on this server, or the server doesn't allow Axiom's hotbars |
| Shulker boxes in the fill dialog | Axiom hotbars take the blocks past the ninth |
| The Axiom action on Gradient | The gradient has no blocks yet |
| The Axiom script tool on Palettes | No palette is chosen, it has no blocks, or the block index is still being built |
| Copy in the script dialog | The script would change nothing, or is too long to copy |
| From and Match, in the palette brush and the script dialog | The mode is Scatter |
| Radius in the palette brush | Whole build is on |
| Radius and Include the ground in the sampler | Whole build is chosen |
| Apply and Cancel | Nothing to apply or cancel yet |
| Save as palette | Nothing is sampled, or the sample is already saved |

Hover a greyed-out control for its reason.

## Limits

- The Axiom features are on Minecraft 26.3 with Fabric only, as Axiom has no NeoForge release. The other Minecraft lines don't have them.
- They were made and tested with Axiom 6.1.5 for 26.3. Another Axiom version may work differently. Where Chroma Studio uses parts of Axiom outside its public interface (the hotbars, leaving and returning to the editor and knowing whether it's open, the tool masks and their script errors, and the tools' icons), each part turns itself off if it has changed, with a reason or, for the icons, Axiom's pencil. If the tools can't be added to an Axiom version at all, every Axiom feature is off for the session, greyed out with the reason, and a message says so once.
- If Axiom's hotbars stop taking changes partway through a fill and the fill can't put them back, some slots stay changed. The message says which, and Undo puts them back once Axiom's hotbars take changes again. See [[Hotbar fill]].
- None of it has been tested on a multiplayer server yet. There, Axiom's own permissions apply. On a slow server, the editor might not come back after the window closes. Press Axiom's editor key then.
- Shade steps between concrete and terracotta can swap one for the other, as few blocks share their hues. Some steps go only one way: with Any building block, sandstone and cut sandstone have no darker step (with Shades set to a palette such as Desert, they darken to its next block), terracotta and pink terracotta both darken to red terracotta, and oak and jungle planks share a neighbour at the two largest steps.
