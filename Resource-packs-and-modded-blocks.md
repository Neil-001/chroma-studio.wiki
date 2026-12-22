Chroma Studio reads loaded block textures. Resource packs and modded blocks can change its matches.

## What the index includes

Normal matching covers blocks with items in creative tabs other than **Operator Utilities**, plus water and lava. Modded blocks join automatically. Before entering a world, creative tabs are not ready. The index temporarily treats every block with an item as listed.

**Technical blocks** adds blocks outside those ordinary tabs. **Creative-only blocks** is a separate, hand-kept classification of blocks survival players cannot obtain or place as those states. It includes bedrock, reinforced deepslate, end portal frames, spawners, trial spawners, vaults, petrified oak slabs, and infested blocks. The classification does not check each block's loot table.

Each block normally appears once, with its closest retained state. Blocks that look the same share a row. **List states separately** shows states separately. States that use the same face textures share an entry. **States per block** defaults to eight and allows 1 to 8. The index does not cover every possible state variation.

Blocks drawn without a block model use their particle texture as a guess. Match excludes them unless **Chests and banners** is on and the other filters allow them. The defaults also leave them out by kind and through **Reacts**. Bells also need that filter because their model shows only the support frame. Signs and beds have block models in 26.4, 26.3, and 26.2 and don't need that filter. In 1.21.11 and 1.21.1, they have no block models. Their colours use particle texture guesses, like chests, and require **Chests and banners**. Gradient includes blocks covered by **Chests and banners**, including bells, only while that filter is on. Other blocks whose model draws nothing are excluded.

Custom tint code or unusual models can produce approximate colours. If a texture cannot be read, the index can fall back to the block's map colour. Material sets use block ID naming rules, so a custom family can be incomplete.

## Reload and cache

The index builds in the background after a resource reload. Match shows progress. The last finished index continues to answer while the next one builds. **Rebuild on reload** is on by default. Turning it off keeps the existing index during later reloads.

Cached texture pixels live in `<game>/config/chromastudio/cache/`, or the **Cache folder** override. The key includes selected pack IDs, mod versions, and animated averaging. Matching statistics are calculated again from those pixels.

Changing the selected packs rebuilds the index. Editing a pack in place can leave old cached pixels because its ID has not changed. **Refresh** beside **Reset** in the **Block index** settings rebuilds in the background. It reads every texture afresh, bypassing the cache.

**F3 + T** reloads Minecraft's resources and rebuilds the index when **Rebuild on reload** is on. It does not guarantee a new read of a pack edited under the same ID.

## Recipe viewers

**R** looks up the recipe of a hovered Match result. **Look up a block's recipe** under Chroma Studio in the game's key binds controls that key.

JEI and REI are optional. Each needs a release and dependencies for the Minecraft line. Their integrations are the same on every line. Chroma Studio tries a ready JEI first, then REI. EMI lookup is untested on every supported line.

Without a viewer, Match prompts you to install one. The rest of the mod works without it.
