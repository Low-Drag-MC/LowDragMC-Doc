# 输入上下文

**Input Context**（输入上下文）说明它生效期间，哪个键输入给哪个[输入动作](./input-actions.md)。上下文可以叠在一起：角色自己的按键、武器的、瞄准模式的，各自在它的预制体穿着时、或它的脚本需要时生效。这一页逐行讲 **Default Controls**（默认操作）、上下文的每一行、三种按键、两个上下文怎么共用一个键，以及怎么从 Minecraft 手里拿走鼠标按键。

做法和做动作一样：**Resources**（资源）→ **Input**（输入）→ **Input Context**，选你自己的文件夹，右键 → **Add a New Resource**（添加新资源），重命名，双击在标签页里打开，**Save**（保存）。标签页的用法和[做一个](./input-actions.md#做一个)里一样。

## 逐行看 Default Controls

<figure>
<img src="/assets/entitystudio/movement/default-controls.webp" alt="以只读方式打开的 Default Controls，S 和 D 两条绑定已展开，露出它们的修饰器，Suppress Vanilla 全部未勾选">
<figcaption>只读的 <b>Default Controls</b>，第二条绑定（S）和第四条（D）已展开。<b>Action</b> 一行显示 <b>Move</b>。</figcaption>
</figure>

**registered** 文件夹里的 **Default Controls**（`es_default_controls`）就是新 **Input Context** 组件指定的上下文。**Priority**（优先级）0，**Live In**（生效视角）**Any**（任意），什么都不屏蔽，八条绑定，每条都是 **Key Binding**（按键绑定）：

| 键 | **Key**（按键）行 | **Action**（动作） | **Modifiers**（修饰器） | 给出 |
| --- | --- | --- | --- | --- |
| W | Walk Forwards（向前移动，`key.forward`） | **Move**（移动） | 无 | (1, 0) |
| S | Walk Backwards（向后移动，`key.back`） | **Move** | **Negate**（取反），只勾 X | (−1, 0) |
| A | Strafe Left（向左移动，`key.left`） | **Move** | **Swizzle**（交换轴），**YXZ (swap X and Y)**（YXZ·交换 X 和 Y） | (0, 1) |
| D | Strafe Right（向右移动，`key.right`） | **Move** | **Negate**，只勾 X，然后 **Swizzle**，**YXZ (swap X and Y)** | (0, −1) |
| 空格 | Jump（跳跃，`key.jump`） | **Jump**（跳跃） | 无 | true |
| 空格 | Jump（跳跃，`key.jump`） | **Toggle Flight**（切换飞行） | 无 | true；什么时候触发由动作的 **Repeated Press**（连续按下）决定 |
| Shift | Sneak（潜行，`key.sneak`） | **Sneak**（潜行） | 无 | true |
| Ctrl | Sprint（疾跑，`key.sprint`） | **Sprint**（疾跑） | 无 | true |

四个键怎样组成一个 2D 值：

| 步骤 | |
| --- | --- |
| 每个键都给 1，在 X 上 | 所以没有修饰器的话，四个键都会向前推 |
| S 取反 | X 上是 −1：向后 |
| A 交换轴 | **YXZ** 交换 X 和 Y：1 挪到 Y 上，也就是向左 |
| D 先取反，再交换轴 | X 上是 −1，再挪到 Y：向右。反过来的顺序会先把 1 挪到 Y，再去取反空着的 X，于是 D 会像 A 一样向左推 |
| **Move** 是 **Cumulative**（累加） | 四个相加：按着 W 和 A 得 (1, 1)，W 和 S 得 0 |

长度超过 1 的推动，比如 (1, 1)，在身体接收时会被截成长度 1，所以斜着走不会更快。

这些都是 Minecraft 自己的按键绑定，所以在「按键控制」里把「向前移动」改到别的键上的玩家，在这里也用那个键走。

## 每一行

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Priority** | 0 | 两个生效的上下文绑了同一个键时，优先级高的拿走它，低的完全看不到；优先级相同时，先加上的那个留着它。这只在上下文之间起作用；在同一个上下文里，一个键会输入给它绑到的每个动作。见[共用一个键](#共用一个键) |
| **Live In** | **Any** | **Any**、**First Person**（第一人称）或 **Third Person**（第三人称；**F5** 给出的背后和正面两种视角都算）。没生效的上下文什么都不绑，也什么都不屏蔽：它的键交给更低的上下文，或者还给 Minecraft。见 [Live In](#live-in) |
| **Bindings**（绑定） | 空 | 哪个键输入给哪个动作。**+** 加一行，没有键也没有动作 |
| **Suppress Vanilla**（屏蔽原版） | 全关 | 这个上下文生效时，Minecraft 的鼠标点击不再做哪些事。见[左键和右键](#左键和右键) |

### 一条绑定

**Bindings** 的每一行是一条绑定，标题是玩家所认识的它的键和动作：**Space → Jump**、**C → my_prone**。**Key Binding** 的标题用的是它现在所在的键，所以玩家在「按键控制」里改绑后，这里也跟着显示。还没有键也没有动作的行显示 **Binding**（绑定）。

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Key Source**（按键来源） | **Key Binding** | 哪一种键，见[按键来源](#按键来源)。改它会清空 **Key**：在下面挑一个新种类的键。挑好之前，这一行没有键，也不会从更低的上下文那里拿走键 |
| **Key** | 空 | 键。打字按名字或 id 搜：`walk` 能找到 Walk Forwards（`key.forward`）。列表显示名字，后面跟着 id |
| **Action** | 无 | 它输入给的动作：点一下来选，或从资源面板拖一个进来。留空时这个键什么都不做，比这个上下文低的上下文也看不到它 |
| **Triggers**（触发器） | 空 | 只有这个键什么时候算数：这里放一个 **Hold**（按住），就只有这个键需要按住。在动作自己的触发器之前运行。**+** 加的是一个 **Pressed**（按下） |
| **Modifiers** | 空 | 只对这个键的加工，在动作自己的之前：正是它让 S 能取反、A 能交换轴，而两者都输入给 **Move**。**+** 加的是一个三个轴都勾上的 **Negate** |

改一条绑定的动作，会保留它的触发器和修饰器。

## 按键来源

| **Key Source** | **Key** 是 | 玩家能改绑吗 | 说明 |
| --- | --- | --- | --- |
| **Key Binding** | Minecraft 的一个按键绑定，按名字：`key.jump`、`key.attack`。每个模组的按键绑定也都在列表里 | 能，在「按键控制」里，带着 Minecraft 的冲突提示 | Minecraft 照样用这个键做它别的事：绑到 `key.drop` 上，这个键还是会把手里的物品丢出去。只有鼠标点击能用 **Suppress Vanilla** 拦下来 |
| **Raw Key**（原始按键） | 一个物理按键或按钮，按名字：`key.keyboard.c`、`key.mouse.left` | 不能 | Minecraft 自己对这个键的用途照样进行。打开界面时读作松开，所以在聊天里打字什么也不会按下 |
| **Axis**（轴） | 下面四个轴之一 | 不能 | |

::: info 你自己的动作拿不到玩家能改绑的键
按键绑定必须在游戏启动时、读取任何资产之前就存在，所以你在编辑器里做的动作只能用 **Raw Key**，或者 Minecraft 和已装模组本来就有的按键绑定。要一个出现在「按键控制」里的自己的键，需要几行 Java：[玩家能改绑的键](../java/input.md#玩家能改绑的按键)。
:::

## 四个轴

| **Key** | Id | 它每帧的值 | 用于 |
| --- | --- | --- | --- |
| **Mouse X**（鼠标 X） | `mouse.x` | 鼠标要视角横向转多少，用 Minecraft 的鼠标单位，已经算上玩家的灵敏度、平滑和反转 Y 轴 | 自己转动视角。在生效的上下文里绑了它，就会把视角从 Minecraft 手里拿走 |
| **Mouse Y**（鼠标 Y） | `mouse.y` | 同上，上下方向 | 同 **Mouse X** |
| **View Turned Yaw**（视角转过的偏航） | `view.turned_yaw` | 从上一帧以来视角实际横向转了多少度：是结果，不是请求 | 在 Minecraft 照常转视角的同时，对视角的移动做出反应：倾身、甩一下闪避 |
| **View Turned Pitch**（视角转过的俯仰） | `view.turned_pitch` | 同上，上下方向 | 同 **View Turned Yaw** |

每个轴都把值给在 X 上。绑到 2D 动作的 Y 上时（**Look**（环顾）的上下），需要一个 **Swizzle**，**YXZ**。

::: warning 鼠标轴会拿走摄像机
只要有生效的上下文绑了 **Mouse X** 或 **Mouse Y**，Minecraft 就不再转动玩家：视角只通过 **Add Control Rotation**（添加控制旋转）转动。绑了却什么都不连，摄像机就不动了。不要把 **View Turned** 轴连进 **Add Control Rotation**：转动会反馈给自己，鼠标停下后视角还会继续转。见[自己转动视角](./input-in-scripts.md#自己转动视角)。
:::

## 让上下文生效

| 方式 | 生效期间 | 说明 |
| --- | --- | --- |
| 一个 **Input Context** 组件 | 玩家穿着这个预制体，而且组件在运行时 | 一个对象上可以有好几个。两个组件指定同一个上下文时只绑一次，拿掉其中一个，另一个的键还在。新组件指定的是 **Default Controls** |
| **Add Mapping Context**（添加映射上下文）、**Remove Mapping Context**（移除映射上下文） | 从脚本加上它那一刻起，直到移除它 | 只在玩家自己的游戏里。会计数：加两次就要移除两次。预制体脱下时不会移除：要自己移除。玩家离开世界时消失。见[从脚本加上下文](./input-in-scripts.md#从脚本加上下文) |
| 片段或蒙太奇里的 **Input Context Window**（输入上下文窗口） | 播放头在窗口里时 | 见[蒙太奇里的窗口](./input-in-scripts.md#蒙太奇里的窗口) |

只有玩家自己的身体才算：生物身上、马身上，除了玩家穿着的预制体以外任何东西上的 **Input Context** 组件，都什么也不绑。不管预制体怎么穿它都起作用，但接收按键的 **Input Action**（输入动作）入口只在以 **Replace** 方式穿着时运行，见[两条规则](./index.md#两条规则)。

## 共用一个键

```mermaid
flowchart LR
    H["最高优先级"] --> M["下一个"]
    M --> L["最低"]
    L --> V["Minecraft"]
```

上下文按 **Priority** 从高到低分到各自的键。第一个绑了某个键的生效上下文留着它。

| 情况 | 结果 |
| --- | --- |
| 两个生效的上下文绑了同一个键 | **Priority** 高的拿走它。低的那个对这个键的绑定什么也不做，不管它输入给哪个动作（Input Context 调试器显示 `masked by`） |
| 一个上下文把一个键绑到两个动作上 | 两个都拿到。Default Controls 把空格同时放在 **Jump** 和 **Toggle Flight** 上 |
| 同一个物理键，两种来源 | 算同一个键：**Key Binding** 按它现在所在的键算。跳跃在空格上时，**Raw Key** `key.keyboard.space` 会遮住 **Key Binding** `key.jump`，反过来也一样。在「按键控制」里改绑后，这条绑定就算新键的 |
| 更高的上下文在当前人称视角下没生效 | 它什么也不遮；更低的那个拿到这个键 |
| 一条绑定没有动作 | 它吞掉这个键：从下面所有上下文那里拿走，而且什么也不触发。这是故意的，不会警告；Input Context 调试器显示 `swallowed`。配上高 **Priority**，上下文就是这样挡住一个键的 |
| 找不到一条绑定的动作 | 这个键仍然会从它下面所有上下文那里拿走，日志里会提示一次。Input Context 调试器显示 `action not found` |
| 两个 **Priority** 相同的上下文绑了同一个键 | 先生效的那个留着它。两个同时生效时：**Input Context** 组件排在脚本加的上下文前面，各自按出现的顺序。优先级不同时就一清二楚了 |

叠在默认上下文上面的上下文（瞄准、骑乘、菜单）给更高的 **Priority**，只绑它要改的键：其他键都会落到下面的上下文。

## 你自己的按键

本章的动作放在你自己的上下文 `my_keys` 里，和 Default Controls 并排：

1. 做一个输入上下文 `my_keys`。**Priority** 保持 0，**Live In** 保持 **Any**。
2. 在 **Bindings** 下，每一行按一次 **+**，把 **Key Source** 设成 **Raw Key**：

   | **Key** | **Action** | 用在 |
   | --- | --- | --- |
   | `key.keyboard.c` | `my_prone` | [跳跃与姿态](../character-movement/stances-and-jumps.md) |
   | `key.keyboard.v` | `my_dash` | [例子：冲刺](../moves/motion-warping.md#例子：冲刺) |
   | `key.mouse.right` | `my_aim` | [例子：瞄准时减速](../moves/modifiers.md#例子：瞄准时减速) |
   | `key.keyboard.g` | `my_wall` | [平台、重力与上方向](../character-movement/platforms-and-gravity.md) |

3. **Save**。
4. 打开 `my_character`，选中根对象，**Add Component**（添加组件）→ **Input Context**，把它的 **Input Context** 一行设成 `my_keys`。第一个 Input Context 保持 **Default Controls**。

每条绑定等读到需要它的那一页时再加；还不存在的动作没法选。

| 键 | 在 Minecraft 的默认按键里 |
| --- | --- |
| V、G | 空闲 |
| C | 保存快捷栏（Save Hotbar Activator），只在创造模式下和数字键一起按才有作用 |
| 右键 | 使用物品/放置方块：瞄准时它照样会这样做，除非某个上下文勾上了 [Suppress Vanilla](#左键和右键) 里右键的那几行 |

如果玩家把 Default Controls 绑的某个 Minecraft 按键（跳跃、潜行、疾跑、移动键）改到 C、V 或 G 上，就会有两个上下文绑着同一个键：只有一个能拿到，见[共用一个键](#共用一个键)。

<!-- check: verify in the Key picker that the raw key list offers key.mouse.right and key.keyboard.g under these names -->

## 左键和右键

把鼠标按键绑到动作上，并不会拦下 Minecraft 对这次点击做的事：只把 `key.mouse.left` 绑到 **Attack**（攻击）上，点击会按下 **Attack**，同时照样破坏方块。在 **Suppress Vanilla** 下勾上这个上下文要拦下的：

| **Suppress Vanilla** | 拦下 |
| --- | --- |
| **Break Block (left click a block)**（破坏方块·左键点击方块） | 开始破坏、以及继续破坏准星下的方块 |
| **Attack Entity (left click a mob)**（攻击实体·左键点击生物） | Minecraft 的近战攻击，连同它的伤害和击退 |
| **Swing At Nothing (left click air)**（挥空·左键点击空气） | 空挥 |
| **Use Block (right click a block)**（使用方块·右键点击方块） | 打开方块、贴着它放置，以及对着方块使用手里的物品：Minecraft 先试方块，不行再落到物品上 |
| **Interact With Entity (right click a mob)**（与实体交互·右键点击生物） | 骑乘、交易、喂食、拴绳 |
| **Use Item (right click air)**（使用物品·右键点击空气） | 吃、喝、拉弓、投掷 |
| **Pick Block (middle click)**（选取方块·中键点击） | 创造模式的选取方块 |

| 规则 | |
| --- | --- |
| 在发送任何东西之前 | 被拦下的点击根本不会到服务端，手臂也不会挥动 |
| 只拦开始某件事的那次点击 | 上下文生效时已经在进行的交互（正在拉的弓）会在松开时完成 |
| 只在上下文生效时 | **Live In** 为 **Third Person** 的上下文在第一人称下什么也不拦：点击又归 Minecraft 了 |
| 按 **F5** | 会改变哪些上下文生效。这一刻正按着、又失去了绑定的动作，以 **Canceled**（已取消）或 **Completed**（已完成）结束 |

### 例子：第三人称下的左键

`my_character` 的左键在第三人称下变成 **Attack**，在第一人称下仍归 Minecraft。

1. 做一个输入上下文 `my_combat`。**Live In**：**Third Person**。
2. **Bindings** → **+**：**Key Source** 选 **Raw Key**，**Key** 填 `key.mouse.left`，**Action** 选 **Attack**（`es_attack`）。
3. **Suppress Vanilla**：勾上 **Break Block (left click a block)**、**Attack Entity (left click a mob)** 和 **Swing At Nothing (left click air)**。**Save**。
4. 在 `my_character` 的根对象上再加一个 **Input Context** 组件，设成 `my_combat`。

现在第三人称下左键什么也不破坏，也不挥手；它按下 **Attack**，**Attack** 再按下输入标签 `input.attack`。按 **F5** 切到第一人称，左键又能挖了。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/context-left-click.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/context-left-click.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/context-left-click.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/context-left-click.en.vtt" srclang="en" label="English">
</video>
<figcaption>游戏里打开 <b>F3 + E</b>，角落里是它的 <b>Player Input</b> 几行。第三人称：对着木板按住左键，显示 <code>Attack  Triggered</code>，木板还在。第一人称下 <code>my_combat</code> 不生效：同样的点击把它破坏了。</figcaption>
</figure>

<!-- check: seen in game for a block: in third person no break, no swing, es_attack triggered; in first person broken. Attack Entity and Swing At Nothing were not tried on their own -->

点击接下来做什么由你决定：一个用 `input.attack` 授予的技能（见[授予与激活](../../../../en/entitystudio/gameplay/abilities/granting-and-activation.md#input-tags)，完整的一刀见[第一个技能](../../../../en/entitystudio/gameplay/first-ability.md)），或者一个为 **Attack** 播放蒙太奇的 **Input Action** 入口，见[播放蒙太奇](../../animation/montages/playing.md)。<!-- check: point these two links at the zh chapter 7 pages once they are translated -->

## Live In

| **Live In** | 玩家从哪里看时生效 |
| --- | --- |
| **Any** | 任何视角 |
| **First Person** | 眼睛 |
| **Third Person** | 身体后面，或者在身体前面往回看 |

人称视角是玩家自己的，在他的游戏里读取。一个人称视角配一个上下文，这就是全部的办法：它的按键和它的屏蔽都跟着人称视角走，所以两者不会对不上。如果脚本要在每个人称视角下各做一件事，而不是在某一个下什么都不做，就改读 **Perspective**（视角模式）引脚，见[人称视角](./input-in-scripts.md#人称视角)。其他跟着人称视角变的东西（摄像机、画什么、身体朝哪）在[第一人称与第三人称](../camera/first-and-third-person.md#移动与输入)里。

## 坑

| 现象 | 原因 |
| --- | --- |
| 键没反应 | 一个优先级更高的生效上下文绑了同一个键；或者绑定没有动作；或者上下文在当前人称视角下没生效。Input Context 调试器会指出是哪种 |
| 一个键同时触发了两个本该二选一的动作 | 两条绑定在同一个上下文里：在同一个上下文里，一个键会输入给绑到它的每个动作，同一个键上的 **Raw Key** 和 **Key Binding** 也是这样。用 [Chord Blocker](./triggers-and-modifiers.md#chord-和-chord-blocker)（和弦阻断），或把其中一个挪到单独的上下文里 |
| 左键还是会破坏方块 | 绑鼠标按键本身什么也拦不下：勾上 **Suppress Vanilla** |
| 第一人称下左键归 Minecraft | **Live In** 是 **Third Person**，本来就该这样。要两个人称视角下都拿走就用 **Any** |
| 摄像机不转了 | 有生效的上下文绑了 **Mouse X** 或 **Mouse Y**，却没有东西把 **Look** 连进 **Add Control Rotation** |
| 你对 Default Controls 的改动没用 | 它是只读的。**Create Editable Copy**（创建可编辑副本），然后把 **Input Context** 组件指向副本 |
| 预制体脱下后键还绑着 | 它们是 **Add Mapping Context** 加的，只有 **Remove Mapping Context** 能撤掉 |
| 绑定刚生效时没反应 | 生效那一刻它的键已经按着，而它的动作是 **Digital (Bool)**（数字·布尔）：它要等键松开（调试器显示 `held over`）。这是故意的，这样结束瞄准的那次点击不会同时挥一下 |

Java 方面：[输入上下文](../java/input.md#输入上下文)和[运行时的上下文](../java/input.md#运行时的上下文)。
