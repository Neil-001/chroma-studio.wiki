Hotbar fill puts a palette or gradient's blocks into your hotbar and can restore the slots it replaced.

Open Hotbar in Palettes or Fill hotbar in Gradient, then press Fill. It needs creative mode or operator rights. The control stays greyed out with a reason otherwise.

The first nine entries with items go into the hotbar in order, one item per slot. Unknown blocks and blocks without items, such as water, are skipped. Slots beyond the last entry stay as they were. Weights don't change the items, and placed-state properties don't configure them.

## The rest of a palette

Shulker box for the rest is on by default. Up to 27 further entries go into one shulker box in the first empty main-inventory slot. If there is no free slot, the overflow is left out. Entries beyond that box's capacity are left out too. The reply tells you what fitted.

Turn that setting off to fill only the hotbar.

In creative, the mod uses inventory packets. For operators in survival, it sends `/item replace` commands as the player. The success replies stay out of chat. Errors still show.

## Undo

Press Undo in the hotbar dialog to restore every slot the last fill touched, including the slot used for its shulker box. Only the most recent successful fill can be undone. Leaving the world forgets it. Undo still needs creative mode or operator rights.

Undo restores the saved contents of those slots, so it also replaces items you move into them after the fill.

![The hotbar strip names the blocks just filled into its slots.](https://raw.githubusercontent.com/Neil-001/chroma-studio/main/listing/gallery/08-eyedropper.jpg)

A strip above the hotbar names each filled slot for a few seconds, then fades.
