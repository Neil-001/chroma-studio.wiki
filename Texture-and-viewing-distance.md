Matching compares the colours throughout a texture. Viewing distance determines how much texture detail remains visible.

A bookshelf has wood, book spines, and gaps. Its average colour hides those differences. Up close, Match compares their shares instead of treating the bookshelf as one colour. A flat colour target measures how close each part of a candidate texture comes to that colour.

## Texture badges

| Badge | Meaning with the default textures |
|---|---|
| **Flat** | Little colour variation, such as concrete and terracotta |
| **Grainy** | Moderate variation, such as stone, planks, and cobblestone |
| **Busy** | Strong variation, such as bookshelves |

The badge measures colour spread at full detail. **Flat** is below 0.02 in OKLab, **Grainy** is 0.02 to below 0.13, and **Busy** starts at 0.13. The badge does not change with the distance slider.

The labels are a guide. Wool, gravel, and granite all measure **Grainy**, though they may look flatter or busier. A resource pack can change a block's badge.

## Viewing distance

The distance slider in Match can be dragged or scrolled. At longer distances, neighbouring texture pixels blend together. Matching and the result's texture preview use the reduced detail. **Far** reduces a face to one colour.

At a field of view of 70°:

| Distance | Texture cells across a face |
|---|---|
| 12 blocks | 16 |
| 24 blocks | 8 |
| 48 blocks | 4 |
| 96 blocks | 2 |
| **Far** | 1 |

The slider's marks adapt to the field of view. The distances assume a screen 1080 pixels high, so the size of the game window doesn't change a match. It starts at 24 blocks. **Far** is its endpoint and is saved as `192` in Settings.

The index reduces larger resource-pack textures to 16 by 16 for its finest comparison. Animated textures use an average of their frames, weighted by frame duration. With **Average animated textures** off, the index uses the first frame.

## Shading

**Shading** compares candidate faces with Minecraft's directional darkening. Top keeps its brightness. North and South use 80%, East and West use 60%, and Bottom uses 50%.

Shading starts off. It adjusts for face direction, not the current light level or shaders. The eyedropper reads an unshaded texture colour.
