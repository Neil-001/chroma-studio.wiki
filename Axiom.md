Chroma Studio integrates with [Axiom](https://modrinth.com/mod/axiom), a building editor, on Fabric. The integration requires Chroma Studio 1.3.0 or newer and works on every supported Minecraft line.

Chroma Studio adds editor tools, Script Brush scripts from palettes and gradients, and hotbar fills. Only the editor tools change world blocks directly. Axiom handles their permissions, server checks, and undo. Each stroke or **Apply** that changes blocks creates one history entry.

![A stone house previewed in the Desert palette, with its shading preserved.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/palette-brush-house-desert.png)

## Requirements

Chroma Studio, Axiom, and Fabric API belong in the same Fabric instance's `mods` folder. See [[Getting started]] for installation steps. Axiom's release must match your Minecraft line. Testing used Axiom 6.2.1 on 26.4. On older lines, it used Axiom 6.1.5 with Chroma Studio 1.3.0.

Axiom controls, settings, and commands are absent on NeoForge and on Fabric without Axiom. An unsupported Axiom version or an integration error leaves the affected controls greyed out. Their tooltips give the reason.

Chroma Studio has no server component. Axiom's own server requirements apply to its editor.

## Tool controls

Chroma Studio's tools appear at the end of Axiom's **Tools** window. Each tool has an icon and a name on hover. Its controls appear under **Tool Options**.

| Tool | Effect | Changes blocks |
|---|---|---|
| Chroma palette brush | Recolours a build while preserving its shading, or scatters palette blocks | Yes |
| Chroma gradient | Applies a gradient between two endpoints on a build | Yes |
| Chroma shade brush | Makes blocks darker or lighter | Yes |
| Chroma build sampler | Creates a palette from a build | No |
| Chroma eyedropper | Sets the Match target to a block's face colour | No |

Axiom's **Use Tool** binding activates a tool. The default is the right mouse button. A brush previews its stroke while you hold the button and submits the changes on release.

Tools with **Apply** preview their changes in the world and outline the affected blocks. **Apply** or Axiom's confirm key submits those changes. **Cancel** or Axiom's delete key clears the preview.

The tools that change blocks show the mask state, a status line, and action buttons. The status line describes the next action, the pending changes, or the number of blocks changed. Its tooltip includes details such as the number of blocks excluded by a mask.

Before submitting, a tool recalculates its changes from the current world, options, and tool masks. A stroke or **Apply** changes exactly the previewed blocks or changes nothing. If the result differs, the status line explains why. Changed blocks, changed options, or an interrupted editor visit can cause a refusal. Another use of the tool creates a fresh preview.

Leaving the editor or choosing another tool cancels a stroke and hides a preview. Returning restores the preview unless Axiom's option to clear tools on swap is on. A world or dimension change clears the preview. Another tool's preview, such as Axiom's Text tool, can prevent a Chroma Studio preview from appearing until that preview is finished or cancelled.

The tools wait for the block colour index after you join a world or change resource packs.

## Palette brush

![The palette brush previews a house in another palette. Apply recolours the house, and Undo restores it.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/palette-brush-whole-build-recolour.gif)

**Recolour** replaces each affected block with a palette block of the same shape. Stairs, slabs, walls, fences, doors, and trapdoors keep their facing and half. Glass becomes a transparent palette block. A block stays unchanged if the palette lacks its shape. With **Keep shading**, blocks already in the palette also stay unchanged.

**Whole build** outlines the build under the pointer. Right-click selects that build and previews the recolour. The status line counts the changes. Its tooltip counts blocks preserved because the palette already contains them. **Apply** submits the preview. Another right-click selects another build.

| Control | Choices and default | Effect |
|---|---|---|
| **Whole build** | Off | Available in Recolour mode. Previews the whole selected build before Apply. |
| **Radius** | 0 to 16, default 4 | Brush radius. Unavailable with Whole build. |
| **From** | This build, Any block but the ground, or a palette. Default This build. | Blocks eligible for recolouring and the reference range for shading. |
| **Match** | Keep shading or Closest colour | Method for choosing each replacement. |

**From** has these choices:

- **This build** affects blocks connected to the starting block. The search stops at the ground and loose blocks such as grass and torches. The build's darkest and lightest blocks set the shading range. **Build materials** lists the materials from darkest to lightest.
- **Any block but the ground** affects eligible blocks except ground such as grass, dirt, and bedrock. Shading uses the range of all indexed blocks. A small palette preserves fewer distinct materials than with **This build**.
- A palette affects only its listed materials and their shapes on any build within reach. A [sampled palette](#build-sampler) can restrict changes to a build's existing materials.

**Match** has these choices:

- **Keep shading** maps the build's shades to palette blocks in lightness order. Light and dark areas retain their relative lightness. The build's main material maps to a main palette block. If the palette already contains that material, other materials retain their colour differences from it. A grey trim stays grey.
- **Closest colour** chooses the nearest palette colour for each block. With a small palette, many materials can become the same block.

**Scatter** places random palette blocks within the brush, including in air unless a [tool mask](#tool-masks) excludes air. Each block's weight sets its frequency. Scatter converts stairs and slabs to their material's full block. It excludes blocks without a full-block equivalent, such as lanterns and flowers. Falling blocks and blocks that hold items are also excluded. The panel lists the exclusions. Leaves are persistent and do not decay.

The palette brush preserves these blocks:

- Air and liquids in **Recolour** mode.
- Blocks that hold items or text, such as chests and signs.
- Filled blocks such as potted plants, and both halves of doors and tall plants, in **Scatter** mode.
- Waterlogged blocks whose replacements cannot retain the water.

A door changes as a pair, even if the brush reaches only one half. If a tool mask or the build boundary excludes either half, both halves stay unchanged.

The build search stops at 100,000 blocks and keeps the area nearest your click. The palette, mode, **From**, **Match**, radius, and **Whole build** choices persist between sessions.

## Gradient tool

![A gradient preview across a wall, followed by Swap ends, Apply, and Undo.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/gradient-tool-two-ends.gif)

The gradient list contains saved gradients and the current [[Gradient]] tab result. The current result appears after you open that tab during the session. **Open Gradient tab** opens the tab for edits.

Successive right-clicks set the start and end blocks. Each build block receives the gradient step at its position along the line between those endpoints. The world preview shows the result before **Apply**. Further right-clicks move the nearer endpoint. **Swap ends** reverses the steps.

The panel's top row shows which endpoint comes next. The strip below the list shows the steps in application order. Unavailable blocks and steps without a full block are excluded and counted. A gradient with fewer than two usable blocks is marked and cannot be applied.

With both endpoints set, the panel shows the gradient length, the pending changes, and the blocks already matching their assigned steps. The **(?)** tooltip adds details such as whether the gradient is straight. Axiom's **Undo** restores applied blocks.

| Control | Choices and default | Effect |
|---|---|---|
| **Blend between steps** | 0 to 100%, default 75% | Width of the transition between neighbouring steps. At 0%, bands have hard edges. |
| **Reach from the line** | 1 to 64 blocks, default 16 | Maximum distance from the endpoint line for an affected block. |
| **Only the first block's material** | On | Restricts changes to the starting material and its shapes. Off includes the ground and other connected materials. |

With **Only the first block's material** on, a start block on the ground selects the ground's material. The search starts at each matching material block on the straight line between the endpoints. Trim across a wall therefore does not stop the search through the wall's material. Parts connected to the line only through another material stay unchanged. A gap in the line excludes a build beyond the gap. Material shapes include stairs, slabs, walls, and the pane corresponding to a glass block.

Endpoints within about 20° of horizontal or vertical produce straight bands square to the build. Other endpoints retain their slant. Blocks beyond either endpoint stay unchanged.

Stairs, slabs, walls, fences, fence gates, and trapdoors keep their shapes. If a step's material lacks that shape, the tool uses the closest-coloured block with the required shape. Glass panes change only in a glass gradient. Doors, blocks that hold items, and waterlogged blocks that cannot retain their water stay unchanged.

Blending uses a fixed scatter pattern. The same build, endpoints, and settings produce the same result. The build search stops at 100,000 blocks nearest the start. The tool's choices persist for the game session.

## Shade brush

![The shade brush darkens stone bricks, and Undo restores the wall.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/shade-brush-wall.gif)

The shade brush replaces each block with a darker or lighter block close in hue and texture, mined with the same tool. Stone bricks darken to tuff bricks, then deepslate bricks. They lighten to polished andesite, then smooth stone. Each stroke advances another step. The opposite direction usually reverses a step.

Plain blocks never become mossy, cracked, chiseled, or infested. Stairs, slabs, walls, and fences retain their shape, facing, and half.

**Pointed block** shows the block under the pointer and its replacement, or the reason it stays unchanged. **Last stroke** counts the blocks changed by the previous stroke.

| Control | Choices and default | Effect |
|---|---|---|
| **Darker or Lighter** | Darker | Direction of the shade change. |
| **Radius** | 0 to 16, default 3 | Brush radius. |
| **Shade step** | 1 to 5, default 3 | Size of the shade change. Smaller steps stay closer in colour and texture. |
| **Coverage** | 10 to 100%, default 100% | Share of blocks changed per stroke. Lower coverage blends successive strokes. |
| **Palette** | Any building block, or one of your palettes | Available replacement blocks. A palette restricts shading to its materials. |
| **Block shapes** | All | Eligible shapes. Choices are Block, Slab, Stairs, Wall, Fence, and Fence gate. |

**Any building block** uses plain blocks from the **Building blocks** and **Coloured blocks** creative tabs. It excludes lights, storage blocks such as iron and coal blocks, weathering copper, falling blocks, and chiseled blocks.

With a palette selected, a step uses the next palette block in the chosen direction if its hue is close enough. Distance in lightness does not prevent the step. In the Desert palette, sandstone darkens to yellow terracotta.

The brush preserves these blocks:

- Air, liquids, the ground, and transparent blocks.
- Doors, trapdoors, and blocks that hold items.
- Full blocks with a facing, such as logs, pillars, and glazed terracotta.
- Blocks without a suitable shade in the chosen direction.
- Waterlogged blocks whose replacements cannot retain the water.

The tool's choices persist for the game session.

## Build sampler

![The build sampler lists a tower's materials, saves a palette, and opens the palette in Chroma Studio.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/build-sampler-to-palette.gif)

The sampler creates a weighted palette from a build without changing blocks.

**Brush** samples blocks under the brush. **Whole build** samples the build connected to the block you right-click. Each block counts once, even across repeated passes. **Radius** ranges from 0 to 16 and defaults to 3. **Whole build** excludes the ground and plants. **Include the ground and plants** includes them in **Brush** mode. A build search stops at 100,000 blocks nearest your click.

Stairs, slabs, walls, and other shapes count as their material's full block. Air, liquids, and blocks that hold items or text never count.

The sample list shows each block's count and share, most common first. The order stays fixed during a stroke and sorts on release. Hovering a row highlights that material in the world. Its checkbox or name toggles inclusion in the palette. An excluded row stays greyed out and its blocks appear red until included again or cleared.

**Save as palette** saves under the entered name. Each block's weight starts as its count. If the largest count exceeds 999, all weights scale down together, with a minimum of 1. A name already in use receives a different name, so saving never replaces another palette.

**Open in Chroma Studio** saves if necessary and opens the palette on the [[Palettes]] tab. **Clear** empties the sample and preserves saved palettes. **Undo** restores a cleared sample until the next sample action.

The sample persists between tools. In another world or dimension, the first valid sample starts a new sample.

## Eyedropper tool

**Under the pointer** shows the pointed block, its face, and that face's average colour. An outline marks the block in the world.

Right-click sets the Match target to that face colour and copies its hex code. **Picked colour** shows the swatch and up to three other materials that pass the Match filters. **Copy hex** copies the code again. **Find matches in Chroma Studio** opens Match with the picked colour.

**Recent picks** keeps the last five colours. Selecting a colour reuses it.

## Tool masks

The palette brush, gradient tool, and shade brush respect Axiom's tool masks and selection. **Tool Masks** in Axiom's menu bar controls masks such as air-only or existing-block-only. A selection restricts changes to blocks inside it.

Tool masks apply while the **Tool Masks** window is open, docked, or minimised. When the window is closed, only the selection applies. Each tool's mask status line shows whether tool masks apply.

If Chroma Studio cannot read a mask, or a mask fails during a stroke or **Apply**, the tool changes nothing. The status line gives the reason. While **Tool Masks** is open, these rules apply:

- A Lua runtime error stops the tools until the script is fixed or the error is closed under **Tool Masks**.
- A Lua compile error stops the tools until the script is fixed or the **Mask** tab is selected. Axiom's own brushes run without a mask after a compile error.
- An invalid **Mask** expression retains Axiom's last valid mask. Chroma Studio uses that mask too.

Axiom does not notify tools when a mask changes. The preview stays unchanged, but **Apply** checks the masks again. The shade brush's preview identifies pointed blocks excluded by a mask. Lua masks cannot be checked before a stroke, so their preview is conditional on the script allowing the change.

Axiom gives each mask run a new noise seed. Calls to `getSimplexNoise` or `getVoronoiEdgeNoise` need an explicit fourth argument for repeatable results. For example, `getSimplexNoise(x*0.7, y*0.7, z*0.7, 42) > 0.5` uses seed `42`. Without an explicit seed, a mask can return different answers during rechecks and cause the tool to refuse a stroke.

## Chroma Studio's window in the editor

Opening Chroma Studio temporarily leaves Axiom's editor because its 3D view is too small for the window. Closing Chroma Studio returns to the editor with the selection, tool, views, and camera preserved.

The editor does not reopen if you leave creative mode, open another screen, or reopen the editor yourself in between. Axiom's editor key opens the editor if automatic return fails.

In the editor, **X** reads the block under the mouse because the editor hides the crosshair. See [[Eyedropper and screen picker]]. On 1.21 and 1.21.1, **X** works after you resolve its clash with a game key bind. See [[Keys and commands|Keys-and-commands#keys]].

## Axiom's active block in Match

The **Axiom** button in Match's hex row sets the target to Axiom's active block, the block its tools paint with. Axiom reports the active block only while its editor is open. The button uses the last active block read there. Its tooltip names that block. The button is unavailable until you open the editor during the session. `/chroma axiom block` performs the same action and opens Match.

## Script Brush scripts

![The Axiom script dialog shows palette options, affected blocks, script length, and script rules.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/script-dialog.png)

Axiom's **Script Brush** runs a script for each block it touches. **Axiom script** on the Palettes toolbar or Gradient tab opens the script dialog. **Copy** copies the generated script for pasting into Axiom's **Script Brush**.

Palette scripts have these controls:

| Control | Choices | Effect |
|---|---|---|
| **Mode** | Recolour or Scatter | Same modes as the palette brush. |
| **From** | Any block but the ground, or a palette | Eligible blocks in Recolour mode. |
| **Match** | Keep shading or Closest colour | Same replacement methods as the palette brush, in Recolour mode. |

For gradient scripts, **Along** selects the `x`, `y`, or `z` axis. The gradient starts at your position when copied, with two blocks per step. In the Script Brush, **Bottom** and **Top** set the `y` endpoints from -64 to 319. **Length** sets the length on `x` or `z`. Negative lengths reverse the direction. **Blend**, from 0 to 2, mixes neighbouring steps at their boundaries. Beyond the endpoints, the script continues with the first or last step.

**Paint air** allows changes to air and cave air. It defaults to off for gradients and on for scatter. Axiom's Script Brush never runs on void air.

A script preserves the same protected blocks as its tool. Gradient scripts also preserve stairs, slabs, walls, the ground, plants, and blocks with a facing such as glazed terracotta. Scripts cannot choose replacements with corresponding shapes. Within the brush, a gradient script changes every other solid full block, including logs, on any build.

Scripts cannot read Axiom's tool masks. If a mask admits one half of a door, a recolour script still changes both halves.

The dialog describes affected blocks, script length, and the script's rules. Long rule lists scroll. Script limits are as follows:

- A server can refuse scripts over 1,000 characters from players without block-import permission. The server determines the character count. Every scatter and gradient script exceeds the limit, as do most recolour scripts. The dialog marks excessive length in orange and offers alternatives. A sampled **From** palette shortens recolour scripts. The palette brush and gradient tool do not have this script limit.
- **Copy** is unavailable for scripts over 40 KB. A **From** palette or a smaller palette reduces script size.

The [[Axiom commands|Keys and commands#axiom]] copy the same scripts. The `recolour` and `remap` commands use **Keep shading**.

## Hotbar fills into Axiom's hotbars

With **Axiom hotbars** on in the fill dialog or [[Settings]], blocks after the ninth fill successive Axiom hotbars. Each hotbar receives nine entries, starting after the active hotbar. See [[Hotbar fill]].

![The fill dialog assigns nine blocks to the current hotbar and five to Axiom hotbar 2.](https://raw.githubusercontent.com/wiki/Neil-001/chroma-studio/images/axiom/hotbar-fill-axiom.png)

## Import an exported schematic

Axiom's **File** menu includes **Import Schematic**, which accepts exported `.litematic` files. The [[export dialog|Export and Litematica]] shows that action below the saved path. Axiom loads the schematic onto its clipboard for placement with its own tools and undo.

## Limits

The integration has these limits:

- Axiom features require Fabric. They are absent on NeoForge.
- On 26.3 and older lines, testing covers Axiom 6.1.5 with Chroma Studio 1.3.0. Version 1.4.0 is untested with Axiom there. On 26.4, Axiom 6.2.1 has the same API, and the palette brush and eyedropper were tested with it. Testing excludes multiplayer servers.
- Hotbars, editor return, tool masks, and tool icons use Axiom internals outside its public interface. Each can fail independently in another version. Hotbars and editor return disable themselves with a reason. Unreadable masks prevent changes. Icons can fall back to Axiom's pencil or show another icon. Failure to register the tools disables every Axiom feature for the session and displays a message.
- On a slow server, automatic editor return can fail. Axiom's editor key remains available.
- If an Axiom hotbar fill fails and rollback fails, some slots stay changed. The message names up to three slots, and the log lists all affected slots. **Undo** restores them once Axiom accepts changes again. See [[Hotbar fill]].
- Some shade steps are irreversible. With **Any building block**, sandstone and cut sandstone have no darker step. Terracotta and pink terracotta both darken to red terracotta. Concrete and terracotta can replace each other because few blocks share their hues.
