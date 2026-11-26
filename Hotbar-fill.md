Hotbar fill puts a palette or gradient's blocks into your hotbar and can restore the slots it replaced.

Open Hotbar in Palettes or Fill hotbar in Gradient, then press Fill. It needs creative mode or operator rights. The control stays greyed out with a reason otherwise.

The first nine entries with items go into the hotbar in order, one item per slot. Unknown blocks and blocks without items, such as water, are skipped. Slots beyond the last entry stay as they were. Weights don't change the items, and placed-state properties don't configure them.

## The rest of a palette

Shulker boxes in the dialog chooses where the blocks past the ninth go. It is the same choice as Shulker boxes in a hotbar fill in [[Settings]], and it starts on Never.

| Choice | What happens to the rest |
|---|---|
| Never | Each block takes a free main-inventory slot, in order. Blocks with no slot are dropped at your feet. |
| When full | The same, while every block has a slot. If they don't all fit, the last free slots hold shulker boxes for the blocks that have no slot. |
| Always | All of them go into shulker boxes, 27 to a box, in as many boxes as that takes. |

A shulker box needs a free slot too. One that has none is dropped at your feet with its blocks inside.

In 1.3.0, the dialog shows a row for each place the blocks go, with its count and the blocks themselves. Hover a block for its name. Blocks that may drop at your feet get a row of their own and a warning. For a fill of nine blocks or fewer, the overflow settings are greyed out.

The reply says how many blocks went into the hotbar, into slots and into boxes, and how many blocks or boxes were dropped.

In creative, the mod uses inventory packets, and drops with the packet the creative inventory uses. The game accepts about 70 such drops at once. Any beyond that are left out, and the reply says how many. On 1.21.1 the mod can't tell how many the server will take, so it sends them one every two seconds instead, which the server keeps up with even at half speed; the last ones land a while after the reply. Undo forgets any still waiting. A server running far behind, or your own drops from the creative inventory in between, can still cost a stack.

For operators in survival, it sends `/item replace` commands as the player, and `/give` for what has no slot. `/give` adds a block to a stack of the same block if one has room, and drops it otherwise. The success replies stay out of chat. Errors still show.

## Axiom's hotbars

With [[Axiom]] on 26.3 with Fabric, a fill can put the blocks past the ninth into Axiom's extra hotbars instead. Turn on Axiom hotbars in the fill dialog, or Axiom hotbars in a hotbar fill in [[Settings]]. It starts off.

The first nine blocks go into the hotbar you hold, and the rest nine to each into the Axiom hotbars after it. The dialog names those hotbars and notes that shulker boxes are off. It warns when the fill will replace something other than the block it would put in a slot. To reach them, open Axiom's menu with its key, Left Alt by default, and scroll. Undo puts back what the fill replaced, even after you have switched to another hotbar.

It needs creative mode, and Axiom must be on in this world, as on a server that allows Axiom's hotbars. With an Axiom version whose hotbars Chroma Studio doesn't know, the option is greyed out and the blocks past the ninth go by the Shulker boxes choice.

If Axiom's hotbars stop taking changes partway, Chroma Studio puts back what it wrote. When it can't, the message names up to three of the slots still changed, with what they held, and the log lists them all. Fill then waits until Undo has put them back. Press Undo again if Axiom's hotbars still aren't taking changes.

## Undo

Press Undo in the hotbar dialog to restore every slot the last fill touched, whatever the Shulker boxes choice. That includes the slots it used for blocks and shulker boxes, and a stack `/give` added to. The reply says whether your inventory was restored too. Only the most recent fill can be undone, including one that failed partway and couldn't put everything back. Leaving the world forgets it. Undo still needs creative mode or operator rights, and for Axiom's hotbars, creative mode and Axiom on in this world.

Undo restores the saved contents of those slots, so it also replaces items you move into them after the fill. It doesn't collect what the fill dropped. Those items stay on the ground, and you pick them up as usual once you have room.

A notice at the top of the screen says how many blocks went into the hotbar, then fades. Scroll the hotbar to see each block's name. When a palette fills Axiom's hotbars, the notice names the hotbars that took the rest. The fill dialog reports where the rest went otherwise.
