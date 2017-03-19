# Welcome to Stonecraft

An InfiniMiner/Minecraft inspired game.

Copyright © 2016-2017 Andreas “MrCerealGuy” Zahnleiter [mrcerealguy@gmx.de](mailto:mrcerealguy@gmx.de)

Like in other block sandbox games, you can build and destroy blocks everywhere in a near infinite world. There are two game modes, in survival mode you can loose your life, so you have to fight against many creatures and hunger in a dangerous world with many dungeons and woods of spiders. In creative mode you have access to all blocks, items and tools to build all you can imagine. Choose if you want to play either as singleplayer or multiplayer on servers with your friends. If you like, you can run your own Stonecraft server.

Stonecraft is open-source and free, released under the GNU Lesser General Public License (LGPL).

# First steps

## Creating a world

First, before you can play, you have to create a world. In the world creation dialog you can select optional world generation settings.

![](https://mrcerealguy.github.io/stonecraft/gfx/wiki/createworld3.jpg)

Note: Some settings need huge cpu consumption so it can be laggy for most players.

## Basic Controls

Most of these can be changed in the “Change Keys” menu. The default and most important controls are:

| Control | Description |
| ------------- | ------------- |
|**W/A/S/D**| move|
|**Space**| jump|
|**Left mouse button**| Punch, mine blocks, move an item stack in an inventory|
|**Right mouse button**| use (e.g. open chest or furnace), place blocks, move one item or split items in an inventory|
|**Shift+Right mouse button**| place blocks|
|**Middle mouse button**| move 10 items in an inventory|
|**Mouse wheel**| select item in the hotbar|
|**0-9**| select item in the hotbar|
|**Q**| drop block, item or tool in hand|
|**I**| open or close the inventory menu|
|**T**| open the chat window|
|**Strg**| descend on ladders or sneak (walk slower, prevents falling off ledges)|
|**F9**| Cycle through minimap modes|
|**Shift + F9**| Change minimap orientation|
|**F12**| Take screenshot|
|**Esc**| Pause menu/abort/exit (pauses only singleplayer game)|

## Using blocks/items

Using refers to a specific activity with a block. The kind of activity depends on the block. Not all blocks can be used. By default, using is done by clicking with the right mouse button on the block that shall be used. 

By using, you can:

  * open and close Doors, Trapdoors and Fence Gates,
  * access a Chest’s, Locked Chest’s or Bones’ inventory,
  * access a Furnace’s menu,
  * access a Sign’s menu to edit its text,
  * access a Book’s menu to edit its text,
  * access the inventory of a Bookshelf or Vessels Shelf,
  * skip the night by sleeping in a Simple Bed or Fancy Bed,
  * make fire with Flint and Steel,
  * eat food, such as Apples or Bread.

![](https://mrcerealguy.github.io/stonecraft/gfx/wiki/inventory.png)

### Taking

You can take items from an occupied slot if the cursor holds nothing.

  * Left click: take entire item stack
  * Right click: take half from the item stack (rounding up if uneven)
  * Middle click: take 10 items from the item stack

### Dropping

You can drop items onto a slot if the cursor holds 1 or more items and the slot is either empty or contains an item stack of the same item type.

  * Left click: drop entire item stack
  * Right click: drop 1 item of the item stack
  * Middle click: drop 10 items of the item stack

### Exchanging

You can exchange items if the cursor holds 1 or more items and the destination slot is occupied by a different item type.

  * Left, middle and right click: exchange item stacks from cursor and from selected item slot

### Throwing away

If you hold an item stack and click with it somewhere outside the menu, the item stack gets thrown away into the environment.

### Automatic Transfer

You can automatically transfer an item stack to/from the player inventory to/from another item's inventory slot like a furnace, chest, or any other item with an inventory slot when that item's inventory is accessed. When transferring items to/from the furnace, items that can be smelted will automatically go to the input slot. Items in the furnace output slot will automatically go to the player inventory.

  * Shift+Left click: Automatically transfer item stack.

# Crafting

## Crafting grid and output slot

To be able to craft anything at all, you need a crafting grid. A crafting grid consists of a number of inventory slots and you can place and move and remove items from it like you can with an inventory. To craft, the items have to be arranged somehow in the crafting grid. Next to a crafting grid there is one output slot, in which the craft appears if you arranged the items in a valid way. Click on this symbol with the left mouse button to make this craft once. The needed items in the crafting grid will be used up. Click on the output slot with the middle mouse button to make this craft up to ten times (depending on how much items are left in the crafting grid). Crafting generally takes no time and you can use the resulting items immediately.

Crafting grids generally work like inventories. So a crafting grid found in your inventory menu can be used/abused as an extension of the player inventory.

![](https://mrcerealguy.github.io/stonecraft/gfx/wiki/craftingslot.png)

## Shaped and shapeless recipes

There are are two kinds of crafting recipes, _shaped ones_ and _shapeless ones_.

For a shaped recipe, the items have to be arranged into an exact pattern. If a crafting recipe takes up a smaller rectangle than the crafting grid, it can be moved on any part of the crafting grid. For example, a 2×2 recipe can be arranged on the top left, top right, bottom left or bottom right on a 3×3 crafting grid. If a crafting recipe uses more space than available in the crafting grid, you are unable to craft this item with it. You need a larger one.

For a _shapeless recipe_, the necessary items just have to be placed on any available slots of the crafting grid. Stacking items does not work, however.

Most crafting recipes are _shaped recipes_. If not noted otherwise, it is assumed that a crafting recipe is shaped.

## Example recipes

### Shapeless recipes

<table>
  <tr>
    <th>Item</th><th>Ingredients</th><th>Grid</th>
  </tr>
  <tr>
    <td>Bronze Ingot</td><td>Steel Ingot + Copper ingot</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/shapeless1.jpg"></td>
  </tr>
  <tr>
    <td>Bronze Ingot</td><td>Steel Ingot + Copper ingot</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/shapeless2.jpg"></td>
  </tr>
  <tr>
    <td>Bronze Ingot</td><td>Steel Ingot + Copper ingot</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/shapeless3.jpg"></td>
  </tr>
</table>

### Shaped recipes

<table>
  <tr>
    <th>Item</th><th>Ingredients</th><th>Grid</th>
  </tr>
  <tr>
    <td>Paper</td><td>Papyrus</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/shaped1.jpg"></td>
  </tr>
  <tr>
    <td>Paper</td><td>Papyrus</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/shaped2.jpg"></td>
  </tr>
  <tr>
    <td>Paper</td><td>Papyrus</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/shaped3.jpg"></td>
  </tr>
</table>

## Smelting

### Fuel

<table>
  <tr>
    <th></th><th>Block</th><th>Burning time in seconds</th><th>Items smelted for fuel</th>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Coal_block.png"></td><td>Coal Block</td><td>370</td><td>123​⅓</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Bucket_lava.png"></td><td>Lava Bucket</td><td>60</td><td>20</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Coal.png"></td><td>Coal Lump</td><td>40</td><td>13​⅓</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Jungle_Tree.png"></td><td>Jungle Tree</td><td>38</td><td>12​⅔</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Acacia_Tree.png"></td><td>Acacia Tree</td><td>34</td><td>11​⅓</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Tree.png"></td><td>Tree</td><td>30</td><td>10</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Pine_Tree.png"></td><td>Pine Tree</td><td>26</td><td>8​⅔</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Aspen_Tree.png"></td><td>Aspen Tree</td><td>22</td><td>7​⅓</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Cactus.png"></td><td>Cactus</td><td>15</td><td>5</td>
  </tr>
</table>

And many more...

### Recipes

<table>
  <tr>
    <th></th><th>Input</th><th></th><th>Output</th><th>Smelting time</th><th>Description</th>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Flour.png"></td><td>Flour</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Bread.png"></td><td>Bread</td><td>15s</td><td>Can be eaten to restore health.</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Cobblestone.png"></td><td>Cobblestone</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Stone.png"></td><td>Stone</td><td>3s</td><td>Used as decoration.</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Mossy_Cobblestone.png"></td><td>Mossy Cobblestone</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Stone.png"></td><td>Stone</td><td>3s</td><td>Used as decoration.</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Desert_Cobblestone.png"></td><td>Desert Cobblestone</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Desert_stone.png"></td><td>Desert Stone</td><td>3s</td><td>Used as decoration.</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Clay_Lump.png"></td><td>Clay Lump</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Clay_Brick.png"></td><td>Clay Brick</td><td>3s</td><td>Used to craft bricks.</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Copper_lump.png"></td><td>Copper Lump</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Copper_Ingot.png"></td><td>Copper Ingot</td><td>3s</td><td>Can be combined with a steel ingot to make a bronze ingot.</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Gold_lump.png"></td><td>Gold Lump</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Gold_ingot.png"></td><td>Gold Ingot</td><td>3s</td><td>Used for crafting Gold Block and Skeleton Key.</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/Skeleton_Key.png"></td><td>Skeleton Key</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Gold_ingot.png"></td><td>Gold Ingot</td><td>5s</td><td>Used for crafting Gold Block and Skeleton Key.</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Iron_lump.png"></td><td>Iron Lump</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Steel_Ingot.png"></td><td>Steel Ingot</td><td>3s</td><td>Used for crafting several items.</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Steel_bottle.png"></td><td>Heavy Steel Bottle</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Steel_Ingot.png"></td><td>Steel Ingot</td><td>3s</td><td>Used for crafting several items.</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Group_sand.png"></td><td>Sand/Desert sand</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Glass.png"></td><td>Glass</td><td>3s</td><td>Used as decoration or a building material.</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Pile_of_Glass_Fragments.png"></td><td>Pile of Glass Fragments</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Glass.png"></td><td>Glass</td><td>3s</td><td>Used as decoration or a building material.</td>
  </tr>
  <tr>
    <td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Obsidian_shard.png"></td><td>Obsidian Shard</td><td><img src="https://mrcerealguy.github.io/stonecraft/gfx/wiki/48px-Obsidian_glass.png"></td><td>Obsidian Glass</td><td>3s</td><td>Used as decoration or a building material.</td>
  </tr>
</table>

And many more…

## Chat

The in-game chat functionality allows players to communicate with each other with short text messages inside a server.

### Sending messages

First of all, before you can chat anything at all, you require the “shout” privilege. Don’t worry, most servers give you this privilege by default.

You can chat either by opening the chat window or the console which can be opened with the keys T or F10, respectively (assuming you use the default key bindings). Use the chat window or the console to enter a chat message. There are two kinds of chat messages, public ones and private ones.

**Public messages**

A public message is a message which is visible to all connected players.

**Ordinary public messages**

Your chat message is a normal public message if it doesn’t begin with a “/”. It appears like this in the chat log:

<code>
<player> message
</code>

Example: If you enter “Hello, how are you?” as MrCerealGuy, then this will appear in the chat log:

<code>
<MrCerealGuy> Hello, how are you?
</code>

**/me messages**

This function is more like a gimmick than anything else. A /me message is a special case of a public message. The only real difference from the ordinary one is its appearance in the chat log. A /me message can be entered with:

<code>
/me <message>
</code>

Replace “<message>” with the actual message. You will get a message in the chat log which looks like this:

<code>
* <player> <message>
</code>

Example: Assume you want to say that you think that Stonecraft is awesome, in the third person. If you enter “/me thinks Stonecraft is awesome.”, you get:

<code>
* MrCerealGuy thinks Stonecraft is awesome.
</code>

**Private messages**

A private message is a chat message which appears only on the chat logs of the sender and a chosen receiver of the message.

You can send a private message (PM) to someone by using the “/msg” server command. Say something in the form of:

<code>
/msg <player> <message>
</code>

Replace “<message>” by your actual message and “<player>” by the name of the player you want to send the message to. The message won’t be publicly visible in the chatlog and only appears to you and the other player. Be aware that the messages are not encrypted, so do not transfer really sensitive information using the private message feature.

Example: If your name is “MrCerealGuy” and you entered “/msg MrFr33maN I want to show you my hidden chest.”, then this will appear in the chat log of MrFr33maN:

<code>
PM from MrCerealGuy: I want to show you my hidden chest.
</code>