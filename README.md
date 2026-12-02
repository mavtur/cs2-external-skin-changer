# CS2 skin changer

This is a tutorial only. No file you can load in game is included. The method is not complete, and it is not a perfect description of every case.

The game already owns every finish. The changer only tells it which paint kit to build, then asks it to rebuild the weapon.

## Where the skins come from

Read two files out of `game/csgo/pak01_*.vpk`:

- `scripts/items/items_game.txt`
- `resource/csgo_<language>.txt`

The language file is whichever language you want the names in. English is `csgo_english.txt`, simplified Chinese is `csgo_schinese.txt`, traditional Chinese is `csgo_tchinese.txt`. Every language file uses the same keys. Only the text on the right changes, so the catalog is built once and the labels are swapped by opening another file.

From `items_game.txt`:

- `items` gives the definition index, the designer name (`weapon_ak47`), and `model_player`.
- `paint_kits` gives the integer paint kit id, `use_legacy_model`, and the wear remap.
- `client_loot_lists` and `item_sets` link a paint kit to the weapons that can wear it.
- `paint_kits_rarity` is the rarity.

From the language file, `PaintKit_*_Tag` and the weapon `SFUI_` tokens are the names shown in the menu. Look the same token up in `csgo_english.txt` or `csgo_schinese.txt` and you get that language.

A finish that is only listed under a knife, or a classic knife kit that is also used on guns (`aa_fade`, and the rest of that set), is attached to the knives by hand. Everything else comes from those two files. Paint kit `0` is the default weapon.

## How it gets onto the weapon

You do not draw the texture. The game composites it from the item's attribute list. Names, icons, and materials all read that list.

On the local player's weapons (`m_hMyWeapons`, plus the active weapon), match `m_iItemDefinitionIndex`. Then, on that `C_EconEntity`:

1. Write `m_nFallbackPaintKit`, `m_nFallbackSeed`, and `m_flFallbackWear`.
2. Set the item id high and low to `-1`, and mark the item initialized. With no inventory item, the game ignores the SOC and uses the fallback fields.
3. Select the mesh, then call `C_EconEntity::InitializeAttributes`.

`InitializeAttributes` copies paint, seed, and wear from the fallback fields into the attribute list and the game builds the finish for the mesh that is already selected.

Do this inside the game process, on the game thread. Those two calls are game functions.

## Which mesh

New finishes use mesh group `1`.

A kit with `use_legacy_model` was authored on the old CS:GO mesh. Select mesh group `2` with `SetMeshGroupMask` on the world model and the viewmodel, then call `InitializeAttributes`, then set the mask again. If the mask is applied after the rebuild, the name changes and the texture stays on the new UVs.

## Knives

A knife stays external. The model in the game is the knife the player is already holding, and that model is not replaced. The finish is drawn on top of that mesh. Nothing in the game is written, swapped, or changed for it.

## What each name is

`pak01_*.vpk`
The packed archives under `game/csgo`. The item list and the language files live in there.

`items_game.txt`
The game's item database. Weapons, paint kits, and which finish belongs on which gun.

`csgo_<language>.txt`
The display strings for one language. Same keys in every file. `csgo_english.txt` for English, `csgo_schinese.txt` for simplified Chinese, `csgo_tchinese.txt` for traditional Chinese. Any other `csgo_*.txt` in `resource/` is another language.

`items`
One entry per weapon, glove, and knife. The key of the entry is the definition index.

Definition index
The integer the game uses for that item. It is what you later match against the weapon in the player's hands.

Designer name
The internal name, not the translated one. `weapon_ak47` is the AK-47. It stays the same in every language.

`model_player`
The path of the model shown on the player for that item.

`paint_kits`
One entry per finish. The key of the entry is the paint kit id.

Paint kit id
The integer stored on a weapon to say which finish it wears. `0` is no finish.

`use_legacy_model`
Set on finishes that were made for the old CS:GO mesh. Those need mesh group `2`. The others use mesh group `1`.

Wear remap
The float range of wear for that finish, from factory new toward battle-scarred.

`client_loot_lists` and `item_sets`
The lists that say which paint kit ships on which weapon. This is how a finish is attached to an AK-47 and not to every gun.

`paint_kits_rarity`
The tier of the finish: consumer, industrial, mil-spec, restricted, classified, covert.

`PaintKit_*_Tag`
The language-file key for a finish name. The `*` is the paint kit's token, the same token in English and in Chinese.

`SFUI_` token
The language-file key for a weapon name. The item points at it. The language file supplies the words.

`m_hMyWeapons`
The list of weapons the local player currently owns.

Active weapon
The weapon in the player's hands.

`m_iItemDefinitionIndex`
The definition index on a live weapon. That is how you know the entity is an AK-47, or a knife.

`C_EconEntity`
The weapon entity. The paint fields and the item view sit on it.

`m_nFallbackPaintKit`
The paint kit id the game uses when the weapon is not a real inventory item.

`m_nFallbackSeed`
The pattern seed. It picks the position of the pattern inside the ranges stored on the paint kit.

`m_flFallbackWear`
The wear, inside the remap range of that paint kit.

Item id `-1`
High and low item id both set to `-1`. The weapon is then not an inventory item, so the game reads the fallback fields.

SOC
The inventory. A real owned item comes from there. With the item id at `-1`, that path is skipped.

`InitializeAttributes`
The game function that copies paint, seed, and wear into the attribute list and builds the material.

Attribute list
What the game actually reads to name the item and to composite the texture.

Mesh group `1`
The current weapon mesh.

Mesh group `2`
The old CS:GO mesh. Legacy finishes are authored on it.

`SetMeshGroupMask`
Selects which of those two meshes is shown, on the world model and on the viewmodel.
