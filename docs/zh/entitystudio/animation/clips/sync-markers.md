# 同步标记

**同步标记**是片段里一个命名的时刻，比如左脚着地的那一刻。播放头经过它时什么也不会发生：它是别的片段用来对齐的路标，这样走路和小跑混合在一起时，即使它们的步子落在各自循环的不同位置，也能同时落脚。这一页讲怎么在片段上加标记，以及标记在同步组里做什么；同步组本身在动画图表的播放器上设置，见[播放片段与混合空间](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md)。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/clip-sync-markers.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/clip-sync-markers.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/clip-sync-markers.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/clip-sync-markers.en.vtt" srclang="en" label="English">
</video>
<figcaption>在 <code>walk_forward</code> 里，右脚在第 6 帧着地，左脚在第 18 帧；在 <code>trot_forward</code> 里，左脚在第 1 帧着地，右脚在第 14 帧。两个片段里是同样的两个名字，在不同的帧上。</figcaption>
</figure>

| | 同步标记 | 通知 |
| --- | --- | --- |
| 有 | 名字和时间 | 类型、设置、时间，也许还有长度 |
| 播放头经过时 | 什么也不发生 | 触发 |
| 用来 | 同一个同步组里的别的片段 | 声音、特效、事件 |
| 行 | **Sync Markers**（同步标记），每个片段一行 | **Notifies**（通知），轨道想要几条就几条 |

两样都要，既要脚步声又要脚步路标？两样都放，放在同一帧上。

## 为什么要标记

没有标记时，同步组里的跟随者只跟上主导者的节奏：每一帧，它在自己的循环里前进的比例和主导者在它的循环里前进的比例一样，从它开始的地方算起（见[跟随者怎么跟随](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#跟随者怎么跟随)）。一起开始的两个播放器，会一直停在各自循环的相同比例处，两个循环形状一样时这就够了。但对迈到一半才加入的播放器，或者形状不同的循环，这就不够了：小跑每一步脚着地的时间比走路短，所以它的着地点落在循环里别的位置。

| 片段 | 右脚着地 | 左脚着地 |
| --- | --- | --- |
| `walk_forward` | 第 6 帧 | 第 18 帧 |
| `trot_forward` | 第 14 帧 | 第 1 帧 |

`es_player` 的移动片段都从步伐的同一个点开始循环（左脚支撑的中间），所以一起开始时，光靠节奏就能让步伐保持一致；但它们的着地点仍然相差超过四分之一个循环。有了标记，同步组说的是「从 `LeftFoot` 到 `RightFoot` 走了 40%」，每个片段在自己这两个同名标记之间找到那个点：不管两个循环的时间分配差多少、跟随者从哪里加入，标出来的时刻都能对上。

<!-- check: touchdown frames measured from es_player.glb's soles (a corner within 0.5 px of the floor): walk_forward right lands at frame 6, left at 18 (matches); trot_forward left at about frame 0, right at about 13, one frame earlier than the table and the video. Also look in the editor whether walk/trot by marker (touchdowns together) looks better than by pace (stance middles together, as the clips are made) before recommending markers for these two clips -->


## 添加和编辑标记

标记要加在可编辑的片段上：随模型导入的片段是只读的，所以先 **Create Editable Copy**（创建可编辑副本），见[只读片段和副本](./index.md#只读片段和副本)。

| 要 | 做法 |
| --- | --- |
| 在播放头处加一个标记 | **Sync Markers** 组上的 **+** |
| 在别的地方加一个 | 在轨道的那个位置双击，或右键轨道 → **Add sync marker at …**（在 … 处添加同步标记；时间就是你点的地方） |
| 给它起名 | 选中它：**Name**（名称）和 **Time**（时间）在 **Inspector**（检视面板）里。新标记叫 `Marker` |
| 移动它 | 拖动，或输入它的 **Time**。**Snap to Frames**（吸附到帧）开着时吸附到帧；按住 **Ctrl** 不吸附 |
| 选中多个 | 在轨道上拖出方框。**Shift** 或 **Ctrl** + 点击加选或减选一个 |
| 在轨道上看它的名字 | 按住 **Ctrl**，或鼠标悬停：提示会给出名字和时间 |
| 删除它 | **Delete**，或右键它 → **Delete Selection**（删除所选） |
| 复制到别的片段 | **Ctrl+C**，然后在别的片段里 **Ctrl+V**：它们落在那个片段的播放头处，间距和名字不变 |
| 撤销 | **Ctrl+Z**：每次添加、移动、改名、粘贴或删除是一步 |

标记画成蓝色。标记不能粘贴到通知轨道里，通知也不能粘贴到标记轨道里。**Name** 清空后会变回 `Marker`：每个标记都有名字。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/sync-marker-editing.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/sync-marker-editing.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/sync-marker-editing.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/sync-marker-editing.en.vtt" srclang="en" label="English">
</video>
<figcaption>在第 6 帧按 <b>+</b> 做出 <code>RightFoot</code>，在第 18 帧双击做出 <code>LeftFoot</code>；悬停在标记上会显示它的名字和时间；往后拖了一帧，用 <b>Ctrl+Z</b> 撤回。</figcaption>
</figure>

::: warning 拖过结尾的标记会让片段变长
片段的长度会变长，够着时间轴上的任何东西，标记也算在内。见[时长](./index.md#时长)。
:::

## 同步组怎么用它们

哪个播放器主导 **Sync Group**（同步组），跟随者怎么跟上它的节奏，见[主导者和跟随者](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#主导者和跟随者)。标记在每一帧额外做的事：

```mermaid
flowchart LR
    L["主导者的播放头"] --> P["在两个标记之间"]
    P --> F["跟随者找到自己的那一对"]
    F --> T["跟随者的时间"]
```

1. 主导者算出自己在哪：上一个经过的标记、下一个标记，以及在两者之间走了多远，比如 `LeftFoot` → `RightFoot`，40%。
2. 每个跟随者在自己的片段里找一个第一个名字的标记、后面跟着一个第二个名字的标记，然后把自己放在两者之间 40% 的位置。
3. 找不到的跟随者只是从它现在的位置跟上主导者的节奏：不会被挪到主导者的比例上。

| 主导者的片段 | 跟随者按什么对齐 |
| --- | --- |
| 有同步标记 | 标记，如上 |
| 没有，或主导者是混合空间 | 什么都不按：只跟上主导者的节奏 |

| 一个跟随者 | |
| --- | --- |
| 有主导者上一个名字的标记，后面跟着它下一个名字的标记 | 按标记跟随 |
| 缺其中一个名字，或者（在不循环的片段上）只有顺序反过来的 | 只跟上主导者的节奏 |
| 这一对出现不止一次（每个循环两步，都是 `LeftFoot` → `RightFoot`） | 取离它当前位置最近的那一对 |
| 要往回退才能到它的位置 | 停在原地等主导者追上来，而不是把它的通知和位移再播一遍 |

### 循环和两端

| 片段 | 第一个标记之前、最后一个标记之后 |
| --- | --- |
| 循环 | 这一段会绕回去：最后一个标记之后，下一个是下一轮的第一个标记。整个循环都覆盖到 |
| 不循环 | 片段的开头和结尾当作边界。跟随者对不上这些边界，所以在那里只跟上主导者的节奏 |

跟随者的那一对跨过它自己的循环点时，也一样处理：「下一个」标记可以是它下一轮的第一个标记。

### 哪里不用标记

| 情况 | 原因 |
| --- | --- |
| 同一个混合空间的样本之间 | 混合空间按比例让自己的样本保持一致。见[样本之间的同步](../blend-spaces/index.md#样本之间的同步) |
| 混合空间主导同步组 | 它同时播放好几个片段，没有一套能共享的标记 |
| 片段编辑器的预览 | 只播一个片段，没有东西可以对齐。在动画蓝图的预览里看效果 |
| 不在任何同步组里的片段 | 标记单独不起作用 |

## 标记的规矩

::: tip 名字必须完全一致
`LeftFoot` 和 `left_foot` 是不同的标记。跟随者找的是和主导者一模一样的名字，大小写也算。
:::

| 规矩 | 因为 |
| --- | --- |
| 一套片段（走路、小跑、奔跑，以及它们的八方向版本）都用同样的名字 | 跟随者没有主导者的名字时，就退回到只跟节奏 |
| 在每个片段里，都放在步子的同一个时刻 | 标记表示的是「这是同一时刻」：脚着地的那一刻，而不是帧号 |
| 每个片段里每只脚都放一个标记 | 循环片段有一个就能按圈锁住（从那个标记转一圈再回到它）；每只脚一个就能锁住每一步。更多的（脚尖离地、两腿交错）能把脚锁得更紧 |
| 名字超过两个时，在每个片段里保持同样的顺序 | 跟随者按那个顺序找主导者的两个名字。循环片段上只有两个名字时，顺序无所谓：这一对会绕着循环转回来 |
| 不循环的片段，第一步和最后一步也要标 | 在第一个标记之前、最后一个标记之后，跟随者只能跟上主导者的节奏 |

## 例子：走路和小跑步调一致

1. 给 `walk_forward` 和 `trot_forward` 各做一个可编辑副本。
2. 在走路副本里，第 6 帧加 `RightFoot`，第 18 帧加 `LeftFoot`。**Save**（保存）。
3. 在小跑副本里，第 1 帧加 `LeftFoot`，第 14 帧加 `RightFoot`。**Save**。
4. 在 `my_anim` 里，把两个副本的 Sequence Player 都放到一个 **Blend**（混合）下面，给两者同一个 **Sync Group**：`Feet`。这个例子图表那一边的内容（哪个 alpha 下哪个播放器主导）见[例子：走路和小跑步调一致](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#例子：行走和小跑同步)。

不管哪个主导，另一个都按标记跟随它：着地点落在一起。

::: info 同步组里的通知
默认只有主导者的通知会触发，所以两个片段上都有的脚步声每一步只播一次；见[同步组里的通知](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#同步组里的通知)。
:::

## 常见问题

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| 混合时脚仍然打滑 | 一个片段缺另一个片段有的名字，或者名字大小写不同 | 组里每个片段都用完全相同的名字 |
| 标记好像没用 | 播放器不在同一个同步组里，或者主导的是混合空间 | 给播放器同一个 **Sync Group**；混合空间主导时不用标记 |
| 跟随者卡顿一下 | 它跑到了主导者标记点的前面，在等它 | 检查两个片段里的标记是否在步子的同一时刻 |
| 片段变长了 | 有标记被拖过了结尾 | 把它拖回白线以内 |
