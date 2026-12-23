# 美术资源与工具

在项目根目录运行以下命令。脚本可能覆盖同名输出，保留原画后再生成。资源根目录为 [assets/miner_dimension_neptunia](../src/main/resources/assets/miner_dimension_neptunia/)。

| 任务 | 命令 | 结果 |
| --- | --- | --- |
| 光碟 | `py tools/generate_disk_texture.py [世代]` | 32×32，Gen1 银色，至 Gen5 彩虹色泽渐强 |
| 刻印装置 | `py tools/generate_engrave_unit_texture.py [世代]` | 64×64，以光盘和指示灯区分 MK1～5 |
| 缩放立绘 | `py tools/resize_texture.py 输入.png 输出.png 512 512` | 双线性缩放，支持脚本注明的 8 位 RGB/RGBA PNG |
| 抠图 | `py tools/remove_background.py 输入图 输出.png 256 40` | 去背景和独立杂点，后两项是画布边长与背景容差，依赖 Pillow |
| 修正刀刃朝向 | `py tools/mirror_weapon_texture.py 输入.png 输出.png` | 沿左下到右上的对角线镜像，省略输出路径会覆盖输入，依赖 Pillow |
| 薄板模型 | `py tools/generate_weapon_models.py [厚度]` | 扫描 `textures/item/weapon/*.png`，写入同名 `models/item/*.json` |

光碟、刻印脚本不传世代时生成全套，贴图位于 `textures/item/important_item/`。武器 PNG 采用正方形透明画布，握柄在左下、刀尖在右上；单刃武器的刃朝左上。推荐 256 或 512 像素保留细节。默认薄板厚度为 0.5 模型单位（1/32 方块），四姐妹的立体 JSON 应单独维护。

[立绘占位脚本](../tools/generate_goddess_placeholder.py) 输出 128×128 占位图。[旧武器占位脚本](../tools/generate_weapon_textures.py) 输出 16×16 到 `textures/item/`，文件名沿用旧武器命名；用作现行武器贴图时，需按具体阶位改名并放入 `textures/item/weapon/`。脚本源码见 [tools/](../tools/)。

[返回文档索引](README.md)
