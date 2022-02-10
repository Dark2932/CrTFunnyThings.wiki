# **当玩家站在方块上时，在此方块上持续生成特定物品**

_**[如何实现的 ?](https://github.com/Dark2932/CrTFunnyThings/blob/main/CrTFunnyThings/main/afkAutoSpawnItem.zs)**_

***

> **绑定方块**

格式 :
* `AFKAutoSpawnItem` - 全局函数 (zenClass)。
* `makeProduct` - 此方法的名称。
* `IBlock block` - 世界中所有与该方块相同的方块 (玩家脚下的方块)。
* `double seconds` - 生成一个物品需要的时间 (以秒为单位)。

`AFKAutoSpawnItem.makeProduct(IBlock block, double seconds);`

例子 :

`AFKAutoSpawnItem.makeProduct(<minecraft:lapis_block>.asBlock(), 10);`

每十秒在青金石块上生成一个物品。

此功能只是将该方块设定为可刷新物品的方块，并不能控制所刷物品！

***

> **生成物品**

**首先必须是创造模式 ！**

手持你想要生成的物品，然后按下 `Shift+右键` 以绑定物品至方块.

如果你想开启生成模式，你可以拿一个燧石然后 `Shift+右键` 该方块。

同理，关闭生成只需要重复上述步骤即可。

开关只有创造模式的玩家(即OP)才可以控制。

记住，玩家必须站在方块上或贴着方块，远离方块将不能生成物品！

***

# **_玩的开心 !_**