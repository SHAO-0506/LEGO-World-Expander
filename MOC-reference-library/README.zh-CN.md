# MOC 拼搭技法参考库

[English](README.md) · **简体中文**　|　[返回项目首页](../README.zh-CN.md) · [中文目录 JSON](catalog.zh-CN.json)

**65 条参考 · 45 份 LDraw 源模型 · 20 条仅附链接**

[溪谷铁锤镇](../examples/hammerbrook/README.zh-CN.md)的步桥和水轮借鉴了两种技法。打开[侧拼桥坡](models/dats-snotroad-bridgeramp-a/snotroad_bridgeramp_a.ldr)，看桥面如何接上岸边的小路。再看 [10226 螺旋桨组件](models/nova-10226-geared-propeller/source.mpd)的轮轴限位。扩建时，两处结构都用 31120 的现有零件重新设计。

先从保留的主体和可拆用的零件出发。想到具体物件后，可在目录里按类别、形态、标签和技法检索，再用 `scale_hint` 核对尺寸。每轮扩建后，按剩余库存重新选择。点击案例名查看上游原作，点击文件格式打开本库模型。

[建筑与铺装](#建筑与铺装) (11) · [机械与通行设施](#机械与通行设施) (7) · [水岸](#水岸) (6) · [街景与公园](#街景与公园) (12) · [室内与家具](#室内与家具) (8) · [植物与动物](#植物与动物) (13) · [交通](#交通) (8)

## 建筑与铺装

| 案例 | 类别 | 拼搭技法 | 模型 |
| --- | --- | --- | --- |
| [拱顶角塔](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/10182-roof-tower/source.mpd) | 屋顶 | 用四组铰接坡面收束塔顶，观察檐口如何过渡到拱窗。 | [MPD](models/nova-10182-roof-tower/source.mpd) |
| [双层巴士圆顶](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/10258-rounded-roof/source.mpd) | 屋顶 | 用支架把弧面砖转向长边，适合柔化生硬的直角檐口。 | [MPD](models/nova-10258-rounded-roof/source.mpd) |
| [可掀舱顶](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/6392-hinged-cabin-roof/source.mpd) | 屋顶 | 在窗带上缘布置转轴，检查两侧坡面开启时的扫掠范围。 | [MPD](models/nova-6392-hinged-cabin-roof/source.mpd) |
| [老虎窗与阳台](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/dormer-balcony/source.mpd) | 屋顶 | 用小坡顶打断整片屋面，栏杆与扶手形成前后层次。 | [MPD](models/nova-dormer-balcony/source.mpd) |
| [三山墙住宅](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/building_066_tripeakwhitehouse.mpd) | 屋顶 | 对照独立屋面、窗和楼层，研究连续山墙节奏。 | [MPD](models/dats-building-066-tripeakwhitehouse/building_066_tripeakwhitehouse.mpd) |
| [侧装玻璃墙](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/10272-glazed-wall/source.mpd) | 立面 | 观察挡风玻璃在母模型中的朝向，比较竖框与采光面宽度。 | [MPD](models/nova-10272-glazed-wall/source.mpd) |
| [凹入式入口](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/21046-recessed-entrance/source.mpd) | 立面 | 利用侧凸点与竖肋制造入口进深，注意净通行宽度。 | [MPD](models/nova-21046-recessed-entrance/source.mpd) |
| [百叶窗框](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/shuttered-window/source.mpd) | 立面 | 观察打开的窗扇占用多少墙面。 | 仅链接 |
| [木构墙段](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/timbered-wall/source.mpd) | 立面 | 区分印刷纹理和真正承担屋顶支撑的构件。 | 仅链接 |
| [拼花地坪](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/21319-patterned-floor/source.mpd) | 铺装 | 砖与板立放形成细纹，先核对周边地面的标高。 | [MPD](models/nova-21319-patterned-floor/source.mpd) |
| [侧拼桥坡](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/snotroad_bridgeramp_a.ldr) | 铺装 | 比较砖、板和光面件组合后的坡道端部与道路标高。 | [LDR](models/dats-snotroad-bridgeramp-a/snotroad_bridgeramp_a.ldr) |

## 机械与通行设施

| 案例 | 类别 | 拼搭技法 | 模型 |
| --- | --- | --- | --- |
| [径向螺旋桨组件](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/10226-geared-propeller/source.mpd) | 机械 | 观察八组气缸围绕中心轴排布及叶片净空。 | [MPD](models/nova-10226-geared-propeller/source.mpd) |
| [圆形传动罩](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/10269-primary-drive-cover/source.mpd) | 机械 | 用四块头灯砖组织圆形外壳，可借鉴绞盘侧盖。 | [MPD](models/nova-10269-primary-drive-cover/source.mpd) |
| [塔式起重机](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/vehicle_043_towercrane.mpd) | 机械 | 按吊臂回转范围评估作业区占地。 | 仅链接 |
| [移动登机梯](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/7893-boarding-stairs/source.mpd) | 设施 | 观察一体梯与轮板的相对位置，迁移时按平台高差重选梯段。 | [MPD](models/nova-7893-boarding-stairs/source.mpd) |
| [消防梯护栏](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/fire-escape-railing/source.mpd) | 设施 | 观察杆件与夹子的连接，另核对平台支撑。 | 仅链接 |
| [一体式楼梯](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/moulded-staircase/source.mpd) | 设施 | 从楼梯反推楼板开口与头顶净空。 | 仅链接 |
| [货车尾部跳板](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/truck-loading-ramp/source.mpd) | 设施 | 比较双轨收纳宽度与展开长度。 | 仅链接 |

## 水岸

| 案例 | 类别 | 拼搭技法 | 模型 |
| --- | --- | --- | --- |
| [双浮筒](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/8855-pontoons/source.mpd) | 水岸 | 对比阶梯式双浮筒与机身的间距，仅借鉴外形。 | 仅链接 |
| [折面船首](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/faceted-ship-bow/source.mpd) | 水岸 | 对照母模型方向理解折面收尖。 | 仅链接 |
| [大型船体甲板段](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/10294-hull-panels/s17-10294-titanic-hull/source.mpd) | 水岸 | 观察多色板件如何分段搭接成大型甲板，连接方式需结合母模型判断。 | 仅链接 |
| [渔具店](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/building_020_baitshop.mpd) | 水岸 | 分开查看浮标与压缩机子模型，按店面大小挑选作业道具。 | [MPD](models/dats-building-020-baitshop/building_020_baitshop.mpd) |
| [法罗群岛船屋](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/building_071_boathouse.mpd) | 水岸 | 比较船屋入口、坡顶和水边作业面。 | 仅链接 |
| [红色消防艇](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/vehicle_003_redfireboat.ldr) | 水岸 | 以舵轮定位驾驶位，观察船首到甲板的过渡。 | [LDR](models/dats-vehicle-003-redfireboat/vehicle_003_redfireboat.ldr) |

## 街景与公园

| 案例 | 类别 | 拼搭技法 | 模型 |
| --- | --- | --- | --- |
| [街道路灯](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/street-lantern/street-lantern.mpd) | 街景 | 圆柱堆叠、透明灯罩、盘形灯帽；高度与配色可调整。 | [MPD](models/nova-street-lantern/street-lantern.mpd) |
| [公交站](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/infrastructure_busstop.ldr) | 街景 | 小体量候车设施、遮雨结构；不需要完整街道底板。 | [LDR](models/dats-busstop/infrastructure_busstop.ldr) |
| [三部件路灯](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/infrastructure_streetlamp_02.ldr) | 街景 | 现成灯柱与透明圆件、盘件组合；极低零件数的形态表达。 | [LDR](models/dats-streetlamp/infrastructure_streetlamp_02.ldr) |
| [小型邮箱](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/infrastructure_mailbox.ldr) | 街景 | 箱体、门与柱形支撑；原模型有特定零件，适配库存时也可考虑普通砖件重构。 | [LDR](models/dats-mailbox/infrastructure_mailbox.ldr) |
| [垃圾桶](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/infrastructure_trashcan.ldr) | 街景 | 一个专用件即可表现的物件；作为低件数参照，而非普通砖件拼搭方案。 | [LDR](models/dats-trashcan/infrastructure_trashcan.ldr) |
| [小摊位](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/building_081_marketstall.ldr) | 街景 | 立柱、顶部遮挡、摊位空间；作者明确但无文件级许可，暂不复制。 | 仅链接 |
| [多节圆砖路灯](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/infrastructure_streetlamp_01.ldr) | 街景 | 圆砖堆叠灯柱；作者或许可尚不明确，不复制模型。 | 仅链接 |
| [公园长椅](https://github.com/anteloc/ldraw-nova/tree/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/park-bench) | 街景 | 参考座面和靠背构造；上游目录标记 hold，不能视为已核验或直接复用。 | 仅链接 |
| [自行车架](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/building_070_bikerack.mpd) | 街景 | 按车轮间距估算街边停放空间。 | 仅链接 |
| [消防栓](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/infrastructure_firehydrant.ldr) | 街景 | 多向砖安排出水口，圆柱与小圆板收顶。 | [LDR](models/dats-infrastructure-firehydrant/infrastructure_firehydrant.ldr) |
| [小公园及游乐设施一](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/building_049_smallpark01.mpd) | 局部微缩 | 内部子模型包含跷跷板、沙坑、旋转设施；应优先查看单独子模型，无须复刻整个公园底板。 | [MPD](models/dats-park1/building_049_smallpark01.mpd) |
| [小公园及游乐设施二](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/building_050_smallpark02.mpd) | 局部微缩 | 内部子模型包含滑梯、梯子及旋转设施；可按目标比例研究。 | [MPD](models/dats-park2/building_050_smallpark02.mpd) |

## 室内与家具

| 案例 | 类别 | 拼搭技法 | 模型 |
| --- | --- | --- | --- |
| [饮水机](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/furniture_001_watercooler.ldr) | 室内 | 比较透明圆筒与方形机身宽度。 | [LDR](models/dats-furniture-001-watercooler/furniture_001_watercooler.ldr) |
| [咖啡机](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/furniture_002_coffeemaker.ldr) | 室内 | 利用偏移板对齐圆盖与机身。 | [LDR](models/dats-furniture-002-coffeemaker/furniture_002_coffeemaker.ldr) |
| [床铺](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/furniture_004_bed.ldr) | 室内 | 对比床头的厚度与平铺床面的长度。 | [LDR](models/dats-furniture-004-bed/furniture_004_bed.ldr) |
| [沙发](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/furniture_006_sofa.ldr) | 室内 | 用薄光面件收边，检查坐面与靠背的高差。 | [LDR](models/dats-furniture-006-sofa/furniture_006_sofa.ldr) |
| [灶台](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/furniture_007_stove.ldr) | 室内 | 以印刷光面件提示炉眼，缺件时可保留简洁台面。 | [LDR](models/dats-furniture-007-stove/furniture_007_stove.ldr) |
| [餐桌椅](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/furniture_008_tableandchairs.ldr) | 室内 | 以圆柱桌腿和成型椅比较桌下净空。 | [LDR](models/dats-furniture-008-tableandchairs/furniture_008_tableandchairs.ldr) |
| [小洗手池](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/furniture_011_sink2x2.ldr) | 室内 | 在两格见方的台面下用倒坡收窄柜体。 | [LDR](models/dats-furniture-011-sink2x2/furniture_011_sink2x2.ldr) |
| [侧向搭建扶手椅](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/swivel-armchair/preview.mpd) | 家具 | 侧向安装平滑扶手；观察座位、扶手与支撑之间的连接。 | [MPD](models/nova-swivel-armchair/preview.mpd) |

## 植物与动物

| 案例 | 类别 | 拼搭技法 | 模型 |
| --- | --- | --- | --- |
| [攀藤石柱](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/10278-vine-column/source.mpd) | 植被 | 用侧向石纹与凸杆分开墙面和藤蔓，给窗框留空。 | [MPD](models/nova-10278-vine-column/source.mpd) |
| [分层树冠](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/layered-tree/source.mpd) | 植被 | 三层枝叶逐级展开，比较冠幅与根部占地。 | 仅链接 |
| [拱枝大树](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/plant_bigtree_03.ldr) | 植被 | 用拱砖拉开枝杈间距，保留树下通道。 | [LDR](models/dats-plant-bigtree-03/plant_bigtree_03.ldr) |
| [坡砖大树](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/plant_bigtree_04.ldr) | 植被 | 比较各层坡砖外扩量，避免树冠轮廓过于整齐。 | [LDR](models/dats-plant-bigtree-04/plant_bigtree_04.ldr) |
| [双树组合](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/plant_bigtree_06.mpd) | 植被 | 拆看两株树的子模型，比较相邻冠幅和留白。 | [MPD](models/dats-plant-bigtree-06/plant_bigtree_06.mpd) |
| [玉米植株](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/plant_cornplant_01.ldr) | 植被 | 利用细茎与小圆件区分茎叶和果穗。 | [LDR](models/dats-plant-cornplant-01/plant_cornplant_01.ldr) |
| [小型圣诞树结构](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/10267-christmas-tree/source.mpd) | 自然 | 树干中心轴、四向连接件与对称枝叶组合；来源为套装结构研究，不是原创独立 MOC。 | [MPD](models/nova-xmas-tree/source.mpd) |
| [树干及根部参考](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/21325-tree-trunk/source.mpd) | 自然 | 水平拼接后转立的树干、曲面件作为树根；分枝结构仍需独立验证。来源为套装结构研究。 | [MPD](models/nova-tree-trunk/source.mpd) |
| [小型装饰树](https://github.com/anteloc/ldraw-nova/tree/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/small-ornamental-tree) | 自然 | 关注紧凑枝叶分层；上游标记 hold，仅作灵感索引。 | 仅链接 |
| [局部庭园结构](https://github.com/anteloc/ldraw-nova/tree/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/sakura-garden) | 自然 | 从庭园中检索桥、灯笼、树及水景子模型；不导入完整底板或整体布局。 | 仅链接 |
| [变色龙结构参考](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/31031-chameleon/source.mpd) | 动物 | 多色身体、眼部角度、球铰四肢；来源为套装结构研究。 | [MPD](models/nova-chameleon/source.mpd) |
| [积木猫](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/cat/cat.mpd) | 动物 | 转角头部、夹杆与关节、腿脚造型；用于结构学习，模型文件未找到明确逐项再分发许可。 | 仅链接 |
| [积木鹦鹉](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/parrot/parrot.mpd) | 动物 | 多向拼接形成头、喙、翅膀等有轮廓的结构；模型文件未找到明确逐项再分发许可。 | 仅链接 |

## 交通

| 案例 | 类别 | 拼搭技法 | 模型 |
| --- | --- | --- | --- |
| [小型叉车](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/warehouse-forklift/source.mpd) | 交通 | 轮轴和车轮组合、升降门架造型、紧凑车辆轮廓；不代表具有真实升降功能。 | [MPD](models/nova-warehouse-forklift/source.mpd) |
| [双向侧拼机鼻](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/5892-snot-nose/source.mpd) | 交通 | 顶部弧坡与侧面三角件共同收尖，可借鉴船首转角。 | [MPD](models/nova-5892-snot-nose/source.mpd) |
| [紧凑牵引车](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/4915-tractor-unit/source.mpd) | 交通 | 比较短车头与后挂点的距离。 | 仅链接 |
| [四轮小车架](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/7893-wheel-bogie/source.mpd) | 交通 | 两片轮轴板共用一块顶板，按通道宽度决定是否缩短。 | [MPD](models/nova-7893-wheel-bogie/source.mpd) |
| [楔板机翼](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/5892-plate-wing/source.mpd) | 交通 | 两层楔板搭接，观察薄边与根部的厚度差。 | [MPD](models/nova-5892-plate-wing/source.mpd) |
| [小型航天飞机](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/vehicle_004_smallshuttle.mpd) | 交通 | 对照控制台和两侧镜像引擎，检查机身中央留宽。 | [MPD](models/dats-vehicle-004-smallshuttle/vehicle_004_smallshuttle.mpd) |
| [黄色邮车](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/vehicle_013_yellowroundmailvan_parked.mpd) | 交通 | 观察停放状态的车身占地与街边退距。 | [MPD](models/dats-vehicle-013-yellowroundmailvan-parked/vehicle_013_yellowroundmailvan_parked.mpd) |
| [红色皮卡](https://github.com/mjhorvath/Datsville/blob/bb7d1f2e88083c5787f64bfd8b59481ebdd9481e/models_source/vehicle_016_redpickuptruck.ldr) | 交通 | 用驾驶室与货斗长度分配区分载人与载货空间。 | [LDR](models/dats-vehicle-016-redpickuptruck/vehicle_016_redpickuptruck.ldr) |

## 来源与许可

[中文目录](catalog.zh-CN.json)记录了来源、提交版本、作者和许可。源文件保留原有署名与许可头，换行格式可能已统一。查看模型需另备 LDraw 零件库。

- 20 份 LDraw Nova 模型的文件头标注 CCAL 2.0，详见 [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) 和[上游署名记录](https://github.com/anteloc/ldraw-nova/blob/379be7a4c7b0954a4bc87ac8690ba92dd770630e/ATTRIBUTION.md)。部分模型取自官方套装的局部结构。
- 25 份 Datsville 模型标注 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。请按各文件保留署名，分享改作时遵循相同方式共享条款。
- 仅附链接的条目请先核对上游使用条件。参考模型不计入供件库存，使用前需自行核对连接、碰撞、支撑和实物稳定性。新增动物要核对人仔与栖位比例，尺寸拿不准时可以省略。

### 更多来源

[LDraw Nova](https://github.com/anteloc/ldraw-nova/tree/379be7a4c7b0954a4bc87ac8690ba92dd770630e/examples/reference-atlas) · [Datsville](https://github.com/mjhorvath/Datsville) · [Mike LDraw Models](https://github.com/mjhorvath/Mike-LDraw-Models) · [JJ’s Technic](https://jj.created.today/) · [Brick Recipe](https://brick-recipe.com/about/)
