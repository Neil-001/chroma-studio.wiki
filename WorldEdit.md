**WorldEdit** in **Palettes** opens a command builder. It converts a palette's entries and weights into a command for copying or sending.

The command selector offers `//set`, `//replace`, `//walls`, `//outline`, and `//overlay`. The **Replace** field accepts blocks such as `stone,andesite` for `//replace`. It is disabled for the other commands.

The preview wraps between block IDs and uses different colours for the command, blocks to replace, shares, and block names. The command retains block-state properties. Stone with weight 7 and andesite with weight 3 produce:

```
	//set 70%stone,30%andesite
```

When all entries have weight 1, the pattern has no weights, for example `stone,andesite`. Other weights become whole percentages, with at least 1% per entry. For more than 100 entries, the pattern uses the weights directly instead of percentages that add to 100.

Hovering over a command that does not fit the preview shows the whole command. Longer commands scroll in the preview. **Copy** copies the whole command. **Send** sends it as chat, as if you typed it.

Sending requires WorldEdit on the server or in the singleplayer game, a suitable selection, and permission for the command. Chroma Studio does not check these conditions. WorldEdit handles the command and block changes. WorldEdit's undo reverses those changes.
