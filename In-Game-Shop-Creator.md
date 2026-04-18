# In-Game Shop Creator

The shop creator lets you build and save shops entirely in-game — no YAML editing required.

## Getting the Creator Wand

If you have the `lofishop.creator` permission:
```
/lofishop givecreator
```
Or to give it to another player:
```
/lofishop givecreator <playername>
```

You receive a **Nether Star** (golden glow) — this is the creator wand.

## Opening the Editor

- **New shop:** Right-click with the creator wand.
- **Edit existing shop:** `/lofishop edit <shopId>`

## Main Shop Editor

A 54-slot GUI opens with the following layout:

```
[Name] [ID] [Rows] [Admin] [Filler] [ ] [ ] [ ] [Cancel]
[Product 1] [Product 2] ... [Product N] [+ Add]
...
[◀ Prev]  [ ]  [ ]  [ ]  [Save]  [ ]  [ ]  [ ]  [Next ▶]
```

| Slot | Item | Action |
|---|---|---|
| 0 | Name tag | Click → type new shop name in chat |
| 1 | Paper | Click → type custom shop ID in chat |
| 2 | Comparator | Click → type number of rows (1–6) |
| 3 | Beacon | Click → toggle Admin Shop on/off |
| 4 | Glass pane | Click → type filler material name |
| 8 | Barrier | Cancel and discard session |
| 9–44 | Products | Left-click to edit, Shift-click to remove |
| First empty slot | Lime glass pane | Click to add a new product |
| 45 | Left arrow | Previous page |
| 49 | Lime/Red wool | **Save shop** (green when valid) |
| 53 | Right arrow | Next page |

**Tips:**
- The shop ID auto-derives from the name (lowercase, spaces → underscores). Override it by clicking the Paper slot.
- The Save button is red when required fields are missing, green when the shop is ready.
- Type `cancel` at any chat prompt to abort and return to the GUI.

## Product Editor

Clicking a product (or the green "add" slot) opens the 27-slot product editor:

```
[Buy $] [Sell $] [Amount] [Buy Tiers] [Sell Tiers] [Buy Limit] [Sell Limit] [Reset] [ ]
[ ]     [ ]      [ITEM]   [ ]         [ ]           [ ]         [ ]          [ ]    [ ]
[Back]  [ ]      [ ]      [ ]         [ ]           [ ]         [ ]          [ ]  [Save]
```

| Slot | Item | Action |
|---|---|---|
| 13 | Your item / green glass | Click an item in your **bottom inventory** to set it |
| 0 | Gold Ingot | Click → type buy price (`none` to disable) |
| 1 | Iron Ingot | Click → type sell price (`none` to disable) |
| 2 | Comparator | Click → type default amount per click |
| 3 | Ladder | Click → type buy tiers, comma-separated (e.g. `1,8,16,64`) or `none` |
| 4 | Hopper | Click → type sell tiers, comma-separated or `none` |
| 5 | Barrier | Click → type personal buy limit per reset period (`-1` = unlimited) |
| 6 | Barrier | Click → type personal sell limit per reset period (`-1` = unlimited) |
| 7 | Clock | Click → cycle reset type: NEVER → DAILY → WEEKLY |
| 18 | Left arrow | Back to main editor |
| 26 | Lime/Red wool | Save product (green when item + at least one price are set) |

## Setting an Item

1. Have the item anywhere in your inventory (hotbar or main inventory slots).
2. With the product editor open, **click that item in your bottom inventory** (the lower half of the screen).
3. The centre slot (slot 13) updates to show your item.
4. For custom plugin items (MMOItems, Oraxen, etc.), the lore confirms which plugin was detected and what data was captured.
5. The item stays in your inventory — only a copy is captured.

## Setting Quantity Tiers

When buy tiers are set (e.g. `1,8,16,64`), clicking the product in the shop opens a sub-menu where the player selects how many to buy. Price scales proportionally.

Leave tiers empty to buy/sell a fixed `amount` per click.

## Save Flow

1. Set the item + at least one price in the product editor.
2. Click **Save Product** (slot 26).
3. Repeat for all products.
4. Back in the main editor, click **Save Shop** (slot 49).
5. The shop YAML is written to `plugins/LofiShop/shops/<id>.yml` and loaded immediately — no `/reload` needed.

## Editing an Existing Shop

```
/lofishop edit <shopId>
```

The creator opens pre-filled with all existing shop data. You can change the name, ID (rename), rows, products, or any other field. If you change the ID, the old file is deleted and all block shops are migrated to the new ID automatically.

## Deleting a Shop

```
/lofishop delete <shopId>
```

Removes the YAML file and all associated block shops in the world.
