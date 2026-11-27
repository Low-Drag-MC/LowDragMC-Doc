# Java 更新

**Java 更新**（Java Update）是用 Java 写的代码，每次更新都在事件图表之前运行，写入蓝图的变量：图表自己看不到的东西，或者要用一整页节点才能算出来的东西。ES 自带一个 **Vanilla Player**（原版玩家），它读取 Minecraft 怎么移动一个玩家或生物。按 **Skin**（皮肤）穿着的预制体，蓝图能动起来就靠它。

```mermaid
flowchart LR
    MC["Minecraft 实体"] --> VP["原版玩家"]
    VP --> V["变量"]
    V --> EG["事件图表"]
    EG --> AG["动画图表"]
```

## 选一个

**Basic Settings**（基本设置）→ **Java Updates**（Java 更新）→ **+**，然后从列表里选（可以输入文字搜索）。可以选好几个，拖动调整顺序。

<figure>
<img src="/assets/entitystudio/animation/abp-basic-settings.webp" alt="Java Updates 下选了 Vanilla Player 的 Basic Settings">
<figcaption><b>Java Updates</b>，选了 <b>Vanilla Player</b>。</figcaption>
</figure>

| 会发生 | |
| --- | --- |
| 它的变量被加进来 | 它会写、而蓝图里还没有的每个变量都立刻声明好，带上默认值。蓝图里已经有、名字和类型都一样的变量，会被它接管 |
| 它们被锁定 | 只要它还选着，这些变量就不能改名、改类型或删除；它们那一行显示一个链接图标，检视面板里有一行 **Written By**（写入者）。默认值仍然可以改 |
| 它运行 | 每次更新，在事件图表之前，按列表顺序。后面的胜过前面的；事件图表最后运行，可以读、改或不管它们写的值 |
| 去掉它 | 解锁它的变量。变量作为普通变量留着，因为图表可能还在读它们 |

| 在哪 | 运行吗 |
| --- | --- |
| 游戏里，每个玩家为它画的每个实体各有一份 | 运行 |
| 服务端 | 不运行：服务端不算姿势 |
| 编辑器的预览 | 不运行：没有实体可读。预览用变量的默认值和 **Preview Values**（预览值）播放 |

Java 更新是蓝图事件图表那次运行的一部分：和事件图表一起在工作线程上运行，除非它还不能上工作线程，那样整个图表都会留在主线程上，日志里也不会有一行说明。**Vanilla Player** 就不能上工作线程，所以选了它的每个蓝图都在主线程上运行 Java 更新和事件图表。见[工作线程](./index.md#工作线程)。

### 问题

**Java Updates** 下面的 **Problems**（问题）一行一条地列出：

| 消息 | 表示 | 怎么修 |
| --- | --- | --- |
| `Speed is written by both Vanilla Player and My Update (the later one, My Update, wins)` | 选中的两个更新写同一个变量 | 调整它们的顺序，或去掉一个 |
| `Vanilla Player writes Speed as Float and cannot write it as it is declared: change its type` | 蓝图里有这个变量，但类型不一样 | 把变量的 **Type**（类型）改成提示里说的那个 |
| `my_mod:my_update (not installed)` | 蓝图指定的更新，装着的模组里没有一个提供 | 装上那个模组，或者删掉这一行 |

类型不对的变量不会被锁定，所以可以改它的类型。

## Vanilla Player

**Vanilla Player** 读取 Minecraft 说一个活体实体（玩家或生物）在做什么：它怎么移动、手里拿着什么、往哪看。它不移动任何东西；移动是 Minecraft 的事。它只读 Minecraft 发给每个玩家的信息，所以每个玩家看到的实体动画，和它的拥有者看到的一样。

内置玩家的蓝图就是由它驱动的，见[内置玩家](../../prefabs/built-in-player.md)。

### 用在按 Skin 穿着的预制体上

按 **Skin** 穿着的预制体由 Minecraft 移动，所以 **Get Owning Movement**（获取所属 Mover）什么也找不到。改为给它的蓝图加上 **Vanilla Player**：

1. 打开 `my_anim`。在 **Basic Settings** → **Java Updates** 里点 **+**，选 **Vanilla Player**。
2. `Speed` 已经是一个 `float`：Vanilla Player 会接管它。它写的其他变量会被加进来。
3. 保存。把蓝图放到预制体上之后，按 `Speed` 混合的 `locomotion` 就会跟着你走、小跑和疾跑。

把蓝图放到预制体上的步骤，以及整个过程的视频，在[组件](./component.md#把蓝图放到预制体上)里。

只用你要的变量就行：读 `Speed` 和 `Direction` 的蓝图就能做出走路的动画；再按 `Base` 加一个状态机，处理跳跃、游泳等等。

::: tip 任何原版生物
Vanilla Player 对任何活体实体都有效，不只是玩家。僵尸按 Skin 穿着的预制体，会按僵尸自己的移动来动。只有玩家的身体转向（`BodyTurn`）和原地转身（`TurnAngle`）在生物身上停在 0。
:::

### 它写的每个变量

以度为单位的数是给 **Modify Bone**（修改骨骼）用的旋转，叠加上去，在身体自己的空间里。`Vector3` 角度是（X, Y, Z）。

| 变量 | 类型 | 默认 | 表示 |
| --- | --- | --- | --- |
| `Base` | `int` | 0 | 腿在做什么，见 [Base](#base) |
| `Speed` | `float` | 0 | 沿地面的速度，格每秒：上一个 tick 移动了多远 |
| `Direction` | `float` | 0 | 从身体朝向到移动方向的角度：0 前方，+90 右，−90 左，±180 后方。站着不动时保持不变 |
| `Rate` | `float` | 1 | 腿的片段该播多快，见 [Rate](#rate) |
| `RightAction` | `int` | 0 | 右臂在做什么，见[手臂动作](#手臂动作) |
| `RightWeight` | `float` | 0 | `RightAction` 显示多少，0 到 1 |
| `LeftAction` | `int` | 0 | 左臂在做什么 |
| `LeftWeight` | `float` | 0 | `LeftAction` 显示多少 |
| `UpperAction` | `int` | 0 | 双臂和胸口一起在做什么，见[上半身动作](#上半身动作) |
| `UpperWeight` | `float` | 0 | `UpperAction` 显示多少，0 到 1 |
| `AimPitch` | `float` | 0 | 视线向上或向下多少度，向下为正，在 −60 到 60 之间：弓的瞄准 |
| `ActionRate` | `float` | 1 | 跟着物品走的上半身片段的播放速率：弩的装填（0.5 到 4 之间）。其他情况为 1 |
| `HeadPitch` | `Vector3` | 0 | 按视线俯仰倾斜的头：（−俯仰, 0, 0），俯仰在 −90 到 90 之间 |
| `HeadYaw` | `Vector3` | 0 | 头相对身体转过的角度：（0, −偏航, 0），偏航在 −75 到 75 之间。在 `HeadPitch` 之后应用 |
| `HeadWeight` | `float` | 1 | 头跟着视线时为 1；躺下时（游泳、爬行、滑翔、激流、睡觉、死亡）缓缓降到 0 |
| `BodyTilt` | `Vector3` | 0 | 游泳、激流和鞘翅飞行时整个身体随视线倾斜，鞘翅转弯时侧倾 |
| `BodyTurn` | `Vector3` | 0 | 从 Minecraft 的身体朝向到画出来的朝向，绕竖直轴：一个不会来回翻转的侧步，原地转身。在其他一切之后应用到根上。只对玩家 |
| `TurnAngle` | `float` | 0 | 正在播的原地转身转多少度，向右为正；没在转身时为 0 |
| `RightArmAim` | `Vector3` | 0 | Minecraft 为举盾、举起三叉戟、吹号角摆出的右上臂姿势，已经算上视线和潜行 |
| `RightArmAimWeight` | `float` | 0 | 右臂在做其中一件事时为 1，渐入渐出 |
| `LeftArmAim` | `Vector3` | 0 | 左臂的同一个东西 |
| `LeftArmAimWeight` | `float` | 0 | 左臂的同一个东西 |
| `CapeTurn` | `Vector3` | 0 | 披风相对胸口的角度，按 Minecraft 甩动它的方式 |
| `CapeOffset` | `Vector3` | 0 | 披风从胸甲上往后挪开的距离，单位格；没穿胸甲时为 0 |
| `LeftWingTurn` | `Vector3` | 0 | 左边鞘翅翅膀的角度 |
| `RightWingTurn` | `Vector3` | 0 | 右边鞘翅翅膀的角度 |

手臂和上半身大约用八分之一秒渐入渐出；挥动、抛竿和收线一开始就是满权重。

#### Base

`Base` 是一个下标，按 **Blend Poses by Int**（按整数混合姿势）引脚的顺序：给它 23 个姿势引脚，每个接一个片段。

| `Base` | 状态 | 什么时候 |
| --- | --- | --- |
| 0 | 站立 | 在地面上，静止十分之一秒 |
| 1 | 移动 | 在地面上，在移动（每秒 0.25 格或更快） |
| 2 | 潜行站立 | 潜行，静止 |
| 3 | 潜行 | 潜行，在移动 |
| 4 | 起跳 | 起跳后的头 0.35 秒 |
| 5 | 空中 | 在空中：起跳之后，或从边缘走下去 0.15 秒之后 |
| 6 | 着地 | 下落超过 0.4 秒后着地的 0.22 秒内，移动慢于每秒 3 格，没在潜行 |
| 7 | 水中待机 | 在水里，不在地面上，没在游泳 |
| 8 | 游泳 | 在游泳 |
| 9 | 爬行 | 在水外处于游泳姿势：在台阶下面爬 |
| 10 | 向上攀爬 | 在梯子或藤蔓上，往上爬 |
| 11 | 向下攀爬 | 往下爬 |
| 12 | 攀爬静止 | 抓着不动 |
| 13 | 飞行 | 创造模式或旁观模式下飞行 |
| 14 | 滑翔 | 用鞘翅 |
| 15 | 激流 | 用带激流的三叉戟旋转 |
| 16 | 骑乘 | 坐在某个东西上 |
| 17 | 划船 | 划船 |
| 18 | 睡觉 | 在床上 |
| 19 | 死亡 | 正在死去（一半的实体） |
| 20 | 向前倒下死亡 | 正在死去（另一半） |
| 21 | 转身 | 站着，跟着视线原地转身 |
| 22 | 潜行转身 | 潜行，跟着视线原地转身 |

取第一个符合的，从这个顺序的最前面开始：死亡、睡觉、骑乘、激流、滑翔、飞行、游泳或爬行、水中待机、攀爬、跳跃、着地，然后是潜行或站立和移动。

转身和潜行转身只对玩家发生，而且只在蓝图播放的片段带着 `TurnYaw`、`TurnPhase` 和 `TurnYawWeight` 曲线时才有（内置玩家的转身片段带着）。没有这些曲线时，身体按 Minecraft 的方式转向。

#### Rate

| `Base` | `Rate` |
| --- | --- |
| 站立、移动 | 低于每秒 1.6 格时为速度 ÷ 1.6（身体停下时步子跟着放慢）。高于时为速度 ÷ 5.612，在 1 到 2 之间 |
| 潜行站立、潜行 | 速度 ÷ 1.295，最大 2.5 |
| 爬行 | 几乎静止时为 1，否则速度越快越快 |
| 游泳 | 速度 ÷ 3，在 0.6 到 1.8 之间 |
| 向上攀爬 / 向下攀爬 | 攀爬速度 ÷ 2.35 / ÷ 3，在 0.5 到 1.6 之间 |
| 其他所有 | 1 |

把它接到那个状态的片段或混合空间的播放速率上，脚就能踩稳地面。

#### 手臂动作

`RightAction` 和 `LeftAction`，各按 **Blend Poses by Int** 引脚的顺序：

| 值 | 动作 | 权重 |
| --- | --- | --- |
| 0 | 握持 | 那只手拿着东西时 0.5，空手时 0 |
| 1 | 挥动 | 1，立刻 |
| 2 | 吃 | 1 |
| 3 | 喝 | 1 |
| 4 | 格挡（盾牌） | 1 |
| 5 | 望远镜 | 1 |
| 6 | 号角 | 1 |
| 7 | 刷子 | 1 |
| 8 | 长矛（举起三叉戟） | 1 |
| 9 | 钓鱼（鱼线甩出去了） | 1 |
| 10 | 抛竿 | 1，立刻 |
| 11 | 收线 | 1，立刻 |

`UpperAction` 有事要做时，两只手臂的权重都降到 0：手臂归上半身动作管。

#### 上半身动作

| 值 | 动作 |
| --- | --- |
| 0 | 拉弓瞄准，右手 |
| 1 | 射箭，右手（松手后 0.45 秒） |
| 2 | 弩装填，右手 |
| 3 | 持弩，右手 |
| 4 | 投掷，右手（扔出三叉戟后 0.6 秒） |
| 5 | 拉弓瞄准，左手 |
| 6 | 射箭，左手 |
| 7 | 弩装填，左手 |
| 8 | 持弩，左手 |
| 9 | 投掷，左手 |
| 10 | 受伤（受到伤害后 0.35 秒，没在挥动或使用物品时） |

这些动作进行时 `UpperWeight` 为 1，之后缓缓降到 0。

::: warning 读的是上一个 tick
`Speed` 和 `Direction` 来自实体在上一个游戏 tick 里移动了多远：Minecraft 不发送玩家的速度。一次传送会被读成非常快的一步。
:::

## 你自己的

模组可以注册自己的 Java 更新；它们会出现在每个蓝图的 **Java Updates** 列表里，在 **Vanilla Player** 旁边，用模组给它们起的名字。一个 Java 更新就是一个 `EventGraphRunner`，用一个 id 注册，并带上它写的变量：

```java
public final class LeanUpdate implements EventGraphRunner {
    public static final ResourceLocation ID = ResourceLocation.fromNamespaceAndPath("mymod", "lean");
    public static final List<BlueprintJavaUpdates.Variable> VARIABLES =
            List.of(new BlueprintJavaUpdates.Variable("Lean", VarType.FLOAT));

    @Override
    public void run(AnimGraphInstance instance, float deltaSeconds) {
        int slot = BlueprintJavaUpdates.slot(instance, "Lean", VarType.FLOAT);
        if (slot >= 0) { // -1: this blueprint does not declare Lean as a float
            instance.setParamRaw(slot, 0f /* what only Java can work out */);
        }
    }
}

// from common setup, so both sides have it
BlueprintJavaUpdates.register(LeanUpdate.ID, LeanUpdate::new, LeanUpdate.VARIABLES);
```

| 部分 | 是 |
| --- | --- |
| `BlueprintJavaUpdates.register(ResourceLocation, Supplier<EventGraphRunner>, List<BlueprintJavaUpdates.Variable>)` | 注册它。supplier 为每个有动画的身体做一个新的 runner，所以 runner 可以记住那个身体的东西（计时器、平滑后的值）。同一个 id 注册两次时保留第一个 |
| `new BlueprintJavaUpdates.Variable(name, VarType[, default])` | 它写的一个变量：选了它的蓝图会声明并锁定的那个。`VarType.FLOAT`、`INT`、`BOOL`、`VECTOR`；默认值不给时为 0，是编辑器预览用的值 |
| `EventGraphRunner.run(AnimGraphInstance, float)` | 每次更新时、在事件图表之前调用。那个数是距上次运行欠下的时间，不是帧时间：在 **Update Rate Optimization**（更新频率优化）下，跳过的帧会累加进去 |
| `BlueprintJavaUpdates.slot(instance, name, type)`，然后 `instance.setParamRaw(slot, value)` | 变量写在哪里。蓝图没有这个变量、或者声明的宽度不同时，`slot` 为 -1：写之前先检查 |
| `readyForWorker()` | 默认 false：这个更新会让整个事件图表留在主线程，日志里没有一行说明。只有 `run` 能安全地和游戏并行时才返回 true，见[工作线程](./index.md#工作线程) |
| `initialize`、`beginPlay`、`tick`、`postEvaluate`、`onNotify`…… | 可选：蓝图的生命周期，和事件图表听到的一样 |
| 列表里的名字 | 语言键 `es.abp.java_update.<namespace>.<path>`（`es.abp.java_update.mymod.lean`）；同一个键加上 `.tips` 是它的提示 |

抛出异常的回调会记一次日志，并为那个身体关掉这个更新；链上其余的更新和事件图表照常运行。写依赖 ES 的模组的完整说明在 Java API 那一章。<!-- link: Java API chapter, the page on blueprint Java updates, when it exists -->

## 下一步

- [动画蓝图组件](./component.md)：把蓝图放到预制体上。
