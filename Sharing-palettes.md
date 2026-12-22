**Share** copies a palette as one line of text and can save it as a picture. A palette's JSON file also contains its tags and notes.

## Share strings

In **Palettes**, **Share** copies the string and opens a dialog with the [palette card](#palette-cards). The **Import** dialog accepts a string through **Paste** or the usual paste key. It shows the palette's name and block count when it reads the string, or explains an error. **Import** is disabled until the field contains a readable share string or file path. Import adds the palette as an editable palette.

```
	chroma1:stone,andesite*3,oak_log[axis=y]/Castle
```

The entry form is `block_id[property=value,property=value]*weight`. Properties and weight are optional. Commas separate entries. A `/` after the entries starts the optional name.

- `chroma1:` is the format prefix.
- Minecraft blocks can omit `minecraft:`. Modded blocks retain their namespace.
- Properties go inside brackets, separated by commas.
- The weight follows the closing bracket when properties are present. It must be a whole number of at least 1. The default is 1.
- The first `/` starts the name. A slash inside a block ID is written as `%2F`.
- Share strings do not include tags or notes.

These strings show entries, weights, properties, and a modded block ID:

```
	chroma1:stone,andesite
	chroma1:stone*7,andesite*3/Walls
	chroma1:oak_log[axis=x]*2,oak_planks/Timber
	chroma1:example:stone%2Fpolished*2/Modded stone
```

The last example represents `example:stone/polished` and requires a mod that supplies that block. Import retains unknown IDs so palettes can move between instances.

The chain block is `minecraft:chain` on 1.21.1 and `minecraft:iron_chain` on newer supported versions. Share strings use `chain` or `iron_chain` accordingly. The Industrial preset uses the appropriate ID for each version.

## Palette cards

![The Medieval palette's card, with a house, its blocks, their colours, and a black and white strip.](images/palette-card.png)

A palette card is a picture that others can import. **Save card** in the **Share** dialog writes it as a PNG in `<game>/screenshots/`, with a name such as `chroma-medieval-palette.png`. It never overwrites an existing picture. **Open folder** then opens that folder.

The black and white strip holds the palette's name, blocks, weights, and house choices. It also holds block colours, which help to [[replace missing blocks|Palettes#replace-missing-blocks]]. Tags and notes aren't on the card.

To import a card, choose the picture with **Import**. Dropping it on the Chroma Studio window opens the same dialog with its path filled in. PNG and JPG pictures work. The strip still reads after a chat app compresses the picture or shrinks it to half size. The picture must show the whole strip. A card can't hold a very long palette, and the dialog then offers only the share string.

## JSON files

Palettes save automatically as individual JSON files in `<game>/config/chromastudio/palettes/`. File names are based on palette names, with numbered suffixes when needed. A file contains its palette's entries, weights, tags, and notes. The folder can be backed up or files shared.

**Import** accepts the path of a JSON file or palette card. **Choose file…** opens the system file dialog. On Linux, see [[Palettes]] if the dialog does not open. The field accepts a share string, but not JSON file contents. There is no separate JSON export button.

A file looks like this:

```json
	{
		"format": 1,
		"name": "Timber",
		"tags": ["wood", "warm"],
		"notes": "Logs for the frame.",
		"entries": [
			{"block": "minecraft:oak_log", "properties": "axis=x", "weight": 2},
			{"block": "minecraft:oak_planks", "properties": "", "weight": 1}
		]
	}
```

The format number must be 1. Properties are a string of comma-separated pairs. A missing optional field uses its default. The mod also saves a `colour` for each entry it can read and a `house` object with your choices for the [[House layout|Palettes#house]]. Unknown block IDs remain in the palette, but tools that need an installed block omit them.

[[Export|Export and Litematica]] writes schematics rather than palette files.
