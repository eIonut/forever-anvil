## 1.2

- **Raid-ready:** an item you win on a roll now flies out of the roll window where you clicked Need or Greed, instead of from the middle of the screen. Works with the game's roll windows and ElvUI's.
- **A second copy is a real comet:** looting another copy of something you already carry that doesn't stack (a sword, a ring, a raid token) gets its own full comet into its own slot, with sparkles, and for epics the sound and screen glow. It used to arrive as a small "+1".
- **Comets for:** choose which items fly: all, white and up, green and up, or blue and up. Items below that just flash their slot. This replaces the "Grey items too" switch (if you had greys off, you get "White+").
- **Quest items in gold:** quest items, and items that start a quest, fly in quest gold with a "!", whatever "Comets for" says.
- **Selling to vendors:** items you sell fly out of your bags into the merchant, and the coins fly back into your money. `/comets test sell` shows it.
- **Bags full:** when an item doesn't fit, it flies at your backpack, bounces off with a red flash and "Bags full". `/comets test full` shows it.
- All three new effects can be switched off in the settings and the minimap menu.
- The settings page no longer comes up empty the first time you open it, and has a Discord link for questions and ideas.

## 1.1

- **Coin comets**: gold, silver and copper you loot or earn (vendors, quests, mail) fly into the money shown in your bags as little coins, with how much you got, like "+1g 20s". More money, more coins. Works with the game's bags, Bagnon, ElvUI and Baganator; turn it off under "Coin comets" in the settings or the minimap menu. `/comets test` shows a shower too.
- **ElvUI and Baganator bags**: comets now land in the exact slot in ElvUI's bag window and in Baganator's, as they already did with the game's bags and Bagnon. With your bags closed, they fly to the bag bar as before (ElvUI's included).
- Splitting a stack across slots no longer launches comets, and neither does dragging gear or bank items into your bags: an item you drop from the cursor is a move, not loot.

## 1.0.1

- Test comets (`/comets test`, the menu and the settings page) always show real items from your bags. A quality you carry nothing of borrows another item, instead of showing a question mark.

## 1.0

- **Loot Comets**: every item you loot flies out of the corpse (or the loot window) and into the exact bag slot it lands in, in a glow of its quality colour, and the slot flashes as it arrives. With your bags closed, it flies into that bag's button on the bag bar. Works with the game's bags and with Bagnon.
- Made for WoW: Forever, and listed for Retail and the Classic versions too (Classic Era, Burning Crusade, Wrath, Cataclysm and MoP Classic).
- Rare items land with sparkles; epic items with a bigger burst, a sound and a glow around the edges of the screen.
- More of something you already carry gets a small, quick comet and a "+3" over its slot.
- Items from vendors, quests, mail, trades and crafting fly too, out of the window they came from. Moving items around your bags, swapping gear and the bank are left alone.
- **Minimap button** with a menu: launch test comets, change the comet, trail, colour and landing with one click each, and switch things on and off. Right-click for all settings; drag to move it. Also in the addons button by the minimap on Retail.
- **Make it yours** (Esc → Options → AddOns → Loot Comets, or `/comets`):
  - **Comet**: a round icon, a square icon with a coloured border, or a glowing orb.
  - **Trail**: dots, a smooth streak, sparkle dust that drifts down, or none.
  - **Colour**: the item's quality, one colour you pick, or rainbow.
  - **Arc**: flat, normal or a high loop.
  - **Landing**: subtle, normal or big; sparkles and the epic screen glow can be turned off.
  - **Speed and size** sliders, grey items, the small stack comets, the counts and the sound.
  - Every change launches test comets so you see it at once; "Reset the look" puts it back. `/comets test` launches one comet of each quality any time.
