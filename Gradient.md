Gradient chooses a different block for each step between two or more colours or blocks.

![A sixteen-step gradient between three colours.](https://raw.githubusercontent.com/Neil-001/chroma-studio/main/listing/gallery/03-gradient.jpg)

## Stops

Click a stop to select it. The selected stop has a blue outline. Type a hex colour and press Add to insert it after the selected stop. In hand adds the block you hold. Right-click a Match result to add it as a stop here.

Drag a stop left or right to move it. A marker shows where it will land, and the gradient is worked out again when you let go. A click that doesn't move only selects the stop.

Right-click a stop, or press the cross beside the stops, to remove the selected stop. A gradient needs at least two stops and accepts up to eight. The arrows beside the cross swap the ends, reversing the stops.

The initial stops are `#1F2A44` and `#E9D8A6`. Stops and the tab's choices last for the current game session. To keep a gradient longer, [save it](#save-and-load).

## Choices

| Control | Choices and default |
|---|---|
| Steps | 2 to 32, starting at 9 |
| Easing | Linear, Smooth, Ease in or Ease out. Smooth is the default. |
| Hue | Shortest or Longest, starting on Shortest |
| Spread | Prefers textures as busy as the ends. Off by default. |
| Kind | The Match tab's kind filter. It starts on All kinds. |
| More… | Opens the rest of the Match tab's filters. The number on the button counts the ones that are on. |

The Easing and Hue buttons show their names when the window is wide enough. To make room, Kind and More… move up beside the stops.

The colours follow the OKLCH colour wheel between the stops. Easing changes how the steps spread between them. Longest takes the long way around the wheel. Between equal hues it makes a whole turn.

Gradient uses the face, viewing distance, biome and colour difference from Settings. Side uses North for this tool. Any uses Top. Gradient doesn't apply the Shading toggle.

## Filters

Gradient chooses only from blocks that pass the [[Match]] tab's filters. The two tabs share one set, so a block you filtered out in Match can't appear in a gradient. For example, set Creative-only blocks to Leave out and a dark gradient no longer picks a spawner.

The Kind control is the same one as in Match, and changing it in either tab changes it in the other. More… opens the same filters as in Match, with Cube, Solid and Opaque at the top. Lightness, chroma, tone and texture are judged on the face Gradient reads.

Kind starts on All kinds, so a gradient can include slabs, plants or chains. Choose Block for full blocks only.

Blocks covered by Chests and banners enter a gradient only while that filter is on. Their colour is a guess from the particle texture. Other blocks without a drawing block model, such as barriers, never enter a gradient. If too few blocks pass, loosen the filters or reduce the steps.

## The answer

The top band shows the colours wanted, the middle row the blocks, and the bottom band each block's average colour. Point at a step or a stop and the line above the bands describes it: a step's block, wanted colour and ΔE, or a stop's colour and what you can do with it. Click a step to [swap its block](#swap-a-step).

An amber line under a step marks the weakest match in the gradient. It turns red when that step is a loose match, and every loose step gets one. The mod chooses the steps together so it can use each block only once. It finds the lowest total cost within its candidate pool.

The line under the bands rates the whole gradient, for example "Fair match overall, mean ΔE 0.029". The mean is always the difference in OKLab, even if matching uses another method. Point at it for the thresholds.

| Rating | Mean ΔE |
|---|---|
| Green, close match | Up to 0.02 |
| Amber, fair match | Above 0.02 and up to 0.06 |
| Red, loose match | Above 0.06 |

## Swap a step

Click a step to open a list beside it. The top line shows the step's current block, and up to twenty blocks that come next closest to that step's colour follow, each with its ΔE in OKLab. Each row pairs the wanted colour with the block's average colour. They come from the same filtered blocks the gradient chooses from, and blocks other steps use are left out. Shapes of one material, such as its stairs and slabs, appear once, as the closest shape. To choose a shape, use Kind. Scroll the list with the wheel. Click outside it, press its cross or press Escape to close it.

Click a block in the list to keep it on that step. The other steps are chosen again around it, so no block appears twice, and the badge shows the new mean. A white corner on the icon marks a step you chose. Undo swap puts the gradient's own block back. It is the turn-back button on the step and the first line of its list, and a right-click on the step does the same.

Your choice stays while you swap other steps, and when you close and reopen the window. It clears when you change the stops, the steps, the easing, the hue arc, Spread or a filter, when a matching setting changes, and when the block index is rebuilt.

## Save and load

Saved… opens your saved gradients. Since Chroma Studio 1.2.0, type a name and press Save gradient to keep the gradient as it is now: its stops, its choices, the Kind filter, and the block on every step, with the ones you swapped in. The strip beside the name previews the gradient. If the name is taken, the matching row lights up and the button reads Replace gradient. The confirmation shows the saved and current gradients side by side. Confirming saves the gradient shown when the confirmation opened. Save gradient is greyed out while the blocks are being chosen or the name is empty.

Click a saved gradient to load it. It comes back with the very blocks it was saved with, even if your filters or settings have changed since. Your swaps keep their white corner. Change the stops, the steps or a setting afterwards and the steps are chosen again, and your swaps clear as in [Swap a step](#swap-a-step). A block that is no longer in the game makes the gradient choose its blocks again on load.

Right-click a saved gradient, or press the cross that shows when you point at it, to delete it. Both the delete and replace questions start with Cancel selected. Cancel, Escape, the close button, or a click outside the question inside the Chroma window returns to the list and keeps the name you typed. Point at a shortened name to read it below the list. If it doesn’t fit there, a tooltip shows the full name. Saved gradients are kept in `config/chromastudio/gradients.json`. Other mods can read them through Chroma Studio's API.

## Use it

Fill hotbar, Copy list, Save as palette and Export all use the blocks on show, with the ones you swapped in. These buttons sit along the bottom of the tab with Saved…. When the window is too narrow for all of them on one line, as it is at its smallest in some languages, they take a second line.

Fill hotbar opens [[Hotbar fill]]. Copy list copies the block ids with their state properties, one per line. Save as palette makes a new editable palette. Export opens the [[export dialog|Export and Litematica]], starting with a strip. On 26.3 with Fabric and Axiom, Axiom script makes a script for Axiom's Script Brush from the gradient, and Axiom's editor gets a [[gradient tool|Axiom#gradient-tool]].
