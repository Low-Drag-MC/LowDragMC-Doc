# 转向

身体朝向哪里，以及转过去有多快。这两件事是分开决定的：操控身体的东西说朝哪（Player Input、脚本、蒙太奇的 Turn Window），移动说转多快（Walking 的 **Turn Generator**（转向生成器），或 **Turn Rate**（转向速率））。这一页讲这两件事、给 `my_character` 现成的三种手感，以及还有什么会让身体转向。

```mermaid
flowchart LR
    A["Player Input 的几行"] --> F["请求的朝向"]
    B["脚本的 Orientation Intent"] --> F
    C["Turn Window"] --> F
    F --> V["Remain Vertical"]
    V --> G["Turn Generator 或 Turn Rate"]
    G --> T["新的朝向"]
```

| 问题 | 由谁回答 | 在哪里算 |
| --- | --- | --- |
| 朝哪 | **Player Input**（玩家输入）的几行；脚本的 **Orientation Intent**（朝向意图）；开着的 **Turn Window**（转向窗口） | 在发出请求的地方：操控的玩家的游戏，或者对服务端操控的身体来说是服务端。答案随请求一起传，所以服务端和每次重放都让身体朝同一个方向转 |
| 多快 | 开着的 **Turn Window** 的 **Rate**（转速）；Walking（行走）的 **Turn Generator**；否则是 **Turn Rate** | 在移动里，在每一份要算移动的副本上 |

第一人称对第一个问题有自己的一行，见[第一人称和第三人称](../camera/first-and-third-person.md)。

## 身体朝向哪里

### Player Input 的几行

**Player Input** 组件在脚本的条目运行完之后，每个 tick 请求一个朝向。

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Orient To Movement (Third Person)**（朝向移动方向，第三人称） | 开 | 开：身体朝它移动的方向。关：移动时它朝摄像机看的方向，这样朝向和移动方向之间的夹角就成了 2D 混合空间里完整的横移轴 |
| **Orient To Movement (First Person)**（朝向移动方向，第一人称） | 关 | 玩家用第一人称看时的同一个选择。见[第一人称和第三人称](../camera/first-and-third-person.md) |
| **Finish Turns**（完成转向） | 开 | 转到一半松开按键时，身体会转完到最后那个方向，而不是停在原地。在会转动并带着它走的东西上（船、转盘），那个最后的方向也跟着转 |

每个 tick 要求身体朝向哪里：

| | 按键推着一个方向 | 什么都没推 |
| --- | --- | --- |
| **Orient To Movement** 开 | 推的方向 | **Finish Turns** 开：最后推的方向。关：什么也不请求，保持朝向 |
| **Orient To Movement** 关 | 摄像机看的方向，包括俯仰 | 和上面一样：最后的方向（松开按键时摄像机的方向），或者什么也不请求 |
| 没有摄像机的身体（生物、没有东西透过它看的身体） | 推的方向，不管那一行怎么设 | 同上 |

**Orient To Movement** 关着、站着不动时，转摄像机不会让身体转：没有东西要求它转。要让摄像机拖着站着的身体转，就选下面的 **Leashed To Look**。

::: tip 在玩家的游戏里改它
视角和这几行是在发出请求的地方读的。瞄准时把 **Orient To Movement** 关掉的脚本，必须在操控的玩家的游戏里运行（**Input Action**（输入动作）条目就是这样）；只在 **Server RPC**（服务端 RPC）里做同样的改动，玩家看到的什么都不会变。
:::

<!-- check: the script node that sets the row is named Set Orient To Movement (ScriptProperty name orientToMovement, category es_input) -->

### 从脚本

**Set Movement Input**（设置移动输入）的 **Orientation Intent** 字段以世界方向请求一个朝向，在那个 tick 压过 Player Input 的几行：盯着某个东西的 AI、锁定目标。零方向表示「故意不转」：攻击保持朝向就是这样做的。见[脚本里的输入](../input/input-in-scripts.md)。

### Turn Window 开着时

蒙太奇上的 **Turn Window**（见[战斗和玩法窗口](../../animation/clips/notifies.md#战斗与玩法窗口)）在它的时间段里接管这两个问题，在 Player Input 和脚本都说完之后。

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Turn**（转向） | **Locked** | **Locked**（不能转）：身体保持朝向；只有自己会转的动画才能让它转。**Movement**（跟移动方向）：朝请求移动的方向。**Control Rotation**（跟控制旋转）：朝它的控制器看的方向，这样不按任何键鼠标也能操控身体。**Warp Target**（对准扭曲目标）：朝下面填的那个扭曲目标。**Default**（默认）：身体自己的规则，用于在另一个窗口里面的一段 |
| **Rate** | 360 | 度/秒，代替模式的 **Turn Rate** 和 **Turn Generator**。−1 是立刻转过去。**Locked** 和 **Default** 不用它 |
| **Warp Target**（扭曲目标） | 空 | **Warp Target** 朝向的扭曲目标，按名字。身体上没有这个目标：保持朝向 |
| **Steered By**（对谁生效） | **Anyone** | 它对哪些身体生效：**Anyone**（所有人）、**Player**（玩家，指玩家操控的身体）、**Not Player**（非玩家：生物、boss） |

窗口可以嵌套：最后打开的那个生效。窗口关掉时，身体自己的规则就回来了。在蒙太奇的根运动下，窗口的转向照样进行，**Locked** 除外，它把朝向交给片段。其他战斗窗口在玩法章里讲。

### 还有什么会让身体转向

| 什么 | 效果 | 详见 |
| --- | --- | --- |
| 用根运动带着身体走的蒙太奇 | 朝向归片段管：移动自己的转向被丢掉，除非 **Allow Turn During Root Motion**（根运动期间允许转向，在 Character Movement Settings 里）或这次播放的 **Turn During Root Motion**（根运动时转向）另有设定 | [蒙太奇的根运动](../../animation/montages/root-motion.md#转向) |
| 会转的平台 | 带着身体一起转，除非开了 **Ignore Base Rotation**（忽略基座旋转） | [平台、重力和上方向](./platforms-and-gravity.md) |
| 以覆盖方式混合的分层移动或移动图表 | 它运行期间，它的转向替换模式的转向 | [每种混合模式下的转向](../moves/move-graphs.md#每种混合方式下的转向) |
| Gliding（滑翔） | 按 **Turn Rate** 朝控制器看的方向转，偏航和俯仰都转，不管 Player Input 请求什么。开着的 **Turn Window** 仍然优先决定 | [移动模式](./modes.md) |
| 什么都没有 | 身体保持朝向：没有东西请求，就没有东西让身体转 | |

## 转多快

第一条适用的说了算：

| | 速率 |
| --- | --- |
| 1. 有 **Turn Window** 开着 | 它的 **Rate** |
| 2. 身体在行走，并且 Walking 有 **Turn Generator** | 生成器 |
| 3. 其他情况（其他每个模式，或者 **Turn Generator** 保持为 **Turn Rate**） | **Character Movement Settings**（角色移动设置）里的 **Turn Rate** |

**Turn Rate** 默认是每秒 500 度（−1 到 3600）：转 180° 用三分之一秒多一点。负的速率会立刻转到朝向。三个轴共用这一个额度。这一行在其他设置里的位置见[设置](./settings.md)。

要让转向慢一阵子（沉重的挥砍、眩晕），就在服务端排入一个 **Scaled Turn Modifier**（转向缩放修饰器）：它会乘以 **Turn Rate**，但碰不到负的速率，也碰不到 **Turn Generator**。见 [Scaled Turn Modifier](../moves/modifiers.md#scaled-turn-modifier)。

### Turn Generator

在 **Character Movement**（角色移动）的 **Walking** 分组里。只有 Walking 有：其他每个模式都按 **Turn Rate** 转。选一种，它的几行就出现在下面。

<figure>
<img src="/assets/entitystudio/movement/turn-generator-rows.webp" alt="Walking 分组，Turn Generator 设成 Leashed To Look，下面是 Leash 50 和 Heading Rate 500">
<figcaption><b>Walking</b> 分组，<b>Turn Generator</b> 设成 <b>Leashed To Look</b>：它的 <b>Leash</b> 和 <b>Heading Rate</b> 两行出现在下面。</figcaption>
</figure>

| 种类 | 几行（默认） | 怎么转 |
| --- | --- | --- |
| **Turn Rate** | 没有 | 和没有生成器一样：设置里的 **Turn Rate** |
| **Linear**（线性） | **Heading Rate**（航向速率）500、**Pitch Rate**（俯仰速率）−1、**Roll Rate**（翻滚速率）−1 | 每个轴一个固定速率，度/秒；负数是立刻转过去。俯仰和翻滚默认立刻转过去：它们通常由已经决定好整个姿态的东西驱动 |
| **Exact Damped**（精确阻尼） | **Half Life**（半衰期）0.15 | 每 **Half Life** 秒转完剩下转向的一半：一开始快，然后慢慢收拢，不管 tick 怎么切分都一样。0 或更小就完全不转 |
| **Leashed To Look**（牵引至视线） | **Leash**（牵引）50（0 到 180）、**Heading Rate** 500 | 按 **Heading Rate** 转，但从不让身体落后摄像机看的方向超过 **Leash** 度：慢慢转摄像机，身体不动；转过了牵引的角度，身体就被拖着走，站着时也是。50 就是 Minecraft 自己的值；0 把身体钉在摄像机上；180 就是 **Linear**。俯仰和翻滚立刻转过去。只有在有东西透过这个身体看时，牵引才生效 |
| **Graph**（图表） | **Turn Graph**（转向图表），以及图表声明的每个变量一行 | 由一个移动图表回答朝 **Target Yaw**、**Target Pitch** 和 **Target Roll** 转多快；只读它回答里转向的那部分。找不到图表时身体完全不转。见[转向图表](../moves/move-graphs.md#转向图表) |

只要在行走，每个 tick 都会问生成器，不管有没有东西请求朝向：**Leashed To Look** 就是这样拖动站着不动的身体的。

::: warning 到了空中，生成器就没了
用 **Leashed To Look** 设成 0 钉在摄像机上的身体，一跳起来、游泳、攀爬或飞行，就改按 **Turn Rate** 转：只有 Walking 有 **Turn Generator**。
:::

## Remain Vertical

**Character Movement Settings** 里的一行，默认开着。

| **Remain Vertical**（保持竖直） | 身体 |
| --- | --- |
| 开 | 只绕自己的上方向转。请求的朝向里带着俯仰时，先把它放平；被弄歪的身体会转回竖直 |
| 关 | 请求它朝哪，它就把头指向哪：像跟着摄像机的飞行物。需要一个带俯仰的朝向：**Orient To Movement** 关着，或者脚本的 **Orientation Intent** |

不管哪种，Gliding 都会让身体朝视线倾斜，见[移动模式](./modes.md)。

## 三种手感

在 `my_character` 的根对象上：第一列在 **Player Input** 里，第二列在 **Character Movement** → **Walking** → **Turn Generator** 里。

| 手感 | Player Input | Turn Generator | 身体 | 动画 |
| --- | --- | --- | --- | --- |
| Minecraft 的牵引 | **Orient To Movement (Third Person)** 开 | **Leashed To Look**，**Leash** 50 | 朝它走的方向转，但从不偏离你看的方向超过 50°。站着时一直不动，直到摄像机转过 50°，然后被拖着走 | 八方向混合空间：往后走时，身体保持在摄像机 50° 以内，所以它的移动方向和朝向之间有夹角 |
| 第三人称动作 | **Orient To Movement (Third Person)** 开 | **Turn Rate**，在 **Character Movement Settings** 里把 **Turn Rate** 设成 720 | 总是朝着跑的方向，转得很快。摄像机能绕着站着的身体随便转 | `locomotion` 混合空间，只有前进 |
| 横移射击 | **Orient To Movement (Third Person)** 关 | **Leashed To Look**，**Leash** 0 | 总是朝着摄像机看的方向，站着和移动时都是。**A** 向侧面走 | 八方向混合空间，见 [八方向移动](../../animation/blend-spaces/index.md#八方向移动) |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/turning-styles.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/turning-styles.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/turning-styles.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/turning-styles.en.vtt" srclang="en" label="English">
</video>
<figcaption>摄像机不动时的三种手感：<b>Orient To Movement</b> 开、<b>Turn Rate</b> 720，身体转过去朝着每个行走的方向；关掉并设 <b>Leash</b> 0，它一直朝前，向侧面和后面迈步；<b>Leash</b> 50，摄像机转 140°，把身体拖着转到 90°。</figcaption>
</figure>

<!-- check: how close Minecraft's leash comes to a vanilla player's body was not compared in game; the three feels above were seen as described -->

## 观察它

| 在哪 | 那一行 | 意思 |
| --- | --- | --- |
| 调试器，**Mover** → **Motion**（运动） | `facing … pitch … roll …` | 身体此刻朝向哪里 |
| 调试器，**Mover** → **Motion** | `turning … pitch … roll … °/s` | 它转得多快，偏航在前，和 `facing` 那一行一样；只在转的时候有 |
| 调试器，**Mover** → **Input**（输入） | `face …` | 请求的朝向 |
| 调试器，**Mover** → **Input** | `es:turn_override` | 有 Turn Window 开着：它的速率 |
| 调试器，**Player Input** | `faces where it moves` / `faces where it looks` · `finishes turns` | 这个视角下 Player Input 的几行 |

见[调试](./debugging.md)。

## 坑

| 现象 | 原因 |
| --- | --- |
| 身体从不转 | **Turn Rate** 是 0，或者 **Scaled Turn Modifier** 是 0；**Exact Damped** 的 **Half Life** 是 0；**Graph** 找不到它的图表；脚本请求了零 **Orientation Intent**；**Locked** 的 Turn Window；根运动蒙太奇掌控着朝向 |
| 身体一下就转过去了 | **Turn Rate** 或 **Heading Rate** 是负数 |
| 转摄像机会让站着的身体转 | **Leashed To Look**：这就是牵引在起作用。调高 **Leash**，或者换一种 |
| 横移的身体一跳起来就甩过去 | 只有 Walking 有 **Turn Generator**：在空中用的是 **Turn Rate** |
| 侧着走播的是向前走 | **Orient To Movement** 开着，所以身体朝着移动方向。关掉它，并用 八方向混合空间 |
| 从脚本关掉 **Orient To Movement** 没用 | 它只在服务端运行了。在 **Input Action** 条目里改 |
| 身体不跟着摄像机俯仰 | **Remain Vertical** 开着 |
| 第一人称下身体不朝走的方向 | **Orient To Movement (First Person)** 默认是关的 |
