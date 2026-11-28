# 内置玩家

ES 自带一个玩家模型 `es:player`：和 `es_player.glb` 是同一个模型，配好了原版玩家的所有动画：走路、潜行、游泳、鞘翅飞行、吃东西、用弓、用盾牌、用三叉戟……它会跟着穿戴者的皮肤、盔甲、披风和手持物品变。

```
/es mount @s body es:player
```

不另外指定的话，它按 **Skin**（皮肤）穿：你自己的模型被隐藏，Minecraft 照常移动你。

玩家第一次进入一个世界时会自动穿上它，挂载名是 `body`。只在这一次：用 `/es unmount @s body` 脱掉，或者在 `body` 上换成别的，之后都不会再自动穿回来。服务器设置 `players.wearBuiltInPlayerOnFirstJoin`（在世界的 `serverconfig/es-server.toml` 里）可以关掉这个行为。

## 它由什么组成

| 部分 | 是 |
| --- | --- |
| 网格体 | 每个网格体一个 **Skinned Mesh Renderer**（蒙皮网格体渲染器）：身体、宽手臂和细手臂、皮肤外层、盔甲、披风、鞘翅 |
| **Animation Blueprint**（动画蓝图） | 在根对象上。它的变量每 tick 按玩家正在做的事写入 |
| **Player Skin**（玩家皮肤） | 显示和穿戴者皮肤对得上的部件，见下 |
| 手持物品 | 每只手的握点和头上各有一个 **Inventory Renderer**（物品栏渲染器）：穿戴者在那里拿着或戴着什么，就画什么 |

它的资产在每个资源页的 **built-in** 下列出，只读。

## 以它为起点做你自己的

**File → New → Prefab → Player (Built-in Template)**（新建玩家预制体，内置模板）会打开它的一份副本，作为新的预制体。副本是你的：随便改，用你自己的名字保存。它和内置的那个不再关联，所以 ES 以后的版本不会改动它。

<figure>
<img src="/assets/entitystudio/prefabs/player-template.webp" alt="在编辑器里打开的 Player 模板，检视面板里展开着它的 Player Skin 组件">
<figcaption>模板，展开着 <b>Player Skin</b>。</figcaption>
</figure>

## 玩家皮肤

**Player Skin** 按穿着这个预制体的玩家显示或隐藏对象，和原版玩家模型一样。穿在不是玩家的东西上时，用你自己的皮肤。

| 设置 | 列出的对象 |
| --- | --- |
| **Skin** | 用穿戴者的皮肤画。穿戴者隐身时隐藏 |
| **Wide Arms**（宽手臂） | 只在皮肤是宽手臂（4 像素）时显示 |
| **Slim Arms**（细手臂） | 只在皮肤是细手臂（3 像素）时显示 |
| **Hat**（帽子）、**Jacket**（外套）、**Left Sleeve**（左袖）、**Right Sleeve**（右袖）、**Left Pants Leg**（左裤腿）、**Right Pants Leg**（右裤腿） | 只在穿戴者在皮肤自定义里打开了那一部分时显示 |
| **Auto Detect**（自动识别）→ **Detect**（识别） | 按预制体里网格体的材质填好每个列表：用玩家皮肤画的网格体是皮肤的一部分，带混合的是外层 |

想让你自己用 `es_player.glb` 做的预制体也这样，就给它加上 **Player Skin**：先给网格体一个使用玩家皮肤的材质，再按 **Detect**。
