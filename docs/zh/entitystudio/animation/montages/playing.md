# 播放蒙太奇

当有东西让一个身体的 **Animation Blueprint**（动画蓝图）组件播放蒙太奇时，蒙太奇就播放：脚本、技能、蓝图自己的事件图表，或者 Java 代码。这一页讲启动、操控和查询蒙太奇的每一个节点和函数，以及它们底下的 Java API。

## 播放的方式

| 从 | 用 | 回调 |
| --- | --- | --- |
| 脚本，或动画蓝图的事件图表 | [Play Montage](#play-montage)（播放蒙太奇） | 会：混入完成、混出、完成、被打断、通知 |
| 技能 | [Play Montage And Wait](#play-montage-and-wait)（播放蒙太奇并等待） | 会，并把蒙太奇和技能绑在一起 |
| 技能，一个片段、没有蒙太奇资产 | [Play Anim And Wait](./additive-and-dynamic.md#play-anim-and-wait)（播放动画并等待） | 会，但没有通知 |
| 任何运行脚本的地方，包括通知的 Script | 动画蓝图组件上的 [Montage Play](#组件函数)（蒙太奇播放） | 不会：返回长度 |
| Java | [`MontagePlayer.play`](#java-api) | 通过 `MontageListener` |

它们全都在 **Animation Blueprint** 组件上播放，而且每个蒙太奇都按它在资源面板里的位置（它的引用）来指定，而不是按它的 **Name**（名称）。

| 节点的 **Object**（对象）/ **Target**（目标） | 在哪播放 |
| --- | --- |
| 一个对象 | 它自己的动画蓝图组件，没有的话用它下面的第一个 |
| 一个组件 | 那个组件 |
| 未连线，在脚本里 | 脚本自己的对象，规则同上 |
| 未连线，在动画蓝图的事件图表里 | 那个蓝图自己的组件 |

::: info 由哪一端播放
在服务端播放的蒙太奇，会到达每个看得见这个身体的玩家。只在某个玩家的游戏里播放的，就只留在那个游戏里。操控这个身体的玩家可以抢在服务端之前播放，两次播放会被对上、当作同一次。见[多人游戏](./multiplayer.md)。
:::

## Play Montage

<figure style="max-width: 720px">
<img src="/assets/entitystudio/animation/play-montage-node.webp" alt="一个 Play Montage 节点，Montage To Play 设为 swing；On Completed 和 On Interrupted 各运行一个 Print，On Notify Begin 运行一个由 Notify Name 提供内容的 Print">
<figcaption>脚本里的 <b>Play Montage</b>。每个 <b>On …</b> 输出都在之后，这次播放发生对应的事情时才运行。</figcaption>
</figure>

**Play Montage** 在节点菜单的 **Montage**（蒙太奇）下面。它启动蒙太奇并立刻往下走；它的 **On …** 输出在之后随播放的进行而触发。

| 输入 | 默认 | 作用 |
| --- | --- | --- |
| **Object** | 这个脚本的对象 | 谁的动画蓝图来播放它：对象自己的，没有的话用它下面的第一个 |
| **Montage To Play**（要播放的蒙太奇） | | 蒙太奇。为空就什么都不播，并在日志里说一次 |
| **Play Rate**（播放速率） | 1 | 多快。负数倒着播（从结尾开始，见 **Starting Position**） |
| **Starting Position**（起始位置） | 0 | 从哪开始，以秒计 |
| **Starting Section**（起始分段） | 空 | 从哪个分段开始。指定了一个分段时，它优先于 Starting Position；指定的不是分段时，记日志并忽略 |
| **Should Stop All Montages**（停止所有蒙太奇） | 开 | 先停掉蒙太奇所在[组](./slots-and-groups.md#组)里正在播放的其他东西 |
| **Prediction Key**（预测键） | 0 | 保持 0。在操控身体的玩家的游戏里会生成一个键；要让服务端的播放和它是同一次，用一个服务端 RPC 把 **Key**（键）输出发上去，在服务端把它填到这里。见[多人游戏](./multiplayer.md#抢在服务端之前播放) |
| **Root Motion Mix Mode**（根运动混合模式） | **Override All**（全部覆盖） | 这次播放的根运动怎样和移动结合，见[混合模式](./root-motion.md#混合模式) |
| **Turn During Root Motion**（根运动时转向） | **Character Movement's Setting**（按角色移动的设置） | 这次播放带着身体走时，移动还能不能转动身体。**Character Movement's Setting**：由角色移动的 **Allow Turn During Root Motion**（根运动期间允许转向）决定。**Locked**（锁定）：片段掌控朝向。**Allowed**（允许）：两边的转向相加 |

| 输出 | 触发于 | 交出 |
| --- | --- | --- |
| （执行） | 立刻，在播放开始之后 | |
| **Async Task**（异步任务） | | 任务本身，带 **Instance ID**（实例 ID：这次播放，蒙太奇事件用它来指称；什么都没播时为 -1）、**Length**（长度：蒙太奇的长度，以秒计）和 **Key**（它所用的预测键） |
| **On Blended In**（混入完成时） | 混入完成：蒙太奇完全上来了 | |
| **On Blend Out**（混出时） | 它在结尾开始混出，没被打断 | |
| **On Completed**（完成时） | 它播到结尾并混出完毕 | |
| **On Interrupted**（被打断时） | 有东西把它截短了，或者它根本没法播放 | |
| **On Notify Begin**（通知开始时） | 这次播放的一个 **Montage Notify**（蒙太奇通知）触发了，或者一个 **Montage Notify Window**（蒙太奇通知窗口）打开了 | **Notify Name**（通知名称） |
| **On Notify End**（通知结束时） | 这次播放的一个 **Montage Notify Window** 关闭了 | **Notify Name** |

```mermaid
flowchart LR
    P["播放"] --> I["On Blended In"]
    I --> B["On Blend Out"]
    B --> C["On Completed"]
    P -.-> X["On Interrupted"]
```

被打断的播放只报一次 **On Interrupted**，永远不报 **On Completed**。**On Notify Begin** 和 **On Notify End** 只收到这次播放的通知，收不到另一个蒙太奇的同名通知。节点会一直监听，直到它的播放结束。

::: warning 以下情况它什么都不播，并立刻报 On Interrupted
**Object** 上或它下面没有动画蓝图；**Montage To Play** 为空，或者指定的不是蒙太奇；或者蒙太奇没有区段。前三种会在日志里说一次；没有区段的蒙太奇什么都不播，也不写日志。节点每运行一次就开始另一次播放：第一次还在播的时候又运行到它，而 **Should Stop All Montages** 开着，第一次就会被打断。
:::

## Play Montage And Wait

技能系统的版本，一个技能任务。它把蒙太奇当作技能自己的来播放，所以技能的蒙太奇函数作用于它，技能结束时也会停掉它。

| 输入 | 默认 | 作用 |
| --- | --- | --- |
| **Task Instance Name**（任务实例名） | 空 | 用来结束或取消这个任务的名字 |
| **Montage To Play** | | 蒙太奇 |
| **Rate**（速率） | 1 | 多快 |
| **Start Section**（开始分段） | 空 | 从哪个分段开始 |
| **Stop When Ability Ends**（技能结束时停止） | 开 | 如果技能先结束，而蒙太奇仍是技能的，就停止它 |
| **Start Time Seconds**（开始时间，秒） | 0 | 没有指定分段时，从哪开始 |
| **Allow Interrupt After Blend Out**（混出后仍报打断） | 关 | 混出开始之后被打断，仍然报 **On Interrupted** |
| **Object** | 技能的身体 | 和 Play Montage 上的一样 |
| **Stop All Montages**（停止所有蒙太奇） | 开 | 和 **Should Stop All Montages** 一样 |
| **Prediction Key** | 0 | 保持 0：用技能自己的键，所以技能的两份副本（玩家和服务端）把这次播放记在同一个键下 |
| **Root Motion Mix Mode**、**Turn During Root Motion** | **Override All**、**Character Movement's Setting** | 和 Play Montage 上的一样 |

它的输出就是 Play Montage 的那些（**Async Task**、**On Completed**、**On Blended In**、**On Blend Out**、**On Interrupted**、**On Notify Begin**、**On Notify End**、**Notify Name**），再加上 **On Cancelled**（被取消时）。

| 和 Play Montage 比 | |
| --- | --- |
| 没法播放 | 报 **On Cancelled**，不是 On Interrupted |
| 被打断 | 报 **On Interrupted**，任务立刻结束：之后再也收不到它的任何消息 |
| 蒙太奇还是技能自己的时候，技能被取消 | 蒙太奇按它自己的混出被停止，并报 **On Interrupted** |
| 任务按名字被取消 | **On Cancelled**；蒙太奇继续播放 |
| 在结尾混出时 | 技能不再是“正在驱动动画的那个”：它的 **Montage Jump To Section**（跳转到分段）再也到不了这个蒙太奇 |
| 玩家的预测被服务端拒绝 | 蒙太奇在 0.25 秒内被收回 |

技能自己的蒙太奇函数作用于它正在播放的那个蒙太奇，只在那个蒙太奇仍是身体当前的蒙太奇时：

| 技能函数 | 作用 |
| --- | --- |
| **Get Current Montage**（获取当前蒙太奇） | 技能最近一次 Play Montage And Wait 播放的蒙太奇；身体放开这个技能之后为空 |
| **Montage Jump To Section** | 把它跳到一个分段；从玩家的游戏调用时，也会请求服务端。在两端都运行的技能会在两端都跳，而服务端在收到玩家的请求时还会再跳一次：在那里，分段开头打开的东西会打开两次 |
| **Montage Set Next Section Name**（设置下一分段名） | 重新链接一个分段；从玩家的游戏调用时，也会请求服务端。如果下一分段名是蒙太奇里没有的，就取消链接 |
| **Montage Stop**（停止蒙太奇） | 停止它（**Override Blend Out Time**（覆盖混出时间），-1：它自己的）。不会请求另一端 |

这个任务在技能里怎么用，见[技能任务](../../../../en/entitystudio/gameplay/abilities/tasks.md#montages)；技能本身见[技能](../../../../en/entitystudio/gameplay/abilities/index.md)。<!-- check: point these two links at the zh chapter 7 pages once they are translated -->

## 组件函数

**Animation Blueprint** 组件有一组蒙太奇调用，脚本用它们来操控正在播放的东西（节点菜单 → **Montage**）。每个都有一个 **Target**：组件本身，或者一个对象，表示它上面或下面的第一个动画蓝图；未连线时是脚本自己的对象。

**Montage** 引脚留空，表示所有蒙太奇，或者正在播放的那个。指定了一个找不到的蒙太奇时，什么都不做（并在日志里说一次）：改了名的蒙太奇，不能让 **Montage Stop** 变成“全部停止”。

| 函数 | 输入 | 返回 | 作用 |
| --- | --- | --- | --- |
| **Montage Play** | **Montage To Play**；**In Play Rate**（播放速率，1）；**Return Value Type**（返回值类型：**Montage Length**（蒙太奇长度）或 **Duration**（时长））；**In Time To Start Montage At**（开始时间，0）；**Stop All Montages**（开） | 数值 | 播放蒙太奇，没有回调：通知的脚本用的就是它，那里没法持有一个任务。返回它的长度，选 **Duration** 时返回长度除以速率。什么都没播时为 0 |
| **Montage Stop** | **In Blend Out Time**（混出时间，-1：蒙太奇自己的）；**Montage** | | 让这个蒙太奇混出，为空时让每个正在播放的都混出。算作被打断 |
| **Montage Jump To Section** | **Section Name**（分段名）；**Montage** | | 跳到这个分段的开头，倒着播时跳到它的结尾 |
| **Montage Set Next Section**（设置下一分段） | **Section Name To Change**（要改的分段名）；**Next Section**（下一分段）；**Montage** | | 改一个分段之后播放哪个分段，只对这次播放有效。Next Section 为空就取消链接；不是分段的名字会被拒绝，保留原链接 |
| **Montage Is Playing**（蒙太奇是否在播放） | **Montage** | 是 / 否 | 正在播放且没在混出。为空：是否有任何一个在播放 |
| **Montage Is Active**（蒙太奇是否活动） | **Montage** | 是 / 否 | 开着且没在混出，暂不暂停都算 |
| **Montage Set Play Rate**（设置播放速率） | **Montage**；**New Play Rate**（新播放速率，1） | | 改一个已经在播放的蒙太奇的速度；为空时改每个活动的。小于 0 倒着播 |
| **Montage Get Play Rate**（获取播放速率） | **Montage** | 数值 | 它的速度；没在播放时为 0（冻结在 0 时也是 0：用 Montage Is Playing 区分两者） |
| **Montage Get Position**（获取位置） | **Montage** | 数值 | 它在哪，以秒计；没在播放时为 0 |
| **Montage Set Position**（设置位置） | **Montage**；**New Position**（新位置） | | 把一个正在播放的蒙太奇移到某个时间点，以秒计。跳过的通知不触发 |
| **Montage Get Current Section**（获取当前分段） | **Montage** | 文本 | 它所在的分段；没在播放时为空 |
| **Is Any Montage Playing**（是否有蒙太奇在播放） | | 是 / 否 | 是否有任何蒙太奇开着，暂停的和正在混出的都算 |
| **Is Montage Window Open**（蒙太奇窗口是否打开） | **Window**（窗口） | 是 / 否 | 此刻身体上任何一个蒙太奇里，这个名字的 **Montage Notify Window**（或攻击窗口）是否打开着。蒙太奇离开窗口的每一种方式都会关掉它：结尾、跳转、停止 |

::: warning 正在混出的蒙太奇不算在播放
每个指定蒙太奇（或让 **Montage** 留空）的函数，都只看还没开始混出的蒙太奇。自动混出一开始，**Montage Jump To Section**、**Montage Set Next Section**、**Montage Set Play Rate**、**Montage Set Position** 和 **Montage Stop** 对它都不起作用，查询函数也回答 0 或空。见[分段](./sections.md#播放中改链接)。
:::

### 在播放、活动、任意

| 蒙太奇正在 | **Montage Is Playing** | **Montage Is Active** | **Is Any Montage Playing** | **Montage Get Position** |
| --- | --- | --- | --- | --- |
| 混入，或完全上来了 | 是 | 是 | 是 | 它的位置 |
| 播放速率为 0 | 是 | 是 | 是 | 它的位置 |
| 停在最后一帧（**Auto Blend Out**（自动混出）关） | 否 | 是 | 是 | 它的位置 |
| 被 Java 暂停 | 否 | 是 | 是 | 它的位置 |
| 混出 | 否 | 否 | 是 | 0 |
| 已经没了 | 否 | 否 | 否 | 0 |

### 从通知的脚本里

蒙太奇上的 **Script**（脚本）通知，会在服务端和每个播放这个蒙太奇的玩家的游戏里运行。从它里面调用 **Montage Play**，会在它们每一个上各自播放。要让后续动作只播放一次、所有人都看到，就在它前面放一个 **Switch Has Authority**（按权威端切换），只让服务端播放，再让服务端的播放到达各个玩家。哪些通知在哪一端触发：[蒙太奇通知在哪里触发](./notifies-and-curves.md#蒙太奇通知在哪里触发)。

<figure>
<img src="/assets/entitystudio/animation/montage-component-functions.webp" alt="一个脚本图表：es_attack 的 Input Action 入口，Started 连进一个按 Montage Is Playing（Montage 为 combo）判断的 Branch；False 运行 Play Montage combo；True 进入第二个按 Is Montage Window Open（Window 为 Window1）判断的 Branch，它的 True 运行 Montage Set Next Section，参数为 Hit1、Hit2 和 Montage combo">
<figcaption>脚本里连招的攻击键：没在播放时，<b>Play Montage</b> <code>combo</code>；正在播放且 <code>Window1</code> 打开时，<b>Montage Set Next Section</b> <code>Hit1</code> → <code>Hit2</code>。</figcaption>
</figure>

## Java API

Java 是播放蒙太奇的一等方式：上面的每个节点都只是同一组调用上的薄薄一层。一个身体的蒙太奇在它的动画蓝图组件上，放在一个 `MontagePlayer` 里。

```java
AnimationBlueprintComponent abp = object.getComponentInChildren(AnimationBlueprintComponent.class);
MontagePlayer montages = abp.montages();
String ref = swingRef; // 蒙太奇的引用，和 Play Montage 引脚里存的一样
Montage swing = object.tree().assets().get(ESAssetKinds.MONTAGE, ref);

int id = montages.play(swing, ref, 1f, 0f, true); // -1：没有可播放的
montages.addListener(new MontageListener() {
    @Override
    public void onMontageEnded(Montage montage, String assetRef, int instanceId, boolean interrupted) {
        if (instanceId == id) {
            montages.removeListener(this);
            // !interrupted 时为完成
        }
    }
});
```

### MontagePlayer

| 方法 | 作用 |
| --- | --- |
| `int play(Montage, String ref, float rate, float startAt, boolean stopAllInGroup)` | 播放它，要求的话先停掉它的组。返回这次播放的 id，对没有可播放内容的蒙太奇返回 -1。要从某个分段开始，就传那个分段的开始时间 |
| `int play(…, int predictionKey)` | 同上，带一个预测键（0 表示没有） |
| `int play(…, int predictionKey, RootMotionMix mix)` | 同上，带根运动混合模式和转向规则：`new RootMotionMix(MoveMixMode.OVERRIDE_ALL, RootMotionTurn.LOCKED)` |
| `int play(Montage, float rate, float startAt, boolean stopAllInGroup)` | 不带引用：能播放，但没法发给其他玩家，它的根运动也没法由移动组件来带 |
| `static int nextPredictionKey()` | 一个新的预测键，和技能用的是同一个计数器 |
| `void stop(float blendOutTime, Montage m)` | **Montage Stop**：这个蒙太奇的活动播放，传 `null` 时为每个活动的播放。小于 0：用它自己的 Blend Out |
| `boolean stopInstance(int id, float blendOutTime)` | 按 id 停止一次播放 |
| `void setPaused(boolean paused, Montage m)` | 暂停或继续。没有节点做这个；暂停不会发给其他玩家，只发它停住的位置 |
| `boolean jumpToSection(String section, Montage m)` | **Montage Jump To Section** |
| `boolean setNextSection(String from, String to, Montage m)` | **Montage Set Next Section**；`""` 取消链接 |
| `boolean setPlayRate(float rate, Montage m)`、`float playRate(Montage m)` | **Montage Set / Get Play Rate**。`null` 设置每个活动蒙太奇的速率 |
| `boolean setPosition(float seconds, Montage m)`、`float position(Montage m)` | **Montage Set / Get Position** |
| `boolean isPlaying(Montage m)`、`boolean isActive(Montage m)` | **Montage Is Playing**、**Montage Is Active**。`null`：任意一个 |
| `boolean hasInstanceOf(Montage m)` | 它是否有任何一次播放存在，正在混出的也算。`null`：**Is Any Montage Playing** |
| `String currentSection(Montage m)` | **Montage Get Current Section** |
| `boolean isWindowOpen(String name)` | **Is Montage Window Open** |
| `MontageInstance activeInstance(Montage m)`、`MontageInstance instance(int id)`、`List<MontageInstance> instances()` | 播放本身。`instances()` 是实时的：不要改它 |
| `void addListener(MontageListener)`、`void removeListener(MontageListener)` | 收到每次播放的事件，见[蒙太奇事件](./events.md#在-java-里) |
| `void terminateAll()` | 立刻结束每次播放，不混合 |

凡是对应节点的 **Montage** 引脚可以留空的地方，`Montage m` 都可以是 `null`。组件自己推进播放器；不要从外面调用 `advance`、`snapshotForEvaluation` 或 `consumeRootMotion`。在游戏主线程上调用播放器。

### MontageInstance

一次播放，由 `play` / `instance(id)` / 监听器交给你。

| 方法 | 回答 |
| --- | --- |
| `montage()`、`assetRef()`、`instanceId()` | 哪个蒙太奇、用什么引用、哪一次播放 |
| `position()`、`playRate()`、`weight()` | 它在哪、多快、现在的混合权重 |
| `currentSection()`、`currentSectionIndex()`、`nextSectionIndex(int)` | 它的分段，以及这次播放里某个分段通向哪里 |
| `isPlaying()`、`isActive()`、`isStopped()`、`isValid()`、`isInterrupted()` | 在推进；没在混出；在混出；还没结束；被截短了 |
| `hasRootMotion()`、`rootMotionMix()`、`predictionKey()` | 它是否移动身体、怎样移动，以及它是在哪个键下播放的 |
| `stopAt(float seconds, Runnable handler)` | 只属于这次播放的一个分支点：正向播放到这个位置时，播放头停下，`handler` 在步进内部运行，就像分支点通知那样。一次只能有一个；`clearStopPoint()` 取消它 |

### 用 Java 做的蒙太奇

蒙太奇可以在代码里搭出来，并注册到一个 id 下；之后在任何本该放蒙太奇文件引用的地方（**Montage To Play** 引脚、过滤器、复制过来的播放），都用这个 id 来指定它，在编辑器里则以 **Read-only**（只读）打开。

```java
Montage dodge = new Montage(
        "dodge", Montage.DEFAULT_GROUP,
        List.of(new MontageSlotTrack(MontageSlotTrack.DEFAULT_SLOT,
                List.of(new MontageSegment(rollClipRef, 0f, rollClipLength)))),
        Montage.defaultSections(),
        new MontageBlend(0.1f), new MontageBlend(0.2f),
        Montage.BLEND_OUT_TRIGGER_DEFAULT, true,
        "", 0, new NotifyEvent[0]);
Montages.register(ResourceLocation.fromNamespaceAndPath("mymod", "dodge"), dodge); // 以 "mymod:dodge" 播放
```

| 类型 | 是 |
| --- | --- |
| `Montage(name, group, slotTracks, sections, blendIn, blendOut, blendOutTriggerTime, autoBlendOut, syncGroup, syncSlotIndex, notifies)` | 资产。其他构造函数还能加通知轨道、曲线和标签。不可变：可以共享，永远不要修改 |
| `MontageSlotTrack(slot, segments)` | 一个槽位的那一行 |
| `MontageSegment(clipRef, startPos, animStart, animEnd, playRate, loopCount)`、`MontageSegment(clipRef, startPos, clipLength)` | 上面的一个片段；简短形式是整个片段播一次 |
| `MontageSection(name, time, next)` | 一个分段；`MontageSection.NONE`（`""`）不通向任何分段 |
| `MontageBlend(time)`、`MontageBlend(time, AlphaBlendOption, blendProfile)` | 一次混入或混出 |
| `Montages.register(id, montage)`、`Montages.get(id)`、`Montages.unregister(id)` | 注册表。同一个 id 注册两次，保留第一个 |
| `DynamicMontage(clipRef, slot, blendIn, blendOut, playCount).ref()` | 当蒙太奇播放的片段，见[动态蒙太奇](./additive-and-dynamic.md#动态蒙太奇) |

Java API 章会完整讲怎样基于 ES 写模组。<!-- link: Java API chapter, when it exists -->

## 坑

| 现象 | 原因 |
| --- | --- |
| 立刻报 **On Interrupted**，什么都没播 | 见 [Play Montage](#play-montage) 下面的警告；日志会说是哪种 |
| 在播放（事件会触发）但什么都不显示 | 图表里没有那个名字的 Slot 节点，见[蒙太奇不显示时](./slots-and-groups.md#蒙太奇不显示时) |
| 对一个蒙太奇的 **Montage Stop** 停掉了另一个 | 两个都还是默认的 **Name** `Montage`，见[给每个蒙太奇起自己的 Name](./editor.md#基本设置) |
| 第二次按键让攻击重新开始，而不是接下去 | 每运行一次 Play Montage 就是一次新的播放。先检查 **Montage Is Playing**，再用分段操控正在播放的那个 |
| 从 Java 播放，没有根运动，其他玩家也看不到 | 播放时没带引用 |
