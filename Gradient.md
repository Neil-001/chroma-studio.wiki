Gradient chooses a different block for each step between two or more colours or blocks.

![A sixteen-step gradient between three colours.](https://raw.githubusercontent.com/Neil-001/chroma-studio/main/listing/gallery/03-gradient.jpg)

## Stops

Click a stop to select it. Type a hex colour and press Add to insert it after the selected stop. In hand adds the block you hold. Right-click a Match result to add it as a stop here.

Right-click a stop or press its remove button to remove it. A gradient needs at least two stops and accepts up to eight. Swap ends reverses the stops.

The initial stops are `#1F2A44` and `#E9D8A6`. Stops and the tab's choices last for the current game session.

## Choices

| Control | Choices and default |
|---|---|
| Steps | 2 to 32, starting at 9 |
| Easing | Linear, Smooth, Ease in or Ease out. Smooth is the default. |
| Hue arc | Shortest or Longest, starting on Shortest |
| Spread | Prefers textures as busy as the ends. Off by default. |
| Kind | Full blocks by default, or another kind, or Any kind |

The colours follow the OKLCH colour wheel between the stops. Easing changes how the steps spread between them. Longest takes the long way around the wheel. Between equal hues it makes a whole turn.

Gradient uses the face, viewing distance, biome and colour difference from Settings. Side uses North for this tool. Any uses Top. Gradient doesn't apply the Shading toggle. Gradient has its own Kind control. The Match tab's session filters don't apply. Survival blocks only still leaves out creative-only blocks.

Blocks without a drawing block model, and blocks covered by Chests and banners, never enter a gradient. This includes bells, whose ordinary model only shows the support frame. If too few blocks fit, choose another kind or reduce the steps.

## The answer

The upper strip shows the colours wanted. The blocks and their colours sit below. Hover a step for its wanted colour and ΔE. The mod chooses the steps together so it can use each block only once. It finds the lowest total cost within its candidate pool.

The badge is always the mean difference in OKLab, even if matching uses another method.

| Badge | Mean ΔE |
|---|---|
| Green, a close match | Up to 0.02 |
| Amber, a fair match | Above 0.02 and up to 0.06 |
| Red, a loose match | Above 0.06 |

## Use it

Fill hotbar opens [[Hotbar fill]]. Copy list copies the block ids with their state properties, one per line. Save as palette makes a new editable palette. Export opens the [[export dialog|Export and Litematica]], starting with a strip.
