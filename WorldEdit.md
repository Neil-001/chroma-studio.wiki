WorldEdit turns a palette's entries and weights into a command you can copy or send.

Open WorldEdit from Palettes. Choose `//set`, `//replace`, `//walls`, `//outline` or `//overlay` from the row at the top. For `//replace`, enter the blocks to replace in the Replace field, such as `stone,andesite`. The field is greyed out for the other commands.

The command preview wraps between block IDs and colours the command, the blocks to replace, the shares and the block names differently. It keeps block-state properties. A palette of stone with weight 7 and andesite with weight 3 gives:

```
//set 70%stone,30%andesite
```

Entries that all have weight 1 use an unweighted pattern, such as `stone,andesite`. Other weights become whole percentages. Every entry gets at least 1%. With more than 100 entries, the pattern uses the weights directly, so it can't express their shares as percentages adding to 100.

If the command doesn't fit the preview, hover over it to see the whole command. A command too long for that scrolls in the preview instead. Copy always copies the whole command. Send sends it as chat, as if you typed it.

Sending needs WorldEdit on the server or in your singleplayer game, a suitable selection and permission for the command. Chroma doesn't check those for you. WorldEdit handles the command and any changes to blocks. Use WorldEdit's own undo for those changes.
