# 光碟与刻印装置

## 五代光碟

| 世代 | 增幅系数 | 持续时间 | 变身飞行速度 | 结构宝箱掉率 |
| --- | ---: | ---: | --- | --- |
| Gen1 | 0.15 | 1 分钟 | 无 | 地牢 2%、废弃矿井 2%、沙漠神殿 3% |
| Gen2 | 0.35 | 3 分钟 | 无 | 下界要塞 6%、堡垒遗迹藏宝箱 10% |
| Gen3 | 0.50 | 6 分钟 | 无 | 预留给新维度 |
| Gen4 | 0.75 | 12 分钟 | ×1.0（0.05） | 末地城 35% |
| Gen5 | 1.00 | 30 分钟 | **×1.2（0.06）** | 预留给新维度 |

五代均已注册，可在 Neptunia 创造标签页查找。掉落只注入指定战利品表。调整概率见[战利品配置](../src/main/resources/data/miner_dimension_neptunia/loot_modifiers)，新增配置还要加入[启用列表](../src/main/resources/data/forge/loot_modifiers/global_loot_modifiers.json)。

速度按原版基速 0.05 乘以[世代枚举](../src/main/java/com/MinerDimensionNeptunia/NeptuniaMod/util/GoddessDiskGen.java)的倍率计算。[飞行处理器](../src/main/java/com/MinerDimensionNeptunia/NeptuniaMod/item/usable/GoddessFlightHandler.java) 在服务端每 tick 检查仍在变身的玩家，Gen4/5 同时设置飞行权限和飞行状态，并在值变化时同步。解除时生存玩家失去变身飞行，创造和旁观玩家保留原有飞行权限，速度恢复为 0.05。

## 隐藏合成与 JEI

在 3×3 工作台按下表摆放材料，四角留空。每次成功合成一张光碟消耗一次刻印次数。刻印装置共 MK1～MK5 五种，新装置可用十次，第十次合成后消失。目前有以下三条[配方](../src/main/resources/data/miner_dimension_neptunia/recipes)。

| 产物 | 中心 | 上 | 左、右各一个 | 下 |
| --- | --- | --- | --- | --- |
| Gen1 | MK1 | 紫水晶碎片 | 金锭 | 金锭 |
| Gen2 | MK2 | 下界石英 | 烈焰粉 | 萤石粉 |
| Gen4 | MK4 | 龙息 | 紫颂果 | 爆裂紫颂果 |

这三条配方对原版配方书和 JEI 隐藏，仍可手动合成。安装 JEI 后可以搜索光碟并查看各自的来源提示。Gen3/5 配方与刻印装置的怪物掉落均待后续添加。

[返回文档索引](README.md)
