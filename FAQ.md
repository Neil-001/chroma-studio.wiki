## Does the server need it?

No. Chroma Studio runs on your client. Matching, palettes, and exports work on a server without it. Getting items, dyeing, hotbar fill, and the shade scroll require creative mode or operator rights. The [[Axiom]] tools have Axiom's server requirements.

## Does it build the palette in the world?

Chroma Studio exports schematics. **Export and place** loads a placement into Litematica or Forgematica without placing world blocks. WorldEdit's **Send** asks the server to run the displayed command. Chroma Studio's tools in Axiom's editor change blocks through Axiom, which provides undo. See [[Export and Litematica]], [[WorldEdit]], and [[Axiom]].

## Why is a bookshelf a poor match for its average colour?

A bookshelf contains several colours. At close viewing distances, matching compares their shares. A greater viewing distance compares how the whole block looks from farther away. See [[Texture and viewing distance]].

## Why does grass change colour?

The biome changes its tint. **Chosen** compares blocks in a selected biome. **All biomes** shows the range but scores blocks where you stand. See [[Biome tints]].

## Why is my list empty?

The index may still be building, or filters may leave no candidates. **Reset filters** under **More…** clears them. A gradient may need another **Kind** or fewer steps. See [[Match]] and [[Gradient]].

## Why doesn't Match list sand, copper, or stairs?

Match starts on the kind **Block** and leaves out blocks that fall, change by themselves, or react. **All kinds** adds other shapes. The **Leave out** chips under **More…** bring the rest back. [[Settings]] has the defaults for both. See [[Match]].

## Why can't I change a preset?

Presets are read-only. **Copy** makes an editable version. Adding a Match result while a preset is selected also starts an editable palette. See [[Palettes]].

## Where are my palettes and schematics?

Palettes are in `<game>/config/chromastudio/palettes/`. Schematics use the **Export folder** override, Litematica's folder when available, or `<game>/schematics/`. See [[Sharing palettes]] and [[Export and Litematica]].

## Why didn't a changed texture update?

A pack edited under the same ID can retain cached pixels. **Refresh** in the **Block index** settings reads every texture afresh. See [[Resource packs and modded blocks]].

## Why are chests missing?

Their colour is a guess from a particle texture. To list them, choose **All kinds**, then open **More…**, turn on **Chests and banners**, and turn off **Reacts**. See [[Resource packs and modded blocks]].

## Why don't C and X work in the world?

On Fabric for 1.21 and 1.21.1, the game's **Save Hotbar Activator** and **Load Hotbar Activator** use the same keys. Those versions run one bind per key. Rebinding either side in **Key Binds** fixes it. See [[Keys and commands|Keys-and-commands#keys]].

## Why doesn't R open a recipe?

Recipe lookup requires a viewer for your Minecraft line and a hovered Match result. The **Look up a block's recipe** binding determines which key opens recipes. JEI and REI have tested integrations. See [[Resource packs and modded blocks]].
