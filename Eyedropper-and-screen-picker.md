The eyedropper reads a block's indexed texture, while the screen picker reads the picture on your screen.

![A grass block's sampled top colour and the hotbar labels.](https://raw.githubusercontent.com/Neil-001/chroma-studio/main/listing/gallery/08-eyedropper.jpg)

## Eyedropper

Look at a block within reach and press X. The mod reads the face you hit, the state as placed and the tint at that position. It makes that face the Match target and copies the average colour's hex code.

The readout at the top of the screen shows the block, a swatch of the colour, the name, differing state properties, the face and the hex code, and says when the hex was copied. It lasts four seconds by default and pauses while a screen covers it. Change Readout time in [[Settings]] to keep it longer.

Shift and X also opens Match. The Block button in Match closes the window and makes the next successful X press bring it back.

The colour comes from the texture index. World lighting and shaders don't change it. The target keeps the tint at the sampled position, even if you choose another candidate biome afterward. Water and lava can be sampled too.

While [[Capture|Palettes]] is armed, X marks its corners instead of sampling a colour.

In [[Axiom]]'s editor, which hides the crosshair, X reads the block under the mouse instead. The Chroma eyedropper tool in Axiom's editor does the same when you right-click a block.

## Screen picker

Press Screen in Match. The Chroma window steps aside. A reticle marks the pointer, and a magnifier beside it outlines the pixels the picker averages and shows their hex code. Left-click to choose the colour. Escape or another mouse button cancels.

The picker averages a 3 by 3 square of physical screen pixels. It reads the last displayed frame, so lighting, shaders and anything visible there can affect the result. Use it to match the appearance of a build in its lighting. Use X to match the block texture itself.

## Dyeing

Dye… in Match gives a new item in the current colour. It offers leather helmet, chestplate, leggings, boots, leather horse armour and wolf armour. Modded items can join through the `minecraft:dyeable` item tag.

It needs creative mode or operator rights. It gives a new dyed item. It doesn't recolour the armour you already wear. Minecraft 26.3 and 26.2 don't supply that tag themselves, and the client can't discover extra dyeable items from server crafting recipes. Minecraft 1.21.11 and 1.21.1 still ship the tag with those same items.
