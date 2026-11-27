The eyedropper reads a block's indexed texture. The screen picker reads the picture on the screen.

![A grass block's sampled top colour and the hotbar labels.](https://raw.githubusercontent.com/Neil-001/chroma-studio/main/listing/gallery/08-eyedropper.jpg)

## Eyedropper

**X** samples a block within reach. The eyedropper reads the targeted face, the placed state, and the tint at that position. It makes the face the Match target and copies the average colour's hex code.

The readout at the top of the screen shows the block, colour swatch, name, differing state properties, face, and hex code. It also reports when the hex code was copied. The readout lasts four seconds by default and pauses while a screen covers it. **Readout time** in [[Settings]] changes its duration.

**Shift + X** also opens Match. The **Block** button in Match closes the window. The next successful **X** sample reopens it.

The colour comes from the texture index. World lighting and shaders do not change it. The target keeps the tint at the sampled position even when the candidate biome changes. Water and lava can also be sampled.

While [[Capture|Palettes]] is armed, **X** marks its corners instead of sampling a colour.

In [[Axiom]]'s editor, which hides the crosshair, **X** reads the block under the mouse. Right-clicking a block with the Chroma eyedropper tool in Axiom's editor does the same.

## Screen picker

**Screen** in Match opens the screen picker. A reticle marks the pointer. A magnifier outlines the pixels the picker averages and shows their hex code. Left-click selects the colour. **Escape** or another mouse button cancels the picker.

The picker averages a 3 by 3 square of physical screen pixels from the last displayed frame. Lighting, shaders, and anything visible in that frame can affect the result. The screen picker matches a build's appearance in its lighting. The eyedropper matches the block texture.

## Dyeing

**Dye…** in Match gives a new item in the current colour. The list contains leather helmet, chestplate, leggings, boots, leather horse armour, and wolf armour. Modded items can join through the `minecraft:dyeable` item tag.

Dyeing requires creative mode or operator rights. It gives a new dyed item and does not recolour worn armour. Minecraft 26.3 and 26.2 do not supply the tag. The client cannot discover extra dyeable items from server crafting recipes. Minecraft 1.21.11 and 1.21.1 ship the tag with the same items.
