# **Spawning specific item continuous at player's feet when player is afk.**

_**[How is it implemented ?](https://github.com/Dark2932/CrTFunnyThings/blob/main/CrTFunnyThings/main/AFK_Place.zs)**_

***

> **Binding the block**

Format :
* `AFKPlace` - Global fucntion.
* `makeProduct` - Name of this method.
* `IBlock block` - All blocks which are same as this block in the world.
* `Double second` - The seconds of spawning an item.

`AFKPlace.makeProduct(IBlock block, Double second);`

Example :

`AFKPlace.makeProduct(<minecraft:lapis_block>.asBlock(), 10);`

It will spawn an item on the lapis block every 10 seconds.

***

> **Spawning the item**

Holding the item which you want to spawn, then facing the block and press `shift + right-click` to bind it.

If you want to start spawning, you can use flint to do that (Also need to press `shift + right-click`).

If you want to close, just do same actions.

***

# **_Enjoy it !_**