Hotbar fill puts a palette or gradient's blocks into the hotbar and can restore the slots it replaced.

**Hotbar** in **Palettes** and **Fill hotbar** in **Gradient** open the fill dialog. **Fill** requires creative mode or operator rights. The control is disabled otherwise, with a reason.

The first nine entries with items go into the hotbar in order, one item per slot. Unknown blocks and blocks without items, such as water, are skipped. Slots beyond the last entry stay unchanged. Weights do not change the items, and placed-state properties do not configure them.

## Blocks after the ninth

**Shulker boxes** in the dialog selects where blocks past the ninth go. It shares its value with **Shulker boxes in a hotbar fill** in [[Settings]]. The default is **Never**.

| Choice | What happens to the rest |
|---|---|
| **Never** | Each block takes a free main-inventory slot, in order. Blocks with no slot are dropped at your feet. |
| **When full** | Blocks take free slots if all fit. Otherwise, the last free slots hold shulker boxes for blocks without slots. |
| **Always** | All blocks go into shulker boxes, 27 per box, in as many boxes as needed. |

A shulker box also needs a free slot. A box without a slot is dropped at your feet with its blocks inside.

In Chroma Studio 1.3.0, the dialog shows a row for each destination, its count, and the blocks themselves. Hovering over a block shows its name. Blocks that may drop at your feet have a separate row and warning. Overflow settings are disabled for a fill of nine blocks or fewer.

The fill result message reports how many blocks went into the hotbar, slots, and boxes, and how many blocks or boxes were dropped.

In creative mode, the mod uses inventory packets and the creative inventory's drop packet. The game accepts about 70 such drops at once. The fill result message reports any that are left out. On 1.21.1, the mod cannot tell how many the server will accept. It sends one every two seconds instead, a rate the server can sustain at half speed. The last drops arrive after the fill result message. **Undo** forgets drops still waiting. A server running far behind or intervening creative inventory drops can still cost a stack.

For operators in survival, the mod sends `/item replace` commands as you and `/give` for blocks without slots. `/give` adds a block to a matching stack with room, or drops it otherwise. Success replies stay out of chat. Errors still appear.

## Axiom's hotbars

With [[Axiom]] on 26.3 with Fabric, a fill can put blocks past the ninth into Axiom's extra hotbars. **Axiom hotbars** in the fill dialog shares its value with **Axiom hotbars in a hotbar fill** in [[Settings]]. The default is off.

The first nine blocks go into the active hotbar. The rest go into subsequent Axiom hotbars, nine per hotbar. The dialog names those hotbars and notes that shulker boxes are off. It warns when a fill would replace something other than the block destined for a slot. Axiom's menu opens with its key, **Left Alt** by default. Scrolling there selects the extra hotbars. **Undo** restores replaced contents even after switching hotbars.

Axiom hotbar fill requires creative mode and Axiom enabled in the world, such as on a server that allows Axiom's hotbars. If Chroma Studio does not recognize the Axiom version's hotbars, the option is disabled. Blocks past the ninth then follow the **Shulker boxes** choice.

If Axiom's hotbars stop accepting changes partway, Chroma Studio restores what it wrote. If it cannot restore everything, the message names up to three changed slots and their previous contents. The log lists all changed slots. **Fill** waits until **Undo** restores them. **Undo** can be tried again if the hotbars still do not accept changes.

## Undo

**Undo** in the hotbar dialog restores every slot touched by the last fill, regardless of the **Shulker boxes** choice. This includes slots used for blocks and shulker boxes, and stacks augmented by `/give`. The undo result message reports whether your inventory was restored too. Only the most recent fill can be undone, including a partial failure that could not restore everything. Leaving the world forgets the fill. **Undo** requires creative mode or operator rights. Axiom hotbars require creative mode and Axiom enabled in the world.

**Undo** restores saved slot contents, replacing items moved into those slots after the fill. It does not collect dropped items. They remain on the ground for pickup.

A notice at the top of the screen reports the number of blocks placed in the hotbar, then fades. Scrolling the hotbar shows each block's name. For Axiom hotbar fills, the notice names the hotbars that received the rest. Otherwise, the fill dialog reports where the rest went.
