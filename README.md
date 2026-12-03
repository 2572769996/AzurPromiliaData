**| [English](#english) | 简体中文 |**

# AzurPromiliaData

蓝色星原：旅谣（Azur Promilia）的游戏数据，从官方客户端解出的配置表和文本。

| 目录 | 区服 | 客户端 | 资源版本 | 文本 |
| --- | --- | --- | --- | --- |
| `CN` | 国服 | Android 1.0.1 | 3292500 | 简体中文 |
| `JP` | 日服 | PC 1.0.2 | 3075915 | 日本語 |

## 目录

- `<区服>/tables/<表名>.json`：2264 张配置表，一张表一个文件。
- `<区服>/version.json`：客户端版本、各资源包版本、文本条数。
- `CN/asset-paths.json`：资源 ID 到资源路径。
- `apc/`：[AzurPromiliaCopilot](https://github.com/X-Zero-L/AzurPromiliaCopilot) 用的整理数据：日常委托、危机讨伐、往厄残影、活跃任务、游记任务、家园配方 / 种子 / 食物 / 订单和道具；大世界的地图（`world_planes`）、区域多边形（`world_regions`）、大地图地名（`world_labels`）、标记点与传送点（`world_markers`、`world_marker_types`）、全部静态摆放物（`world_objects`）、采集物、首领、奇波、奇波蛋和野外采集建筑，以及游戏让角色沿着走的路径点列（`world_paths`，附上用到它的行为树）。家园经济：家园等级与建筑数量上限（`home_levels`、`home_building_limits`）、田地类型、奇波劳作（工种、效率表、工作、建筑的生产与工种）、天赋、交易站收购价、商店与商品（`shops`、`shop_goods`）、科技、牧场产物和锻造铺配方（工作台「生产」页的建筑配方在 `home_recipes`，以所造建筑命名）。养成：角色与突破（`heroes`，各阶的等级上限、消耗与条件）、角色 / 灵子 / 奇波的等级经验（`hero_levels`、`soulessence_levels`、`kibo_levels`）、灵子与突破（`soulessences`）、经验道具（`exp_items`）和世界难度（`world_difficulties`）。`icons/` 是道具图标，`map_textures/` 是小地图切块、地图、迷雾 / 边界 SDF 和地图图标（无损 WebP，`map_textures.json` 记录资源路径、尺寸、所属地图与行列），`nav_mesh/<scene>.npz` 是游戏为各场景烘焙的导航网格（A* Pathfinding Project 的 recast 图 0：角色半径 0.5 m、坡度 50°、台阶 0.45 m），解码为三角网格：`vertices`（世界米 x、y、z）、`triangles`、`tags`（1 水面、4 道路与小径的地表材质）、`link_starts` + `links`（三角形之间的连接），`nav_meshes.json` 记录场景、所属地图、图的设置与来源。`text/` 是各语言的名称，日文名称来自日服客户端同 ID 的行。坐标为游戏世界坐标（米），x 向东、z 向北。

## 表格式

```json
{
  "name": "currency",
  "columns": [
    {"name": "id", "type": "int", "text": false, "comment": "id"},
    {"name": "name", "type": "string", "text": true, "comment": "道具名"}
  ],
  "rows": [
    {"id": 3, "name": "12884902144", "icon": "UI/Icon/Currency/tex_icon_currency_stamina.png"}
  ],
  "texts": {
    "zh-CN": {"12884902144": "原初之流"}
  }
}
```

`text` 为 `true` 的列存的是文本键，到 `texts` 里按语言查。`comment` 是游戏策划表自带的列注释。

## 说明

- 游戏更新后更新数据，提交信息写明客户端和资源版本。
- 不提供解包工具。
- 游戏数据的版权归游戏的开发和发行方所有，本仓库仅供学习和研究。

---

## English

Game data of Azur Promilia (蓝色星原：旅谣): the config tables and texts extracted from the official clients.

| Folder | Server | Client | Resources | Texts |
| --- | --- | --- | --- | --- |
| `CN` | China | Android 1.0.1 | 3292500 | Simplified Chinese |
| `JP` | Japan | PC 1.0.2 | 3075915 | Japanese |

- `<server>/tables/<table>.json`: 2264 config tables, one file each, in the format above. Columns with `"text": true` hold text keys, look them up in `texts` by language.
- `<server>/version.json`: client version, resource versions and text counts.
- `CN/asset-paths.json`: resource id to resource path.
- `apc/`: the data [AzurPromiliaCopilot](https://github.com/X-Zero-L/AzurPromiliaCopilot) uses, with item icons and the names in every language; open-world maps, region polygons, map labels, markers and teleports, every static object placement, gathering, bosses, kibo, eggs and collection buildings. `map_textures/` holds the minimap tiles, maps, SDF masks and map icons as lossless WebP, described by `map_textures.json`. Positions are game world metres, x east and z north.

The data is updated after game updates, the commit message names the versions. No extraction tool is provided. The game data is the property of its developer and publisher; this repository is for study and research only.
