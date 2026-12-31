# 内置图

随 Photon 提供的所有 VFX 图，按资源面板里的分组排列。它们既能直接使用，也是最好的学习材料。

使用方法：在资源面板的 **VFX 图** 里找到它，拖到场景中就会播放。内置图是只读的：双击可以打开来看，想修改时，在右键菜单里选 **复制**，再选择存放的位置和名字。

“变量”可以在播放它的物体上修改，也可以由[时间轴和代码](./playing.md)控制；“事件”由外部发送，特效收到后作出反应。

## 基础 {#basics}

| | 名称 | 内容 |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/fountain.webp" alt="喷泉" width="96"> | **喷泉** | 向上喷出的光点，下落时慢慢变色。新建的图就是从它开始的。 |
| <img src="/assets/photon2/vfx/graphs/sparks.webp" alt="火花" width="96"> | **火花** | 一阵阵火花，会从地面弹起，并随速度拉长。 |
| <img src="/assets/photon2/vfx/graphs/fireworks.webp" alt="烟花" width="96"> | **烟花** | 拖着火星升空的烟花弹，炸开后变成同色的星点。演示“随时间”和“死亡时”触发。 |
| <img src="/assets/photon2/vfx/graphs/vortex.webp" alt="漩涡" width="96"> | **漩涡** | 被卷进漩涡的粒子。演示几种力一起作用。 |
| <img src="/assets/photon2/vfx/graphs/ribbons.webp" alt="条带" width="96"> | **条带** | 四处游走的头部在身后留下条带。演示怎样用触发给条带添加点。 |
| <img src="/assets/photon2/vfx/graphs/mesh_dust.webp" alt="模型化尘" width="96"> | **模型化尘** | 粒子贴在模型表面，再慢慢飘散。修改变量 mesh 就能换成别的模型。<br>**变量**：`mesh` |
| <img src="/assets/photon2/vfx/graphs/flock.webp" alt="鸟群" width="96"> | **鸟群** | 会看身边同伴的鹦鹉：聚拢、保持距离、朝同一方向飞。演示把粒子画成带动画的生物。 |
| <img src="/assets/photon2/vfx/graphs/colliding_balls.webp" alt="碰撞的小球" width="96"> | **碰撞的小球** | 五万个小球互相推挤，会堆起来，也会滚动。 |

## 火与烟 {#fire}

| | 名称 | 内容 |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/fire.webp" alt="火焰" width="96"> | **火焰** | 火焰、烟、火星和随之闪烁的光，不用气体模拟。这是开销较低的做火方法。 |
| <img src="/assets/photon2/vfx/graphs/explosion.webp" alt="爆炸" width="96"> | **爆炸** | 闪光、火球、冲击波、火花、烟和石块，各是一个发射器。演示怎样安排它们的先后。 |
| <img src="/assets/photon2/vfx/graphs/meteor_impact.webp" alt="陨石撞击" width="96"> | **陨石撞击** | 燃烧的陨石从天而降，炸出一根根烟刺。烟是模拟的，并被侧面的灯照亮。<br>**变量**：`comesFrom`、`fallsFor`、`size`、`coldLight` |
| <img src="/assets/photon2/vfx/graphs/cartoon_blasts.webp" alt="卡通爆炸" width="96"> | **卡通爆炸** | 卡通爆炸：先是光束和火球，然后喷出火舌和实心网格做的烟团。每次爆炸都会推开之前留下的烟团。<br>**变量**：`secondsBetween`、`reach`、`boltColor`、`ballColor`、`push`、`smokeColor`、`fireColor`、`stoneColor` |
| <img src="/assets/photon2/vfx/graphs/smoke.webp" alt="烟柱" width="96"> | **烟柱** | 一柱模拟的烟。用到“烟雾输出”的最简单的图，适合作为起点。<br>**变量**：`color`、`wind`、`thickness` |
| <img src="/assets/photon2/vfx/graphs/tactical_smoke.webp" alt="战术烟雾弹" width="96"> | **战术烟雾弹** | 烟雾弹落地后，烟会填满周围的空间，遇墙停下、从门口漫出。发送事件 shot、blast 可以在烟里打出空洞。<br>**变量**：`thrownFrom`、`lasts`、`smokeColor`、`volume`、`ownShots`、`shotFrom`、`ownBlasts`、`blastAt`<br>**事件**：`shot`、`blast` |
| <img src="/assets/photon2/vfx/graphs/burning_gas.webp" alt="燃烧的气体" width="96"> | **燃烧的气体** | 模拟的火：发光的热气上升，冷却后变成烟。<br>**变量**：`fireColor`、`dyingFireColor`、`wind` |
| <img src="/assets/photon2/vfx/graphs/missile_swarm.webp" alt="导弹雨" width="96"> | **导弹雨** | 炮弹在头顶炸开，上百块燃烧的碎片落下。它们的烟都汇入同一团气体。 |
| <img src="/assets/photon2/vfx/graphs/fire_ribbons.webp" alt="火焰条带" width="96"> | **火焰条带** | 火焰条带卷曲、下落，再贴着地面滑行。演示每个点都会自己运动的条带。<br>**变量**：`ribbons`、`from`、`turns`、`speed`、`lasts`、`falls`、`fire`、`wide` |
| <img src="/assets/photon2/vfx/graphs/rotor_wash.webp" alt="旋翼扬尘" width="96"> | **旋翼扬尘** | 旋翼或巨大翅膀把地面的尘土吹起。用变量 radius 配合上方旋翼的大小。<br>**变量**：`radius` |

## 水 {#water}

| | 名称 | 内容 |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/pond.webp" alt="水池" width="96"> | **水池** | 一汪水池，有谁走过，水面就有反应。演示用栅格计算水波。 |
| <img src="/assets/photon2/vfx/graphs/sea_shore.webp" alt="海岸" width="96"> | **海岸** | 海浪涌来，在变浅的地方破碎，冲上沙滩，留下泡沫和湿沙。<br>**变量**：`waves`、`tide` |
| <img src="/assets/photon2/vfx/graphs/water_jet.webp" alt="水柱" width="96"> | **水柱** | 一股真正的液体射流，撞到东西就四散飞溅。<br>**变量**：`speed`、`color` |
| <img src="/assets/photon2/vfx/graphs/force_field.webp" alt="力场分流" width="96"> | **力场分流** | 急流在生物身边分开，好像有一面护盾。<br>**变量**：`force`、`radius`、`color`、`depthColor`、`showSpeed` |
| <img src="/assets/photon2/vfx/graphs/floodgate.webp" alt="水闸溪流" width="96"> | **水闸溪流** | 水从闸门涌出、落下，再顺着地势流走。<br>**变量**：`colors`、`depthColor` |
| <img src="/assets/photon2/vfx/graphs/sand.webp" alt="流沙" width="96"> | **流沙** | 沙子会堆积、滑落，走过的地方会留下痕迹。<br>**变量**：`pours`、`colors` |

## 自然 {#nature}

| | 名称 | 内容 |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/rain.webp" alt="雨" width="96"> | **雨** | 落到方块上会溅起水花、留下涟漪的雨。演示“碰撞时”触发。 |
| <img src="/assets/photon2/vfx/graphs/snow.webp" alt="雪" width="96"> | **雪** | 雪花随风飘落，落到方块上就融化。 |
| <img src="/assets/photon2/vfx/graphs/wind_field.webp" alt="风场" width="96"> | **风场** | 草、落叶和羽毛处在会流动的空气里，有人走过就跟着动。发送事件 blast、slash 可以搅动空气。<br>**变量**：`showWind`<br>**事件**：`blast`、`slash` |
| <img src="/assets/photon2/vfx/graphs/sandstorm.webp" alt="沙尘暴" width="96"> | **沙尘暴** | 四面八方的沙尘暴：雾霾遮住远处，尘柱四处游走，沙子贴地飞驰。演示“雾霾输出”。<br>**变量**：`columns`、`sandColor`、`dust`、`airColor`、`sight`、`wind` |
| <img src="/assets/photon2/vfx/graphs/fish_school.webp" alt="鱼群" width="96"> | **鱼群** | 鱼群会避开岩石，有人靠近就四散开来。<br>**变量**：`fish`、`roams`、`shyFrom`、`speed`、`colors` |
| <img src="/assets/photon2/vfx/graphs/silverfish_horde.webp" alt="蠹虫潮" width="96"> | **蠹虫潮** | 成千上万只蠹虫在方块上爬行，围住生物，躲避光亮。<br>**变量**：`creatures`、`comeFrom`、`strikeAt`、`strikeReach`、`keepsOff`、`hunts`、`shunsLight`、`speed` |
| <img src="/assets/photon2/vfx/graphs/swimming_cells.webp" alt="发光洞穴里的细胞群" width="96"> | **发光洞穴里的细胞群** | 几十万个细胞涌向发光的地方。使用带多级细节的网格。<br>**变量**：`cells`、`speed`、`way`、`wide`、`glowAt`、`glow` |
| <img src="/assets/photon2/vfx/graphs/anemones.webp" alt="海葵" width="96"> | **海葵** | 几百条柔软的触手轻轻摆动，有人走过就让开。演示彼此相连的粒子。<br>**变量**：`beds`、`kinds`、`colors`、`otherColors` |
| <img src="/assets/photon2/vfx/graphs/mycelium.webp" alt="菌丝画" width="96"> | **菌丝画** | 黏菌循着自己的气味生长，慢慢画出一幅画。演示粒子读写栅格。 |
| <img src="/assets/photon2/vfx/graphs/stone_patterns.webp" alt="碎石图案" width="96"> | **碎石图案** | 小石子互相推挤，排成圆环、花形和声波图案。 |

## 生物 {#creatures}

| | 名称 | 内容 |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/gommage.webp" alt="抹煞" width="96"> | **抹煞** | 生物逐渐化作花瓣飘散。使用生物自己的模型和贴图。<br>**变量**：`creature` |
| <img src="/assets/photon2/vfx/graphs/ink_dissolve.webp" alt="水墨消散" width="96"> | **水墨消散** | 生物变成水墨画，墨迹随后化开。演示在画布上流动的墨。<br>**变量**：`creature` |
| <img src="/assets/photon2/vfx/graphs/teleport_out.webp" alt="传送离开" width="96"> | **传送离开** | 生物化作光点向上飞去。和“传送到达”配套使用。<br>**变量**：`creature` |
| <img src="/assets/photon2/vfx/graphs/teleport_in.webp" alt="传送到达" width="96"> | **传送到达** | 光点落下，聚成生物。和“传送离开”配套使用。<br>**变量**：`creature` |
| <img src="/assets/photon2/vfx/graphs/afterimage.webp" alt="残影" width="96"> | **残影** | 生物移动时，在身后留下彩色的残影。<br>**变量**：`creature`、`shade` |
| <img src="/assets/photon2/vfx/graphs/polygon_swap.webp" alt="多边形变身" width="96"> | **多边形变身** | 生物碎成一片片玻璃，再拼成另一个生物。变量 into 决定变成谁。<br>**变量**：`creature`、`tint`、`ring`、`into` |
| <img src="/assets/photon2/vfx/graphs/living_lightning.webp" alt="雷电缠身" width="96"> | **雷电缠身** | 电弧从生物身上跳向地面和墙壁，并跟着它移动。<br>**变量**：`arcsPerSecond`、`body`、`reach`、`thickness`、`glow`、`core` |

## 魔法 {#magic}

| | 名称 | 内容 |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/guardian.webp" alt="守护者" width="96"> | **守护者** | 尘暴聚成人形，用闪电攻击附近的生物，然后崩塌。一张有许多发射器的大型图。<br>**变量**：`figure`、`glow` |
| <img src="/assets/photon2/vfx/graphs/chain_lightning.webp" alt="连锁闪电" width="96"> | **连锁闪电** | 成束的闪电从特效处劈向最近的生物，再一个接一个传下去。被击中的生物会发白光，随后继续燃烧。 |
| <img src="/assets/photon2/vfx/graphs/smoke_portal.webp" alt="烟雾传送门" width="96"> | **烟雾传送门** | 燃烧的圆环，浓烟绕着它转动，被环里的光照亮。<br>**变量**：`radius`、`turningSpeed`、`fireColor`、`dyingFireColor`、`wind`、`lightColor`、`light` |
| <img src="/assets/photon2/vfx/graphs/reactive_smoke.webp" alt="手脚生烟" width="96"> | **手脚生烟** | 生物的手和脚拖出烟雾，身体穿过时会把空中的烟拨开。<br>**变量**：`smokeOfHands`、`smokeOfFeet`、`wispRadius`、`reach`、`amount` |
| <img src="/assets/photon2/vfx/graphs/haunted_shelf.webp" alt="闹鬼的书架" width="96"> | **闹鬼的书架** | 有人靠近时，书从书架上飞出，绕着人打转，之后各回原位。<br>**变量**：`wakesFrom`、`calmsAfter`、`whirl`、`covers` |
| <img src="/assets/photon2/vfx/graphs/breaking_statue.webp" alt="碎裂的雕像" width="96"> | **碎裂的雕像** | 雕像从被击中的地方碎开，碎块留在地上。发送带位置的事件 hit。变量 mesh 可以换成任何模型。<br>**变量**：`radius`、`hitsPerSecond`、`mesh`、`rubbleLasts`<br>**事件**：`hit` |
| <img src="/assets/photon2/vfx/graphs/frost_prison.webp" alt="冰霜囚笼" width="96"> | **冰霜囚笼** | 冰霜沿地面蔓延，把生物冻进冰里，四周长出冰刺，最后全部炸碎。<br>**变量**：`from`、`holds`、`body`、`ice` |
| <img src="/assets/photon2/vfx/graphs/black_hole.webp" alt="黑洞" width="96"> | **黑洞** | 黑洞扭曲身后的画面，云盘绕着它旋转。演示读取场景画面的材质。<br>**变量**：`lasts`、`height`、`size`、`brightness`、`innerColor`、`middleColor`、`outerColor` |
| <img src="/assets/photon2/vfx/graphs/incinerator_beam.webp" alt="焚化光束" width="96"> | **焚化光束** | 能量在手中聚集，随后射出手绘风格的巨大光束。用变量 from、to 决定起点和终点。<br>**变量**：`from`、`hot`、`rim`、`lasts`、`to`、`width` |
| <img src="/assets/photon2/vfx/graphs/holy_swords.webp" alt="圣剑天降" width="96"> | **圣剑天降** | 法阵、光墙、落进阵中的剑雨，最后一柄巨剑击碎地面。演示用特效时间编排长镜头，并带镜头震动和后处理。<br>**变量**：`radius`、`gold`、`light`、`swordsPerSecond` |
| <img src="/assets/photon2/vfx/graphs/breaking_shield.webp" alt="冰火护盾" width="96"> | **冰火护盾** | 火焰护盾被击中时化为冰晶，第三击留下裂纹，随后碎裂。碎块由护盾本身切出，从击中处向外依次脱落。<br>**变量**：`radius`、`fire`、`heart`、`struckFrom`、`ice` |
| <img src="/assets/photon2/vfx/graphs/water_storm.webp" alt="水龙卷" width="96"> | **水龙卷** | 水泡把人托起，随后水龙卷收拢再炸开。水全部靠贴图和曲面画出来，没有流体模拟。<br>**变量**：`first`、`second`、`third`、`water`、`foam`、`bubbleSize`、`firstBody`、`secondBody`、`thirdBody`、`radius`、`caster` |
| <img src="/assets/photon2/vfx/graphs/spark_portal.webp" alt="火花传送门" width="96"> | **火花传送门** | 火花绕成的圆环，里面是另一个地方。门里看到的是从远处取来的方块。<br>**变量**：`radius`、`glow`、`hot`、`sparksPerSecond`、`spin`、`cool`、`sky` |
| <img src="/assets/photon2/vfx/graphs/spirit_serpent.webp" alt="光之灵蛇" width="96"> | **光之灵蛇** | 光之灵蛇游来、盘起、吐出光息。身体是一条沿路径滑动、不会翻转的条带。<br>**变量**：`strike`、`way`、`thickness`、`glow`、`eyes`、`breath` |
| <img src="/assets/photon2/vfx/graphs/ward_orb.webp" alt="光之结界" width="96"> | **光之结界** | 从地面升起、把施法者包住的光球，盛着半球水，周围游着小蛇。<br>**变量**：`radius`、`light`、`color` |
| <img src="/assets/photon2/vfx/graphs/boiling_dome.webp" alt="沸腾穹顶" width="96"> | **沸腾穹顶** | 暗红色的穹顶，里面翻滚着火焰，直到特效被停止。演示用互相滑动的贴图侵蚀表面。<br>**变量**：`radius`、`glow`、`fire`、`mirror` |
| <img src="/assets/photon2/vfx/graphs/dark_whirlwind.webp" alt="黑暗旋风" width="96"> | **黑暗旋风** | 撕裂的布幅卷成的旋风，会甩出触手。演示沿运动路径铺开的条带。<br>**变量**：`height`、`fire`、`glow` |

## 近战 {#melee}

| | 名称 | 内容 |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/hammer_strike.webp" alt="战锤砸地" width="96"> | **战锤砸地** | 拳头从燃烧的云环中砸下，劈开地面，四周升起火柱。演示裂缝、贴地图案和多个发射器的统一开场。<br>**变量**：`glow`、`embers` |
| <img src="/assets/photon2/vfx/graphs/great_sword.webp" alt="巨剑" width="96"> | **巨剑** | 巨剑蓄力、斩击、再被点燃，被击中的人化为火星。演示泼墨痕迹和屏幕边缘的烟雾后处理。<br>**变量**：`gathers`、`gold`、`fire`、`target`、`shoulder`、`red`、`body`、`ink` |
| <img src="/assets/photon2/vfx/graphs/water_slash.webp" alt="水之斩" width="96"> | **水之斩** | 剑刃带起水流，连斩四刀，最后化作喷泉。演示从一端撕裂到另一端的飘带，以及继承其速度的水滴。<br>**变量**：`draws`、`blade`、`raises`、`water`、`firstCut`、`foam`、`lamp`、`stream`、`dash`、`first`、`wideCut`、`second`、`above`、`leap`、`otherSideOfTheLeap`、`lands`、`strikes` |
| <img src="/assets/photon2/vfx/graphs/impact_frames.webp" alt="冲击帧" width="96"> | **冲击帧** | 半秒钟的水墨定格：速度线、墨点，附近的人变成黑白剪影。演示能单独处理生物的后处理。<br>**变量**：`first`、`every`、`place`、`towards`、`sparks`、`dust` |

## 科技 {#tech}

| | 名称 | 内容 |
| --- | --- | --- |
| <img src="/assets/photon2/vfx/graphs/lidar.webp" alt="激光雷达扫描" width="96"> | **激光雷达扫描** | 扫描器扫过黑暗，每条射线落点都留下一个光点。演示每帧成千上万次射线检测。<br>**变量**：`sensors` |
| <img src="/assets/photon2/vfx/graphs/laser_smoke.webp" alt="灼烧激光" width="96"> | **灼烧激光** | 激光在方块上刻出发光的线，线会燃烧、冒烟。关闭变量 ownMovement 后，用 from、target 瞄准。<br>**变量**：`ownMovement`、`target`、`from`、`firing`、`lineWidth`、`coolsIn` |
| <img src="/assets/photon2/vfx/graphs/hologram_map.webp" alt="全息地图" width="96"> | **全息地图** | 用光画出的周围地形，悬在桌面上，附近的生物也在图上。 |
| <img src="/assets/photon2/vfx/graphs/scan_morph.webp" alt="点云变形" width="96"> | **点云变形** | 扫描的物体散成点云，再聚成另一个物体。可以读取 .ply 文件。<br>**变量**：`points`、`from`、`wide`、`holds`、`takes`、`to`、`wideTo`、`scatters`、`bright`、`grain` |
| <img src="/assets/photon2/vfx/graphs/strand_curtain.webp" alt="发光垂帘" width="96"> | **发光垂帘** | 发光的垂帘，有人穿过就让开，被碰到的地方会亮起来。 |
| <img src="/assets/photon2/vfx/graphs/living_picture.webp" alt="会愈合的画" width="96"> | **会愈合的画** | 由粒子组成的画。有人穿过会撕开一个洞，然后慢慢愈合。<br>**变量**：`picture` |
| <img src="/assets/photon2/vfx/graphs/music_ring.webp" alt="音乐环" width="96"> | **音乐环** | 一圈随声音跳动的光柱，每根对应一个音高，中间是声音的波形。放一张唱片试试。<br>**变量**：`radius`、`tall` |
