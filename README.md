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
- `apc/`：[AzurPromiliaCopilot](https://github.com/X-Zero-L/AzurPromiliaCopilot) 用的整理数据：日常委托、主线委托（`main_quest_stages`：卡片编号如 1-1、章节、推荐等级、体力；`main_quest_chapters`：Chp.Ⅰ 与章名）、危机讨伐、往厄残影、活跃任务、游记任务、家园配方 / 种子 / 食物 / 订单和道具；大世界的地图（`world_planes`）、区域多边形（`world_regions`）、大地图地名（`world_labels`）、标记点与传送点（`world_markers`、`world_marker_types`）、全部静态摆放物（`world_objects`）、采集物、首领（`world_bosses`，含各世界难度下的怪物等级 `levels`、怪物表的捕获参数 `catch_hp`（`catchHp`，不是战斗生命值，表里没有生命值的现成数值）与 `world_enemy_group` 的 `group_type` / `battle_radius`）、奇波、奇波蛋和野外采集建筑，以及游戏让角色沿着走的路径点列（`world_paths`，附上用到它的行为树）、图鉴 215 种奇波的获得途径（`kibo_sources`：野外刷新点、所在战斗、世界首领、孵化它的蛋与卖蛋的商店和野外蛋点、图鉴栖息地点与提示；只有游戏数据，没有任何账号的状态；表里没有昼夜或天气条件，野外站着的种类由服务器每日刷新）、世界 HUD 的交互行（`world_interactions`：对话、开启宝箱、激活星脉节点、特殊兑换等的文字、图标与动作）。任务：`quests`（`task` 全部 156 条：星之旅谣主线、长路余音支线等，剧情副本里的分段任务带 `dungeon_part`（所在副本、次序、清除该副本的主任务与步骤），前置任务 `prev`、星识等级 `level`、解锁条件原文、触发条件、星识经验与奖励、按任务图游玩顺序排列的步骤）、`quest_steps`（步骤描述、任务图节点、奖励掉落、互斥刷新点）、`quest_targets`（HUD 追踪行、交互行、交付文字）、`quest_types`（任务类型与十个图标路径；TaskType、Interact 图标随地图图标导出），以及客户端的任务图 `quest_graphs.json`（`Config/Task/ast_task_client_<任务>.bin` 解出：节点、前后节点、目标种类如 交谈 / 战斗 / 交付 / 等待时间、HUD 追踪的传送落点与目标位置、NPC 与敌人位置、物品数量、剧情与页面动作；交谈目标的可交谈时段、前往目标要到达的场景 `scene`；条件里没有 NPC 数据时由任务图的 NPC 列表补上位置，追踪物件没有位置时取任务 NPC 或场景摆放物的位置 `track.object_position`；未命名字段按字段号保留）。世界关卡（`world_gates`）：开放世界场景里封住或改变地面的摆放物——空气墙（如 迹影崖谷 外的风暴墙，同伴会说「呜哇…那边看起来很不妙…」）、给范围内的人加 buff 的触发盒（迹影崖谷 的苏亚毒区）、天气球——及放置与移除它们的条件（`appearCond` / `disappearCond`，如 `12045#106019#4` 为主线「歧路分途」任务图节点 4 完成）、由任务打开的（`initially_off`）、同伴台词、触发配置或 buff；`holds_arrival` 标出包住地图主到达点的盒（地图本身的边界盒、限高，不封任何地面），`shape` 为预制体里生效的样条墙、盒与球（世界坐标 x、z），`encloses` 为有条件的墙封住的区域：从地图主到达点出发、隔着常设边界墙泛洪，墙立着时失去一半以上可达地面的区域，`reach` 记录各区域墙前墙后的可达比例；常设的墙带 `border_reach`（隔着全部常设墙、从主到达点能走到的各区域比例：大部分在边界外的区域在本客户端走不进）与 `lines_hold_arrival`（每条闭合墙线是否包住主到达点：包住的是边界，地面在里面；不包住的是环，环内地面封闭）。任务图的跟随 / 追逐目标附带 NPC 行为树（`world_ai` `pathId#`）走的路径 `path`。家园经济：家园等级与建筑数量上限（`home_levels`、`home_building_limits`）、田地类型、奇波劳作（工种、效率表、工作、建筑的生产与工种）、家园的区域（`home_blocks`：建筑区的两角与尺寸，一格一米）与建筑占地与像素图标（`home_buildings.size`、`home_buildings.pixel_icon`，26 个像素图标导出在 `icons/`）、家园配方可否便携生产（`home_recipes.is_quick_product`）、家园采集建筑（`home_gathering_buildings`：林果园、矿场、元素祭坛、投食点的工种与工作）、天赋、交易站收购价、商店与商品（`shops`、`shop_goods`，含商城星轨兑换的三个商店，`source.table` 为 `mall_shop` / `mall_goods`）、科技、牧场产物和锻造铺配方（工作台「生产」页的建筑配方在 `home_recipes`，以所造建筑命名）。养成：角色（`heroes`；角色与奇波的等级上限只看 `hero_levels` / `kibo_levels` 各级的星识条件，没有突破）、角色 / 灵子 / 奇波的等级经验（`hero_levels`、`soulessence_levels`、`kibo_levels`）、灵子与突破（`soulessences`）、经验道具（`exp_items`）、世界等级（`world_difficulties`，即条件 2009；不是各地图的世界难度）和星结卡（`starlink_cards`：捕获值、稀有度、首领保底起始卡数 `boss_start_num` 与软保底增幅 `boss_up_rate` 与道具）。星赐临阶（`talent_ranks`：各角色每阶的 5 个符文、临阶消耗、等级要求）、符文（`talent_runes`：道具、品质与名称后缀、装配的尤尼与消耗、技能、能否直接获得）、符文合成（`rune_recipes`）、含符文的礼盒（`rune_boxes`：星赐启辉礼盒、首领星赐秘礼的内容）、装备（`gear`：名称、稀有度、部位、套装、各级升到下一级的消耗）、装备品阶（`gear_qualities`：新手 / 进阶 / 精良 / 史诗 / 传奇）、奖励给出的装备（`gear_customs`）与升级每点经验的尤尼及奇波因子突变等常量（`grow_constants`）。奇波养成：`kibo_species` 含进化系别与前后阶（`pet_group`、`evo_from`、`evo_next`、`evo_level_need`、`evo_items`）、源脉模板与回响道具（`starsoul_id`、`starsoul_item`）、先天与闪光因子（`innate_dna`、`special_dna`）及推荐潜能属性（`attr_recommend`）；`kibo_starsoul`（`pet_starsoul`：各模板 ID 的 5 阶共 20 升级节点 + 1 终节点，解锁等级、材料/尤尼、回响数、技能与属性、返还）；`kibo_dna`（`pet_dna` + `pet_dna_type` + `skill_level` 描述 + 对应因子果实）；`kibo_train_cost`（`pet_train_cost` + `pet_train`：按奇波阶别 `petrare` 1–9 区分推荐/非推荐属性的 `1760000 潜能训练补给` 消耗及升级权重）；`kibo_potentials`（`pet_learningenum` + `pet_talent_upgrade` + `1700001..1700006` 潜能果实）。关卡的敌人（`stage_enemies`：日常委托、主线委托、危机讨伐与往厄残影各关卡副本的敌人，按游戏委托页面的顺序：首领、精英、普通，再按副本所列顺序；每个敌人的 id、名称、数量、类型与属性（`element_type` id），`elements` 为去重后的属性顺序，`boss` 为首位的首领 / 精英；日渡尘影的每个房间也带 `enemies`、`enemy_elements` 与 `boss`，房间的 BOSS 预览在同类之首）。场景之间的门（`scene_doors`：有地图的场景里使用后送到另一个场景的摆放物，如弗利斯城邦里进入弗利斯领主家、拍卖行、对战场馆、飞空艇船长室 / 货仓的门和它们的出口：位置、区域、交互文字（传送）、出现 / 消失条件与落点）和传送落点（`scene_points`：任务图的传送动作与 HUD 追踪落点、各门的落点所指的 `world_borthpos`：场景、地图、位置、朝向）。战斗：每个可玩角色的配置（`combat_characters`：主 / 副属性（`element_type` id）、职业（`profession` id）、两位主角的性别、技能槽位（`hero_battle_info` 的槽位号与技能，`role` 如 attack、skill 星鸣技、ultimate 星决技、exit / entry 星携技、dodge_forward / dodge_back、extreme_counter、counter 反制、limit_evade 极限闪避）、换人技为入场或离场、各时装的战斗 HUD 头像）、这些技能与奇波专属 / 合击技能（`combat_skills`：冷却毫秒、冷却段数、能量消耗、按键触发类型、按住超时、打断优先级，每级的显示冷却、能量、数值与描述来源等级 `text_level`：该级描述在客户端缺失时取最近有文字的等级）、奇波专属技（`kibo_specials`：战斗 HUD 奇波按钮显示的专属技能战斗图标）、元素印记（`element_marks`：`common_annotation` 1–9，自己的 id，`element` 为对应的 `element_type` id；持有与消耗的效果）和属性克制（`elements`：`element_type` 的 `restraint`，‱）。`map_textures/` 另含这些技能的战斗图标（`skill_icon`）与角色战斗 HUD 头像（`hero_portrait`，HeroM；两位主角的头像客户端里没有）。日渡尘影：模式（`abyss_modes`：塑流圜影、恒溯圜影、汐变圜影，类型、开启条件原文、关卡、星级奖励组；轮替的汐变圜影带 `direct_pass`：历史最高三星通关关卡数 → 新一期直接三星通关的层数）、关卡（`abyss_stages`：模式、在解锁链里的位置 `index`、所属轮替、队伍数量，每队一间 `rooms`：副本、怪物等级 `diffType`、时限秒数（失败条件 2901）、`needPower`（表值 20，实际不扣体力）、推荐属性、可选 buff；星数上限、挑战任务原文与描述、关卡首通奖励、开启条件 `13111#<关卡>`、关卡环境 buff）、星级奖励（`abyss_milestones`：奖励组、需求星数、奖励）、汐变圜影的各期（`abyss_rotations`：起止时间（服务器时间 UTC+8）、关卡、星级奖励组、周期环境 buff）、buff（`abyss_buffs`）与页面文字（`abyss_texts`：`words` 里日渡尘影页面有文字的行，如 需要通关上一难度才能解锁、获得{0}颗星星、距重置剩余时间：）。`icons/` 是道具与家园建筑像素图标，`map_textures/` 是小地图切块、地图、迷雾 / 边界 SDF 和地图图标（无损 WebP，`map_textures.json` 记录资源路径、尺寸、所属地图与行列），`nav_mesh/<scene>.npz` 是游戏为各场景烘焙的导航网格（A* Pathfinding Project 的 recast 图 0：角色半径 0.5 m、坡度 50°、台阶 0.45 m），解码为三角网格：`vertices`（世界米 x、y、z）、`triangles`、`tags`（1 水面、4 道路与小径的地表材质）、`link_starts` + `links`（三角形之间的连接），`nav_meshes.json` 记录场景、所属地图、图的设置与来源。`colliders/<scene>.npz` 是各场景的静态碰撞体（岩石、树、墙、栅栏、建筑等角色会撞上的东西，来自场景的碰撞配置）：`kind`（0 盒、2 网格、3 胶囊）、`matrix`（n×3×4 世界变换：旋转 × 缩放 | 位置，米）、`center`、`size`、`radius`、`height`、`direction`、`mesh`（网格序号，盒与胶囊为 -1）、`category`、`attrib`、`layer`、`sound`（脚步声序号），`mesh_vertex_starts` + `mesh_vertices`（网格局部坐标）、`mesh_triangle_starts` + `mesh_triangles`（世界变换后 cross(b - a, c - a) 朝外，变换行列式为负时相反）；地形自身的碰撞网格（导航网格已有地面）和声音 / 区域触发体不含在内。`colliders.json` 记录场景、所属地图、各类数量、脚步声表、网格名与来源。`text/` 是各语言的名称，日文名称来自日服客户端同 ID 的行。坐标为游戏世界坐标（米），x 向东、z 向北。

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
