# 开发与项目结构

安装 JDK 17，在项目根目录运行 Gradle Wrapper。Minecraft、Forge、official mappings 和可选 JEI 的版本见 [gradle.properties](../gradle.properties)。

```powershell
.\gradlew.bat build
.\gradlew.bat runClient
.\gradlew.bat runClient -PmcUsername=Dev
```

Linux/macOS 使用 `./gradlew`。开发客户端通过 Gradle 运行时依赖加载 JEI；打包的模组 JAR 不内置 JEI。构建产物位于 `build/libs/`。

## 目录导航

```text
src/main/java/com/MinerDimensionNeptunia/NeptuniaMod/
├── capability/      # 女神化能力系统（附加到玩家、NBT 读写、序列化）
├── client/          # 客户端代码
│   └── gui/         #   界面与渲染
│       └── config/  #     配置界面模块
├── command/         # 命令（/neptunia goddess ...）
├── compat/          # 第三方模组兼容
│   └── jei/         #   JEI 插件（隐藏配方 + 获取提示）
├── config/          # 配置定义（ForgeConfigSpec）
├── entity/          # 弹射物行为
├── goddess/         # ★ 女神数据模型与注册中心（新增女神核心入口）
├── item/            # 物品与创造模式标签页注册中心
│   ├── ingredient/  #   材料类物品（合成 / 升级素材）
│   ├── usable/      #   可使用物品（右键触发效果，如女神磁盘）
│   └── weapon/      #   女神专属武器与伪耐久逻辑
├── loot/            # 战利品修改器注册（按维度向宝箱注入各世代女神磁盘）
├── network/         # 网络同步包（变身请求 / 类型选择 / 能力同步）
├── recipe/          # 自定义配方序列化器（女神磁盘隐藏合成配方）
└── util/            # 工具类（GoddessType 枚举）

src/main/resources/
├── assets/miner_dimension_neptunia/
│   ├── config/      #   女神化条颜色配置
│   ├── lang/        #   语言文件（en_us / zh_cn）
│   ├── models/item/ #   物品模型
│   └── textures/
│       ├── gui/goddess/  # 女神立绘
│       └── item/
│           ├── important_item/  # 光碟与刻印装置
│           └── weapon/          # 武器贴图
├── data/
│   ├── forge/loot_modifiers/       # 战利品修改器启用列表
│   └── miner_dimension_neptunia/
│       ├── loot_modifiers/         # 战利品修改器配置（各维度宝箱 × 各世代磁盘）
│       └── recipes/                # 合成配方
└── META-INF/        # mods.toml 等模组元数据

tools/               # Python 辅助脚本（占位贴图生成、贴图压缩）
```

## 状态流

| 网络包 | 方向 | 用途 |
| --- | --- | --- |
| `GoddessTypeSelectPacket` | 客户端 → 服务端 | 选定女神与世代，处理光碟和初始武器 |
| `TransformRequestPacket` | 客户端 → 服务端 | 请求开始或解除当前变身，服务端处理属性和飞行 |
| `GoddessAbilitySyncPacket` | 服务端 → 客户端 | 同步能力、角色、世代和开始时间，供按键逻辑与 HUD 使用 |

`Neptunia.attachCapabilities` 把 `GoddessCapabilityImplementation` 附加到玩家。实现读写 `goddess_ability`、`goddess_type`、`disk_gen` 和 `transform_start_time` 四个 NBT 字段。客户端倒计时归零时请求解除，登录时服务端也会检查是否已过期。死亡和重生的数据交接见[女神化与命令](transformation.md)。

[返回文档索引](README.md)
