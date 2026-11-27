Gradient chooses a different block for each step between two or more colours or blocks.

![A sixteen-step gradient between three colours.](https://raw.githubusercontent.com/Neil-001/chroma-studio/main/listing/gallery/03-gradient.jpg)

## Stops

A gradient has two to eight stops. The selected stop has a blue outline. Enter six hex digits, such as `#FF8800`, and choose **Add** to insert the colour after the selected stop. **In hand** adds the held block. Right-clicking a Match result also adds it as a stop.

![The instruction that appears when a hex colour is incomplete.](images/gradient-hex-instruction.png)

Dragging a stop moves it left or right. A marker shows its destination, and the gradient recalculates on release. A click without movement selects the stop.

Right-clicking a stop or pressing the cross beside the stops removes the selected stop. The arrows beside the cross reverse the stops.

The initial stops are `#1F2A44` and `#E9D8A6`. Stops and tab choices last for the current game session. [Saved gradients](#save-and-load) persist longer.

## Gradient controls

| Control | Choices and default |
|---|---|
| **Steps** | 2 to 32, starting at 9 |
| **Easing** | **Linear**, **Smooth**, **Ease in**, or **Ease out**. **Smooth** is the default. |
| **Hue** | **Shortest** or **Longest**, starting on **Shortest** |
| **Spread** | Prefers textures as busy as the ends. Off by default. |
| **Kind** | The Match tab's kind filter. It starts on **All kinds**. |
| **More…** | Opens the remaining Match filters. The button counts active filters. |

The **Easing** and **Hue** buttons show their names when the window is wide enough. **Kind** and **More…** move beside the stops to make room.

The colours follow the OKLCH colour wheel between stops. **Easing** changes the distribution of steps. **Longest** follows the longer hue arc. Between equal hues, it makes a whole turn.

Gradient uses the face, viewing distance, biome, and colour difference from Settings. **Side** uses North for this tool. **Any** uses Top. Gradient does not apply the **Shading** toggle.

## Filters

Gradient chooses only blocks that pass the [[Match]] filters. Both tabs share one set of filters. For example, **Creative-only blocks** set to **Leave out** excludes spawners from a dark gradient.

The **Kind** control is shared with Match. **More…** opens the same filters, with **Cube**, **Solid**, and **Opaque** at the top. Lightness, chroma, tone, and texture are judged on the face Gradient reads.

**Kind** starts on **All kinds**, so a gradient can include slabs, plants, or chains. **Block** restricts the selection to full blocks.

Blocks covered by **Chests and banners** enter a gradient only when that filter is on. Their colour is a guess from the particle texture. Other blocks whose model draws nothing, such as barriers, never enter a gradient. If too few blocks pass, broader filters or fewer steps can provide enough candidates.

## Gradient result

The top band shows the wanted colours, the middle row shows blocks, and the bottom band shows each block's average colour. Hovering over a step shows its block, wanted colour, and ΔE above the bands. Hovering over a stop shows its colour and available actions. Clicking a step opens its [replacement list](#swap-a-step).

The weakest step has an amber line if its match is fair. Every loose match has a red line. Close matches have no line. Gradient chooses the steps together and uses each block only once. It finds the lowest total cost within its candidate pool.

The line under the bands rates the whole gradient, for example, “Fair match overall, mean ΔE 0.029”. The mean is always the difference in OKLab, even if matching uses another method. Its tooltip shows the thresholds.

| Rating | Mean ΔE |
|---|---|
| Green, close match | Up to 0.02 |
| Amber, fair match | Above 0.02 and up to 0.06 |
| Red, loose match | Above 0.06 |

## Swap a step

Clicking a step opens a list beside it. The top line shows its current block. Up to twenty next-closest blocks follow, each with its ΔE in OKLab. Each row pairs the wanted colour with the block's average colour. The list uses the same filtered blocks as the gradient and excludes blocks used by other steps. Shapes of one material, such as stairs and slabs, appear once as the closest shape. **Kind** limits which shapes are eligible. The mouse wheel scrolls the list. Clicking outside it, its cross, or **Escape** closes it.

Selecting a block keeps it on that step. The other steps are chosen again without duplicate blocks, and the badge shows the new mean. A white corner on the icon marks a selected replacement. **Undo swap** restores the gradient's chosen block. It appears on the step and as the first line of its list. Right-clicking the step also restores the block.

A replacement remains when other steps are swapped and when the window closes and reopens. It clears when stops, steps, easing, hue arc, **Spread**, or a filter changes. A matching setting change or block index rebuild also clears it.

## Save and load

**Saved…** opens saved gradients. **Save gradient** saves the named gradient's stops, choices, **Kind** filter, and blocks, including replacements. A strip beside the name previews the gradient. **Save gradient** is disabled while blocks are being chosen or the name is empty.

If the name is taken, its row lights up and the button reads **Replace gradient**. The confirmation compares the saved and current gradients. Confirming saves the gradient shown when the confirmation opened.

Clicking a saved gradient loads its saved blocks even when filters or settings have changed. Replacements keep their white corners. Changing stops, steps, or a setting recalculates the blocks and clears replacements as described in [Swap a step](#swap-a-step). If a saved block is no longer in the game, loading recalculates the blocks.

Right-clicking a saved gradient or pressing its hover cross opens the delete confirmation. Delete and replace confirmations start with **Cancel** selected. **Cancel**, **Escape**, the close button, or a click outside the confirmation inside the Chroma window returns to the list. The typed name remains. Hovering over a shortened name shows it below the list. If it does not fit there, a tooltip shows the full name.

Saved gradients are kept in `config/chromastudio/gradients.json`. Other mods can read them through Chroma Studio's API.

## Output actions

**Fill hotbar**, **Copy list**, **Save as palette**, and **Export** use the displayed blocks, including replacements. These buttons sit along the bottom of the tab with **Saved…**. They take a second line when the window is too narrow, including at its smallest size in some languages.

**Fill hotbar** opens [[Hotbar fill]]. **Copy list** copies block IDs with state properties, one per line. **Save as palette** creates an editable palette. **Export** opens the [[export dialog|Export and Litematica]], starting with a strip. On 26.3 with Fabric and Axiom, **Axiom script** creates a script for Axiom's Script Brush. Axiom's editor also has a [[gradient tool|Axiom#gradient-tool]].
