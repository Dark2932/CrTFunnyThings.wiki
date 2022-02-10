# **Spawning specific item continuous on the block when there is a player.**

_**[How is it implemented ?](https://github.com/Dark2932/CrTFunnyThings/blob/main/CrTFunnyThings/main/afkAutoSpawnItem.zs)**_

***

> **Binding the block**

Format :
* `AFKAutoSpawnItem` - Global fucntion (zenClass).
* `makeProduct` - Name of this method.
* `IBlock block` - All blocks which are same as this block in the world.
* `double seconds` - The seconds of spawning an item.

`AFKAutoSpawnItem.makeProduct(IBlock block, double seconds);`

Example :

`AFKAutoSpawnItem.makeProduct(<minecraft:lapis_block>.asBlock(), 10);`

It will spawn an item on the lapis block every 10 seconds.

This function only sets the block as a spawnable block, and it can't control the item!

***

> **Spawning the item**

**You must be in creative mode !**

Holding the item which you want to spawn, then facing the block and press `shift + right-click` to bind it.

If you want to start spawning, you can use flint to do that (Also need to press `shift + right-click`).

If you want to close, just do same actions.

Only the player in creative mode can control it.

Player must stand on the block or close to it !

***

# **_Enjoy it !_**