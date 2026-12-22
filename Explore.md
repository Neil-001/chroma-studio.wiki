Explore plots matching blocks by hue and lightness.

![Blocks plotted by hue and lightness, with a palette's blocks outlined.](images/explore.png)

Hue runs across the plot from 0° to 360°. Dragging sideways past either end continues around the colour wheel. The plot shows at most one full turn, so each block appears once. Lightness increases upward. Gridlines mark hue and lightness values, and corner labels show the visible range. Each dot shows the matched face's average colour at the current viewing distance and biome. Larger dots have more chroma.

The mouse wheel zooms around the pointer, and dragging pans the plot. A minimap shows the visible range while zoomed. Clicking it moves to another hue. The footer counts blocks in view. **Reset view** restores the full plot.

A dot's tooltip shows the block's icon, name, hex code, lightness, chroma, and hue. When blocks share a spot, the tooltip names them. Clicking a dot opens [[Match]] on that block.

The [[Match]] filters apply to the plot. By default, it shows full blocks and omits those that fall, change by themselves, or react. The chroma minimum and maximum controls change the same filter as Match. An empty maximum, shown as `∞`, allows any chroma. **Reset chroma** restores the range if no blocks remain.

**Show on Explore** in a palette's **Analyse** panel outlines its blocks and dims the rest. The footer counts highlighted blocks and, while zoomed, those in view. **Clear highlight** removes the outlines. Filters can exclude highlighted blocks from the plot.

A pinned Explore tab displays the plot over the game, with a line for the block count, chroma range, and highlights.
