# 蒙太奇事件

任何想知道一个身体的蒙太奇在做什么的东西，不管蒙太奇是谁播放的，都监听**蒙太奇事件**：蒙太奇开始了、混入完成了、换了分段、开始混出了、结束了，或者经过了一个蒙太奇通知。这一页列出每个事件、它的输出和过滤器、它们到来的顺序，以及怎样从 Java 收到它们。

<figure style="max-width: 460px">
<img src="/assets/entitystudio/animation/montage-event-node.webp" alt="一个设为 On Montage Notify Begin 的 Event 节点：Notify 为 Hit，Which montage 为 By tag ability.attack；输出 Next、Montage、Montage Ref、Instance Id、Name">
<figcaption>一个设为 <b>On Montage Notify Begin</b>（蒙太奇通知开始时）的 <b>Event</b>（事件），等待任何带 <code>ability.attack</code> 标签的蒙太奇上的 <code>Hit</code>。</figcaption>
</figure>

在脚本里，或在动画蓝图的[事件图表](../animation-blueprint/event-graph.md#蒙太奇事件)里，加一个 **Event** 节点，在它的 **Event** 行里选择事件。它收到的是它自己对象的动画蓝图的蒙太奇，没有的话是它下面第一个动画蓝图的。

## 事件

| 事件 | 触发于 | 它自己的输出 |
| --- | --- | --- |
| **On Montage Started**（蒙太奇开始时） | 一个蒙太奇开始，不管是谁播放的 | |
| **On Montage Blended In**（蒙太奇混入完成时） | 它到达满权重（没有混入时，在它开始之后的那次更新上） | |
| **On Montage Section Changed**（蒙太奇分段切换时） | 它进入另一个分段：通过链接、跳转、用 **Montage Set Position**（蒙太奇设置位置）挪进另一个分段，或者循环回到同一个分段。开始时所在的分段不算 | **Section**（分段）、**Looped**（已循环） |
| **On Montage Blending Out**（蒙太奇混出时） | 它开始混出，因为到了结尾，或者有东西停止了它。交还控制的地方 | **Interrupted**（被打断） |
| **On Montage Ended**（蒙太奇结束时） | 它混出完毕、已经没了。比 Blending Out 晚：用它来做清理 | **Interrupted** |
| **On Montage Notify Begin** | 一个 **Montage Notify**（蒙太奇通知）触发，或者一个 **Montage Notify Window**（蒙太奇通知窗口）或 **Attack Window**（攻击窗口）打开 | **Name**（名称） |
| **On Montage Notify End**（蒙太奇通知结束时） | 一个 **Montage Notify Window** 关闭，因为播过了它的结尾，或者蒙太奇在它里面被停止了 | **Name** |

每个事件还都交出：

| 输出 | 是 |
| --- | --- |
| **Next**（然后） | 每触发一次运行一次 |
| **Montage**（蒙太奇） | 蒙太奇的 **Name**（来自它的 Basic Settings） |
| **Montage Ref**（蒙太奇引用） | 它在资源面板里的位置：**Montage To Play**（要播放的蒙太奇）引脚里存的就是它，也是两个蒙太奇不可能共用的身份 |
| **Instance Id**（实例 ID） | 这次播放，和 Play Montage 的 **Instance ID** 一样：用来区分同一个蒙太奇的两次播放 |
| **Interrupted** | 它是被停止的、而不是播完的时为真 |
| **Section**、**Looped** | 进入的分段；分段链接回它自己时为真 |
| **Name** | 通知的 **Name** |

## 过滤器

| 过滤引脚 | 在 | 收到 |
| --- | --- | --- |
| **Which montage**（哪个蒙太奇） | 每个事件 | **Any montage**（任意蒙太奇）、**This montage**（指定蒙太奇，一个资产）、**By tag**（按标签：每个带这个标签或它下面标签的蒙太奇）、**By name**（按名称：蒙太奇的 Name）。为空就收到每个蒙太奇 |
| **Notify**（通知） | 两个通知事件 | 只收这个名字的通知，完全一致（大小写也算）。为空就收到每个蒙太奇通知；用 **Name** 来分支 |

| **Which montage** | 值 | 匹配 |
| --- | --- | --- |
| **Any montage** | 空 | 身体上的一切 |
| **This montage** | 从资源面板选的一个蒙太奇 | 只有那个资产，按它的引用。最稳妥：改它的 Name、在别处复制一份都不会改变它 |
| **By tag** | 一个标签，显示为 `#ability.attack` | 每个带 `ability.attack`、`ability.attack.light`……标签的蒙太奇。见[标签](./slots-and-groups.md#标签) |
| **By name** | 文本 | 每个 **Name** 是这个的蒙太奇：Name 相同的两个蒙太奇都会匹配。新蒙太奇的 Name 是建它时的文件名，见[基本设置](./editor.md#基本设置) |

在通知事件上，两个过滤器同时生效：**Notify** `Hit` 加上 **Which montage** **By tag** `ability.attack`，只收到攻击上的 `Hit`，收不到闪避上的 `Hit`。

## 顺序和时机

```mermaid
flowchart LR
    S["开始"] --> I["混入完成"]
    I --> C["分段切换"]
    C --> O["开始混出"]
    O --> E["结束"]
```

| 事件 | 送达 |
| --- | --- |
| **On Montage Started** | 立刻，在播放调用之内：在 **Play Montage**（播放蒙太奇）的下一个节点运行之前 |
| **On Montage Blending Out**、**On Montage Blended In**、**On Montage Section Changed**、**On Montage Ended** | 身体的每个蒙太奇都为这次更新推进完之后，按这个顺序。监听者永远不会看到一个推进到一半的蒙太奇 |
| **On Montage Notify Begin / End** | 通知送达时：在它准确的帧上，在蒙太奇的步进之内（两种蒙太奇通知类型都是[分支点](./notifies-and-curves.md#分支点)）。**Attack Window** 和其他通知一起在更新之后送达，除非它的 **Branching Point**（分支点）开着 |

一次更新里可以同时到来好几个事件：一个短蒙太奇可以在另一个蒙太奇混入完成的同一次更新上混出并结束。

## 被打断，按原因

**Interrupted** 只有在蒙太奇播到一个不通向任何分段的分段结尾时才为假；被停止、被同组或带根运动的新来者顶掉、它的技能结束、服务端停止或拒绝了它，都报真。每一种原因，以及每种原因结束时用的混合：[蒙太奇结束的方式](./blending.md#蒙太奇结束的方式)。

## 在哪里监听

| 监听的位置 | 运行在 | 用于 |
| --- | --- | --- |
| 预制体上的脚本 | 服务端和每个玩家的游戏 | 玩法：窗口里的伤害、连招的下一步、交还控制。在应用任何必须只发生一次的东西之前，先确认你在服务端（**Switch Has Authority**（按权威端切换）） |
| 动画蓝图的事件图表 | 只在每个玩家的游戏里 | 外观：蒙太奇播放时设置一个蓝图变量、切换一个层 |
| **Play Montage** 自己的输出 | 那个节点运行的地方 | 跟踪你自己启动的一次播放 |

| | **Play Montage** 的输出 | 蒙太奇事件 |
| --- | --- | --- |
| 收到 | 它启动的那一次播放 | 身体上每一次播放，来自任何人：脚本、技能、服务端、另一个玩家的预测 |
| 通知 | 只有这次播放的 | 每个蒙太奇的，按 **Notify** 和 **Which montage** 过滤 |
| 分段切换、开始 | 没有 | 有 |
| 在玩家的游戏里，服务端播放的蒙太奇 | 没有节点可以回调 | 有 |

哪些通知在哪一端触发，以及为什么任何必须只发生一次的东西都要放在 **Switch Has Authority** 后面：[蒙太奇通知在哪里触发](./notifies-and-curves.md#蒙太奇通知在哪里触发)。

脚本只收到它自己对象的蒙太奇：剑的脚本里的事件，收不到拿着它的角色的蒙太奇，除非剑的对象就是那个角色，或者包含它的动画蓝图。

## 例子：每次攻击都有的伤害窗口

1. 在 **Basic Settings**（基本设置）→ **Tags**（标签）里，给每个攻击蒙太奇打上 `ability.attack` 下面的一个标签。
2. 在每个上面，在刀刃击中的那几帧上加一个名为 `Hit` 的 **Montage Notify Window**。
3. 在角色的脚本里：一个 **Event**，设为 **On Montage Notify Begin**，**Notify** `Hit`，**Which montage** **By tag** `ability.attack`。然后接 **Switch Has Authority**，在服务端上做这次命中要做的事。
4. 第二个 Event，**On Montage Notify End**，过滤器相同，用来关闭它。

一对入口就能服务每一次攻击，现在的和以后的都行：新的攻击只需要标签和窗口。

<figure>
<img src="/assets/entitystudio/animation/montage-events-damage-window.webp" alt="一个脚本图表：On Montage Notify Begin，Notify 为 Hit，Which montage 为 By tag ability.attack，连进 Switch Has Authority，它的 Authority 运行一个 Print，内容是由 Montage 和 Instance Id 拼成的 Format；下面是 On Montage Notify End 的同样一组">
<figcaption>脚本里的伤害窗口：一个 <b>On Montage Notify Begin</b> 入口，一个 <b>On Montage Notify End</b> 入口，都过滤为带 <code>ability.attack</code> 标签的蒙太奇上的 <code>Hit</code>；只有服务端那一侧，即 <b>Authority</b>（权威端），继续往下走。</figcaption>
</figure>

## 在 Java 里

`MontagePlayer.addListener(MontageListener)` 收到的是同样的时刻；每个方法都有默认实现，所以只实现你需要的。见 [Java API](./playing.md#java-api)。

| `MontageListener` 方法 | 调用于 |
| --- | --- |
| `onMontageStarted(MontageInstance)` | 立刻，在 `play` 之内 |
| `onMontageBlendedIn(MontageInstance)` | 更新之后，它到达满权重时 |
| `onMontageSectionChanged(MontageInstance, String section, boolean looped)` | 更新之后 |
| `onMontageBlendingOut(MontageInstance, boolean interrupted)` | 更新之后；只在第一次停止时调用一次 |
| `onMontageEnded(Montage, String assetRef, int instanceId, boolean interrupted)` | 更新之后。那时这次播放已经没了，所以交出的是它的蒙太奇、引用和 id |
| `onMontagePlayRateChanged(MontageInstance, float rate)` | 立刻，在正在进行的播放的速率被改成另一个值时。没有节点能收到它 |
| `onMontageNotifyBegin(int instanceId, String name, NotifyFire)`、`onMontageNotifyEnd(…)` | 蒙太奇通知触发，或窗口打开 / 关闭时 |

监听者可以在这些调用里面播放、停止或操控蒙太奇。用完之后移除它（`removeListener`），否则它会收到这个身体以后播放的每一个蒙太奇。

## 坑

| 现象 | 原因 |
| --- | --- |
| 某个入口从来不运行 | 过滤器按 **Name** 指定蒙太奇，而蒙太奇的 Name 不是这段文字（给文件改名不会改 Name）；或者蒙太奇上没有那个标签。试试 **This montage** |
| 某个入口为错误的蒙太奇运行 | 用了 **By name**，而两个蒙太奇共用一个 Name；或者通知事件上没设 **Which montage**，另一个蒙太奇有同名的通知 |
| 多人游戏中伤害应用了两次 | 入口在服务端和玩家的游戏里都运行。在前面放一个 **Switch Has Authority** |
| 只在服务端的测试里，事件图表什么都没收到 | 事件图表从来不在服务端运行 |
| 开始时没收到 **On Montage Section Changed** | 播放开始时所在的分段不会发这个事件 |
