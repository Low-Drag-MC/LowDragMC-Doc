# 骨骼控制

片段是事先录好的：它不知道地面在哪、目标站在哪，也不知道左手应该一直握在双手剑上。**Skeletal controls**（骨骼控制）是在片段混合之后直接移动骨骼的动画图表节点。每个节点接收一个姿势，改动其中一些骨骼，再把姿势传下去。这一页讲它们的共同之处（怎么添加、空间、**Alpha**、**Performance**（性能）、控制柄）和只动一根骨骼的控制节点；IK 求解器和腿部节点各有自己的页面。

```mermaid
flowchart LR
    A["混合后的姿势"] --> S["Slot"]
    S --> B["Foot Placement"]
    B --> C["Leg IK"]
    C --> D["Look At"]
    D --> O["Output Pose"]
```

<figure>
<img src="/assets/entitystudio/animation/add-node-ik.webp" alt="动画图表里的 Add Node，搜索 ik：CCDIK、FABRIK、Leg IK、Spline IK、Two Bone IK">
<figcaption>在动画图表里右键 → <b>Add Node</b>（添加节点），搜索 <code>ik</code>。</figcaption>
</figure>

## 这些节点

所有移动骨骼的节点，以及它们在哪里讲：

| 节点 | 作用 | 说明在 |
| --- | --- | --- |
| **Modify Bone**（修改骨骼） | 设置或叠加一根骨骼的位置、旋转和缩放 | [Modify Bone](#修改骨骼) |
| **Look At**（注视） | 转动一根骨骼，让它的某根轴指向一个点 | [Look At](#注视) |
| **Apply Limits**（应用限制） | 让骨骼保持在一个角度范围里 | [Apply Limits](#应用限制) |
| **Observe Bone**（观察骨骼） | 什么都不改：显示一根骨骼在图表这个位置上在哪里 | [Observe Bone](#观察骨骼) |
| **Two Bone IK**（双骨骼 IK） | 弯曲一条两根骨骼的肢体，让它的末端够到一个点 | [IK](./ik.md#双骨骼-ik) |
| **Leg IK**（腿部 IK） | 弯曲每条腿，让它的脚够到它的 IK 脚部骨骼 | [IK](./ik.md#腿部-ik) |
| **FABRIK** | 把任意长度的骨骼链拉到一个点上 | [IK](./ik.md#fabrik) |
| **CCDIK** | 逐个关节地把骨骼链转向一个点 | [IK](./ik.md#ccdik) |
| **Spline IK**（样条 IK） | 让骨骼链沿着一条你塑形的曲线摆放 | [IK](./ik.md#样条-ik) |
| **Foot Placement**（脚部放置） | 让脚踩在脚下的地面上，并降低骨盆 | [脚部与扭曲](./feet-and-warping.md#脚部放置) |
| **Stride Warping**（步幅扭曲） | 拉长或缩短步幅，让脚不打滑 | [脚部与扭曲](./feet-and-warping.md#步幅扭曲) |
| **Orientation Warping**（朝向扭曲） | 把下半身转到移动方向上，再把脊柱转回来 | [脚部与扭曲](./feet-and-warping.md#朝向扭曲) |
| **Anim Dynamics**（动画动力学） | 一串按简单物理摆动的骨骼：头发、尾巴 | [物理节点](./physics-nodes.md#动画动力学) |
| **Rigid Body**（刚体） | 在姿势上模拟物理资产的刚体 | [物理节点](./physics-nodes.md#刚体) |
| **Control Rig**（控制绑定） | 在姿势上运行一个控制绑定资产 | [控制绑定节点](./control-rig-node.md) |

它们都在 **Add Node** 的 **Pose › Skeletal Controls**（姿势 › 骨骼控制）下面，只有 **Control Rig** 在 **Pose › Control Rig**（姿势 › 控制绑定）下面。

## 添加一个

1. 在动画图表里右键 → **Add Node** → **Pose** → **Skeletal Controls**，或者输入名字的一部分。
2. 把要改的姿势连进 **Source**（源），再把节点的 **Pose** 连到下一步：下一个控制节点，或 **Output Pose**（输出姿势）。
3. 选中节点。它的设置在 **Inspector**（检视面板）里：先是它的骨骼，然后是它自己的分类，最后是 **Alpha** 和 **Performance**。
4. 填好每个骨骼字段：输入骨骼名，或者从 **Skeleton**（骨架）标签把骨骼拖上去。预览的骨架里没有的名字会变红；但名字会保留下来，因为这个蓝图可能本来就是给另一副骨架用的。

节点标题跟着它的主骨骼：`Look At: head`、`Two Bone IK: hand_l`。

| 规则 | 原因 |
| --- | --- |
| 顺序有关系 | 每个节点都在交给它的姿势上工作。Foot Placement 放在 Leg IK 之前；Look At 放在所有会转动脊柱的节点之后，否则脊柱又会把头转开 |
| 放在 **Slot**（槽位）之后 | 控制节点只改连进它的姿势。放在 Slot 前面的话，在这个槽位里播放的蒙太奇会盖掉它的结果 |
| 一根骨骼只归一个节点 | 两个节点写同一根骨骼时，后一个说了算，并且从前一个留下的结果开始 |

<figure>
<img src="/assets/entitystudio/animation/skeletal-control-inspector.webp" alt="选中一个新的 Two Bone IK 节点：Source、Effector Location、Joint Target Location 和 Alpha 引脚；检视面板里是 IK Bone、Lower Bone 和 IK 分组">
<figcaption>选中一个新的 <b>Two Bone IK</b>：引脚在节点上，设置在图表的 <b>Inspector</b> 面板里。</figcaption>
</figure>

## 空间

很多设置会问位置或旋转是在哪个坐标系里给的。到处都是同样四个选择：

| 空间 | 意思 | 对 `es_player` 来说 |
| --- | --- | --- |
| **World Space**（世界空间） | 世界的坐标，单位是格。蓝图的预览里没有世界：这时它就是骨架自己的空间 | 世界里的一个点：角色看向的地方 |
| **Component Space**（组件空间） | 骨架自己的空间：整个角色的坐标系，跟着角色移动和转动 | 原点在两脚之间的地面上，+Y 向上，−Z 是它面朝的方向，+X 在它右边 |
| **Parent Bone Space**（父骨骼空间） | 骨骼的父骨骼的坐标系 | 片段给这根骨骼打的关键帧数值 |
| **Bone Space**（骨骼空间） | 一根骨骼自己的坐标系：节点的骨骼，或者设置旁边指定的目标骨骼 | 「就在右手握把前面一点」 |

ES 导入的骨架里，长度的单位是格：导入时已经把模型的缩放烘焙进骨骼。用三个数输入的旋转是欧拉角（度），先绕 X，再绕 Y，再绕 Z。

::: tip
输入位置之前，先在这根骨骼上放一个 [Observe Bone](#观察骨骼)，读出它在你要用的空间里的位置。
:::

`es_player` 在组件空间里大约是：`hips` 在 (0, 0.70, 0)，`chest` 在 (0, 1.11, 0)，`head` 在 (0, 1.41, 0)，`upper_arm_r` 在 (0.35, 1.29, 0)，`hand_r` 在 (0.35, 0.76, 0)，`foot_r` 在 (0.12, 0.12, 0)。绑定姿势下它的手臂和腿都笔直下垂。

## 共用设置

每个骨骼控制节点最后都有两个分类：**Alpha** 和 **Performance**。有两个例外：

| 节点 | 有 |
| --- | --- |
| **Observe Bone** | 没有 Alpha：它什么都不写。只有 Performance |
| **Anim Dynamics** | 一个普通的 **Alpha** 引脚，两个分类都没有 |

### Alpha

控制节点作用的强度：**0** 时姿势原样通过，**1** 时控制节点完全生效，介于两者之间时，它移动过的骨骼会往动画那边混合回去。**Alpha Input Type**（Alpha 输入类型）选择由什么驱动它（一个数，骨骼控制节点上未连线时为 1；一个带淡入淡出的开关；或者一条曲线，从这一帧流进控制节点的姿势上读取），每种类型和每一行的作用都和动画图表的 [Alpha](./index.md#alpha) 里讲的一样。

### 性能

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **LOD Threshold**（LOD 阈值） | −1 | 这个控制节点还会运行的最后一档大小，−1 表示每一档都运行。档位来自动画蓝图组件上的 **Update Rate Optimization**（更新频率优化），按实体在屏幕上有多大来分：占满屏幕时是 0。这里填 0 表示「只在近到能看出差别时运行」。超过阈值时，控制节点连引脚都不读 |

**Update Rate Optimization** 关着时（默认），每个实体都在第 0 档，所以每个控制节点都会运行；在编辑器的预览里它也从不生效。见组件的[性能和服务端](../component.md#性能与服务端)这几行，以及[性能](../debugging-and-performance.md#性能)。

### 能做成引脚的设置

有些行的右端有一个小开关 **Pin**（引脚）。勾上后，这个设置会变成节点上的一个输入引脚，这一行自己的编辑控件藏起来；由图表来驱动它，未连线的引脚保留这一行原来的值（见[设置做成引脚](./index.md#把设置做成引脚)）。哪些设置能做成引脚，列在每个节点下面。有几个一开始就是引脚：Rigid Body 的 **External Force**（外力），Orientation Warping 的 **Current Clip**（当前片段）和 **Target Time**（目标时间）。

### 预览里的控制柄

在动画蓝图编辑器的预览里，控制节点会按它们自己的解算结果，画出它们做了什么。预览顶栏上的 **Gizmos**（控制柄）菜单可以逐类开关：

| 行 | 默认 | 意思 |
| --- | --- | --- |
| **Visible**（可见） | 开 | 是否画这一类 |
| **Show All**（全部显示） | 关 | 给每个节点都画，而不是只画选中的那个。对 **Anim Dynamics** 和 **Rigid Body** 有用，否则它们只画图表里选中的那个节点 |

| 控制柄 | 画出 |
| --- | --- |
| **Look At** | 黄色：从骨骼到这一帧它看向的地方。蓝色：到目标。绿色：转向过程中到旧目标。红色箭头：转动后的注视轴，带一个表示 **Look At Clamp**（注视钳制）的圆环 |
| **Two Bone IK** | 肢体的三个关节连成琥珀色三角形；每个关节到关节目标各有一条红线 |
| **Leg IK** | 每条腿从脚到髋部画成绿色；它被弯向的那个 IK 脚上有一个红叉。节点放弃的腿什么都不画 |
| **FABRIK** / **CCDIK** | 它移动过的骨骼链（FABRIK 绿色，CCDIK 蓝色）；执行器所在处有一个红叉 |
| **Spline IK** | 曲线是橙色，手柄是粉色的叉，骨骼链是绿色 |
| **Foot Placement** | 动画里的脚是蓝色；放置后的脚着地时红色、重新着地时橙色、自由时绿色；一条往下到它踩着的地面的线，以及离地圈和重新着地圈 |
| **Orientation Warping** | 红色：身体移动的方向。蓝色：动画移动的方向（Graph 模式）。绿色：下半身被转到的方向 |
| **Observed Bones**（观察骨骼） | 每根被观察的骨骼上一个小三轴标记：X 红、Y 绿、Z 蓝 |
| **Anim Dynamics** / **Rigid Body** | 见[物理节点](./physics-nodes.md#控制柄) |

::: info 只是图，不是手柄
预览里没有移动工具：控制柄拖不动。要移动目标，就改喂给它的东西：引脚的值，或者[预览值](../editor.md#预览值)里的变量。
:::

<figure style="max-width: 420px">
<img src="/assets/entitystudio/animation/gizmos-menu.webp" alt="动画蓝图的预览，Gizmos 菜单展开，每类控制柄一项；es_player 头上有 Look At 的圆环和黄线">
<figcaption>预览的 <b>Gizmos</b> 菜单。每一项展开后是 <b>Visible</b> 和 <b>Show All</b>。</figcaption>
</figure>

## 修改骨骼

设置或叠加一根骨骼的平移、旋转和缩放。三者各有自己的模式和空间，每个模式一开始都是 **Ignore**（忽略）：新建的节点什么都不动，直到你打开其中一个。

用它让一个数驱动一根骨骼：用变量转头、把头变大、按姿态抬起尾巴。内置玩家就是用一排 Modify Bone 节点转动它的头、手臂和翅膀。

| 引脚 | 类型 | 未连线时 | 是什么 |
| --- | --- | --- | --- |
| **Source** | 姿势 | | 要改的姿势 |
| **Translation**（平移） | 向量 | 0, 0, 0 | 位置，按 **Translation Mode**（平移模式）使用 |
| **Rotation**（旋转） | 向量 | 0, 0, 0 | 旋转，欧拉角（度），按 **Rotation Mode**（旋转模式）使用 |
| **Scale**（缩放） | 向量 | 1, 1, 1 | 缩放，按 **Scale Mode**（缩放模式）使用 |
| **Alpha** | 数字 | 1 | 见 [Alpha](#alpha) |
| **Pose**（输出） | 姿势 | | 改过的姿势 |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Bone to Modify**（要修改的骨骼） | 空 | 这根骨骼。它的子骨骼会跟着动，和任何骨骼下面的子骨骼一样 |
| **Translation Mode** | Ignore | **Ignore** 保留动画里的位置；**Replace Existing**（替换现有）把它设成引脚的值；**Add to Existing**（添加至现有）把引脚的值加上去 |
| **Translation Space**（平移空间） | Component Space | **Translation** 引脚的坐标系。在 **Bone Space** 里，加上 (0, 0.1, 0) 会让骨骼沿着自身移动 |
| **Rotation Mode** | Ignore | **Replace Existing** 把旋转设成引脚的值；**Add to Existing** 在动画之上再按引脚转动骨骼 |
| **Rotation Space**（旋转空间） | Component Space | **Rotation** 引脚的坐标系 |
| **Scale Mode** | Ignore | **Replace Existing** 设置缩放；**Add to Existing** 把它乘以引脚的值 |
| **Scale Space**（缩放空间） | Component Space | **Scale** 引脚的坐标系 |

先应用缩放，再旋转，最后平移。这些设置都不能做成引脚。

::: warning
- **Replace Existing** 会丢掉动画在这个通道上的值。要保留片段的动作、再加上你的，用 **Add to Existing**。
- 一个节点按先 X、再 Y、再 Z 的顺序转。一个既要点头又要转头的头，用一个节点来做的话，转向一边时会歪：用两个节点，先俯仰，再在上面叠偏航，内置玩家就是这样做的。
:::

**例子：用变量转动 `es_player` 的头**

1. 在 `my_anim` 里添加一个 **Vector**（向量）变量 `HeadTurn`。
2. 在运动动画和 **Output Pose** 之间添加 **Modify Bone**。**Bone to Modify**：`head`。
3. **Rotation Mode**：**Add to Existing**。**Rotation Space**：**Component Space**。
4. 把 `HeadTurn` 拖到图表上，连进 **Rotation**。
5. 在 **Preview Values**（预览值）里设置 `HeadTurn`：(0, −30, 0) 让头向右转 30°，(0, 30, 0) 向左，(−20, 0, 0) 让它低头往下看。

## 注视

转动一根骨骼，让它的某根轴指向一个点：跟着目标转的头、追踪目标的炮塔、眼睛。

| 引脚 | 类型 | 未连线时 | 是什么 |
| --- | --- | --- | --- |
| **Source** | 姿势 | | |
| **Look At Location**（注视位置） | 向量 | 1, 0, 0 | 要看的点：世界里的一个点；设了 **Look At Target**（注视目标）时，是那根骨骼自身空间里的一个偏移 |
| **Alpha** | 数字 | 1 | |
| **Pose**（输出） | 姿势 | | |

能做成引脚的：**Look At Clamp**、**Interpolation Time**（插值时间）、**Interpolation Trigger Threshold**（插值触发阈值）。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Bone to Modify** | 空 | 转动的骨骼。它的子骨骼会跟着动 |
| **Target**（目标） › **Look At Target** | 空 | 要看向的骨骼。设了它，引脚就是这根骨骼空间里的偏移；留空，引脚就是世界里的一个点 |
| **Look At Axis**（注视轴） › **Axis**（轴） | 0, 1, 0 | 骨骼上指向目标的那根轴。读取时会归一化；零向量会退回默认值 |
| **Look At Axis** › **In Local Space**（在局部空间） | 开 | 开：这根轴是骨骼自己的，跟着骨骼转。关：它是骨架空间里的一个固定方向 |
| **Use Look Up Axis**（使用向上轴） | 关 | 让注视保持在垂直于 **Look Up Axis**（向上轴）的平面里：头只转不歪 |
| **Look Up Axis** | 1, 0, 0（局部） | 注视要保持与之垂直的那根轴 |
| **Interpolation Type**（插值类型） | Linear | 转向新目标的变化曲线：**Linear**（线性）、**Cubic**（三次）、**Sinusoidal**（正弦）、**Ease In Out Exponent 2** 到 **5**（缓入缓出，指数 2 到 5） |
| **Look At Clamp** | 0 | 这根轴最多能偏离动画里的方向多少度。0 表示不限制。目标转得更远时，头只是朝那边看，而不会正对着它 |
| **Interpolation Time** | 0 | 注视从旧目标转到新目标所用的秒数。0 表示瞬间到位 |
| **Interpolation Trigger Threshold** | 0 | 目标要移动多远（格）才算新目标、开始一次转向。0 表示每次移动都跟上 |

::: warning
- 默认的轴 +Y 沿着骨骼方向。在头上，就是头顶对着目标。把轴设成脸朝的方向。
- 未连线的 **Look At Location** 是 (1, 0, 0)，也就是世界原点附近的一个点：在游戏里，头会转向那里。把这个引脚连上。
- **Interpolation Time** 大于 0 时，第一次转向是从骨架的原点开始的。
- 这次转动叠加在动画本身的转动上。把 Look At 放在所有移动脊柱的节点之后。
:::

**例子：`es_player` 看向一个点**

1. 添加一个 **Vector** 变量 `LookTarget`，默认 (0, 1.6, −2)。
2. 在运动动画（以及 Slot）之后添加 **Look At**。**Bone to Modify**：`head`。
3. **Look At Axis**：**Axis** 设为 (0, 0, −1)，**In Local Space** 关：也就是骨架空间里 `es_player` 面朝的方向。
4. **Look At Clamp** 70，**Interpolation Time** 0.2，**Interpolation Type** 选 **Sinusoidal**。
5. 把 `LookTarget` 连进 **Look At Location**。
6. 预览里身体站在原点，所以 (0, 1.6, −2) 是正前方两格、眼睛高度的位置。在 **Preview Values** 里改 `LookTarget`：(2, 1.6, −1) 在它右前方；(−1, 1.6, 2) 在它左后方，超出了钳制范围，所以头转到 70° 就停下。
7. 在游戏里，每次更新都从事件图表写入 `LookTarget`：世界里的一个位置。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/look-at.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/look-at.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/look-at.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/look-at.en.vtt" srclang="en" label="English">
</video>
<figcaption>这里的点是直接输入到 <b>Look At Location</b> 里的，没有从变量连线过来，<b>Interpolation Type</b> 也留在 <b>Linear</b>。红色圆环是钳制范围；黄线是头看向的地方。</figcaption>
</figure>

## 应用限制

让每根骨骼各自保持在一个角度范围里，从绑定姿势算起。把它放在可能把关节推得太远的控制节点（IK、Look At、Modify Bone）之后，让它们的结果保持在关节做得到的范围里。

| 引脚 | 类型 | 未连线时 | 是什么 |
| --- | --- | --- | --- |
| **Source** | 姿势 | | |
| **Alpha** | 数字 | 1 | |
| **Pose**（输出） | 姿势 | | |

**Limits**（限制）列表里每根骨骼一行；**+** 添加一行。

| 行设置 | 默认 | 作用 |
| --- | --- | --- |
| **Bone**（骨骼） | 空 | 要保持在范围里的骨骼 |
| **Limit Min**（限制最小值） | −180, −180, −180 | 它从绑定姿势往负方向最多能转多远，单位是度，先绕 X、再 Y、再 Z（和 Modify Bone 的旋转是同一种读法）。某根轴上填 −180，这根轴就不受限 |
| **Limit Max**（限制最大值） | 180, 180, 180 | 正方向上的同一设置。某根轴上两个都是 0，就把它固定在绑定姿势 |
| **Offset**（偏移） | 0, 0, 0 | 整体挪动范围，让限制可以围绕绑定姿势以外的某个位置 |

不管列表里怎么排，各行都按先父骨骼、后子骨骼的顺序应用，所以限制同一条骨骼链上的两根骨骼也没问题。骨架里没有的骨骼会被跳过；所有骨骼都找不到的节点什么都不做。

::: warning
**Offset** 只能在这里设，不能做成引脚：游戏运行时需要移动的范围，暂时还表达不了。
:::

**例子**：在上面的 [Look At](#注视) 之后添加 **Apply Limits**，加一行：**Bone** `head`，**Limit Min** (−40, −70, −10)，**Limit Max** (40, 70, 10)。头上下点头各最多 40°，左右转头各最多 70°，几乎不会歪。

## 观察骨骼

在图表中它所在的位置，从姿势里读出一根骨骼，并显示数值。它什么都不动：调其他控制节点时就靠它。

| 引脚 | 类型 | 是什么 |
| --- | --- | --- |
| **Source** | 姿势 | |
| **Pose**（输出） | 姿势 | 同一个姿势，原样不动 |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Bone to Observe**（要观察的骨骼） | 空 | 要读取的骨骼。节点标题会写出它的名字，所以放好几个也能分清 |
| **Skeletal Control**（骨骼控制） › **Display Space**（显示空间） | Component Space | 读数的坐标系：**Component Space**（骨架的空间，所有控制节点都在这里工作）、**Parent Bone Space**（骨骼自己的局部变换，也就是动画里打的关键帧）、**World Space**（再加上实体在世界里的位置）、**Bone Space**（骨骼相对于自身：除非打开 **Relative to Ref Pose**（相对于参考姿势），否则是单位变换） |
| **Skeletal Control** › **Relative to Ref Pose** | 关 | 改为显示与绑定姿势的差值。在 Parent Bone Space 里读起来最清楚 |
| **Observed**（观察值） › **Translation** | | 骨骼在显示空间里的位置 |
| **Observed** › **Rotation** | | 它转了多少，欧拉角（度），先绕 X、再 Y、再 Z |
| **Observed** › **Scale** | | 1, 1, 1，除非有东西缩放了它 |

读数跟着实时预览变。预览求值之前显示短横（`---`）。

::: tip 之前和之后
读数是图表中节点所在位置上的骨骼；预览里的三轴标记是最终姿势里的骨骼。把 Observe Bone 放在一个 IK 之前，两者的差别正好就是这个 IK 做的事。
:::

<figure style="max-width: 420px">
<img src="/assets/entitystudio/animation/observe-bone.webp" alt="在 Two Bone IK 之后、hand_r 上的一个 Observe Bone 被选中：Display Space 为 Component Space，Observed 几行是它读到的平移、旋转和缩放">
<figcaption><code>hand_r</code> 上的 <b>Observe Bone</b>，放在 IK 页 <a href="./ik.html#双骨骼-ik">Two Bone IK</a> 例子之后。</figcaption>
</figure>

## 下一步

- [IK](./ik.md)：Two Bone IK、Leg IK、FABRIK、CCDIK 和 Spline IK。
- [脚部与扭曲](./feet-and-warping.md)：Foot Placement、Stride Warping、Orientation Warping，以及腿部节点怎么一起用。
- [物理节点](./physics-nodes.md)和[控制绑定节点](./control-rig-node.md)：其他移动骨骼的节点。
