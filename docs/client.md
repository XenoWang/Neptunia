# 角色与界面开发

## 添加角色

1. 在 [GoddessType.java](../src/main/java/com/MinerDimensionNeptunia/NeptuniaMod/util/GoddessType.java) 中增加枚举值。在 [GoddessRegistry.java](../src/main/java/com/MinerDimensionNeptunia/NeptuniaMod/goddess/GoddessRegistry.java) 注册女神的名字、介绍、属性倍率与初始武器。沿用现有状态字段的角色复用现有网络包。
2. 新武器先在 [Neptunia.java](../src/main/java/com/MinerDimensionNeptunia/NeptuniaMod/Neptunia.java) 中注册，再用 `setStarterWeapon` 引用对应 Tier 1 项，例如绀紫之心使用 `Neptunia.NEPTUNE_SWORD_TIER1`。角色数值见[女神表](transformation.md)。
3. 将立绘放入 [textures/gui/goddess/](../src/main/resources/assets/miner_dimension_neptunia/textures/gui/goddess/)，以枚举小写名命名。建议 512×512 PNG，在 `setArtTexture` 传入实际宽高。四姐妹未配置正式立绘，卡牌显示各自的初始武器。
4. 在[配色表](../src/main/resources/assets/miner_dimension_neptunia/config/goddess_colors.json)中添加同名键。`main`、`secondary` 为填充主副色，`border`、`text`、`background` 分别控制边框、文字及背景。使用 `#RRGGBB`。

## 选择界面与 HDD 槽

[GoddessSelectionScreen.java](../src/main/java/com/MinerDimensionNeptunia/NeptuniaMod/client/gui/GoddessSelectionScreen.java) 按可用空间分页，每行最多四张卡牌。每张卡包含名字、立绘和可换行介绍，文字按卡宽选取四档字号。悬停可查看完整说明。

[ClientEvents.java](../src/main/java/com/MinerDimensionNeptunia/NeptuniaMod/client/ClientEvents.java) 使用 `RenderGuiEvent.Post` 绘制变身 HUD。[GoddessHudRenderer.java](../src/main/java/com/MinerDimensionNeptunia/NeptuniaMod/client/gui/GoddessHudRenderer.java) 在右下方绘制女神名称、横向五段能量、百分比和剩余时间。打开其他界面时隐藏。有效缩放等于用户设置乘以 GUI 宽度系数（≤640 为 0.60，≤960 为 0.78，其余为 1.0）。

| 客户端配置项 | 范围 | 默认值 |
| --- | --- | ---: |
| `hud.offsetX` | 0～500，从右缘偏移 | 20 |
| `hud.offsetY` | 0～500，从底部偏移 | 70 |
| `hud.scale` | 0.5～2.0 | 1.0 |

配置入口是 `ModConfigScreen`，滑条在 `client/gui/config/HudConfigModule.java`，范围与默认值在 `config/GoddessConfig.java`。增加配置页时实现 `ConfigModule` 并登记到 `Modules`。开发客户端保存到 `run/config/`。

贴图和语言文件可通过 F3+T 重载；HUD 配色由 `GoddessColorConfig` 从类路径加载，当前未接入 F3+T。修改配色后同步资源并重启开发客户端。按键见 `client/KeyBindings.java` 和 `lang/`。

[返回文档索引](README.md)
