# 女神化与命令

右键光碟打开卡牌选择页。取消选择会保留光碟；确认后从背包扣一张同世代光碟，写入女神与世代。已有能力的玩家可以重选，变身中重选会先结束旧变身。选定后获得对应 Tier 1 武器，背包里已有同一件则跳过，背包满则掉落在脚下。

默认按 **V** 开始变身。HDD 槽显示女神名、剩余能量与倒计时。时长、飞行和掉落随世代变化，见[光碟与刻印装置](disks.md)。

## 女神与属性

下表为 Gen5 满额注册值。其他世代按 `1 + (注册倍率 − 1) × 世代系数` 换算，服务端用 `MULTIPLY_BASE` 加入增幅。装备及其他属性修饰器也会影响面板数值。每次应用前先清除旧的 `goddess_boost_` 修饰器，再按本次女神和世代写入。

| 显示名 | 枚举名 | 攻速 | 攻击 | 移速 | 护甲 | 护甲韧性 | 定位 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 原始之初 | `prototype` | ×3.0 | ×3.0 | ×3.0 | ×3.0 | ×3.0 | 纯测试用 |
| 绀紫之心 | `purple_heart` | ×1.25 | ×1.35 | ×1.3 | ×1.3 | ×1.2 | 均衡 |
| 圣黑之心 | `black_heart` | ×1.4 | ×1.45 | ×1.2 | ×1.15 | ×1.15 | 速攻 |
| 群白之心 | `white_heart` | ×0.75 | ×2.5 | ×1.05 | ×1.45 | ×1.3 | 重装 |
| 翡绿之心 | `green_heart` | ×1.45 | ×1.35 | ×1.5 | ×1.1 | ×1.1 | 速攻 |
| 绀紫妹妹（Nepgear） | `purple_sister` | ×1.3 | ×1.35 | ×1.25 | ×1.25 | ×1.2 | 均衡光剑 |
| 圣黑妹妹（Uni） | `black_sister` | ×1.4 | ×1.3 | ×1.35 | ×1.15 | ×1.15 | 敏捷步枪 |
| 群白妹妹·罗姆（Rom） | `white_sister_rom` | ×0.9 | ×1.4 | ×1.1 | ×1.45 | ×1.35 | 防御冰法 |
| 群白妹妹·拉姆（Ram） | `white_sister_ram` | ×1.05 | ×1.65 | ×1.2 | ×1.25 | ×1.2 | 进攻冰法 |

普通玩家在选择页可见四位 CPU 和四姐妹。原始之初供开发者测数值，选择页按配置文件 `config/miner_dimension_neptunia_dev_players.json` 中的玩家名判断是否展示。

## 死亡与重生

服务端在玩家死亡时按 UUID 缓存能力数据，重生时取出并恢复**是否拥有能力、所选女神、光碟世代**。旧变身的起始时间不会从死亡缓存恢复，服务端按未变身状态同步客户端；再次按 V 即可开始新一轮变身。飞行另有死亡事件清理。具体事件入口见 [Neptunia.java](../src/main/java/com/MinerDimensionNeptunia/NeptuniaMod/Neptunia.java)。

缓存仅用于同一服务端进程内交接。能力在存档中的读写由 [GoddessCapabilityImplementation.java](../src/main/java/com/MinerDimensionNeptunia/NeptuniaMod/capability/GoddessCapabilityImplementation.java) 负责。

## 管理员命令

| 命令（权限等级 2） | 效果 |
| --- | --- |
| `/neptunia goddess add <player> <type> [gen]` | 赋予或覆盖能力，结束当前变身。省略世代时为 **Gen1**。 |
| `/neptunia goddess clear [player]` | 清除能力，省略目标时清除自己。 |

`type` 使用上表枚举名，`gen` 接受 1～5，均有 Tab 补全。例如 `/neptunia goddess add Dev purple_heart 5` 用于测试满额属性。命令授予能力，初始武器由光碟选择流程发放。

[返回文档索引](README.md)
