# 性能

MineBox3D 的开销主要是 Box3D 本身：一次 step 在原生代码里完成，Java 这边只多几个百分点。本页测量 level 里的典型工作：许多刚体同时运动、地形改动和查询。

| 场景 | 开销 |
|---|---|
| 2,000 个刚体翻滚着落到地形上 | 单线程每 tick **6.0 ms**，占 50 ms tick 的 12% |
| 一次方块改动 | **0.8 µs** |
| 一次最近命中射线检测 | **0.83 µs** |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/minebox3d/videos/scale.webp" style="width: 100%">
<source src="/assets/minebox3d/videos/scale.mp4" type="video/mp4">
<track kind="captions" src="/assets/minebox3d/videos/scale.zh.vtt" srclang="zh" label="中文" default>
</video>
<figcaption>在服务端把 2,000 个刚体倒进一个 18×18 的围场，角落显示服务端每 tick 的物理耗时。这堆刚体比下面的基准测试更密，每个刚体接触的邻居更多：全部落下后每 tick 13–17 ms。</figcaption>
</figure>

## 每 tick 的刚体数

方块、球和胶囊各占三分之一，分层落到一片 96×96 格、带 Slab 和 Stairs 的起伏地形上。它们下落、撞地、滚下坡、堆起来。每个 tick 按 level 的默认设置运行：三步，每步 1/60 秒，每步 4 个子步。耗时是 Java 测得的整个 tick 的墙钟时间，取 15 秒游戏时间的平均，包括落地和静止的过程。

<figure>
<img class="only-light" src="/assets/minebox3d/bench/tick-time-light.svg" alt="每个 Minecraft tick 的耗时随动态刚体数量的变化，分别为一、二、四个线程">
<img class="only-dark" src="/assets/minebox3d/bench/tick-time-dark.svg" alt="每个 Minecraft tick 的耗时随动态刚体数量的变化，分别为一、二、四个线程">
<figcaption>每 tick 平均耗时。开销增长得比刚体数量稍快，因为堆得越大，每个刚体的接触越多。</figcaption>
</figure>

| 刚体数 | 1 线程 | 2 线程 | 4 线程 | 8 线程 | 醒着的（平均） |
|---:|---:|---:|---:|---:|---:|
| 500 | 1.3 / 3.7 | 0.8 / 2.0 | 0.6 / 1.3 | 1.0 / 1.9 | 347 |
| 1,000 | 2.9 / 7.8 | 1.7 / 4.2 | 1.2 / 2.6 | 1.5 / 2.7 | 742 |
| 2,000 | 6.0 / 15.2 | 3.4 / 8.3 | 2.2 / 4.8 | 2.6 / 5.2 | 1,421 |
| 4,000 | 16.2 / 33.6 | 8.6 / 17.1 | 4.8 / 9.3 | 5.4 / 8.9 | 3,349 |
| 8,000 | 42.9 / 86.3 | 22.4 / 38.2 | 17.6 / 26.5 | 17.1 / 25.9 | 7,761 |

每格是每 tick 耗时的平均值 / p95，单位毫秒。p95 是最慢的那 5% 的 tick：撞击的瞬间，每个刚体都碰到了新东西。

对模组来说：

- **level 自己的物理跑在 level 的线程上**，也就是第一列。一个 tick 里放得下几千个运动的刚体；静止的刚体会休眠，几乎不占开销。
- **工作线程用于大型私有世界。** `WorldDef.workerCount` 给一个世界配上 Box3D 自己的线程（见[多线程](physics/threading.md)）；`LevelPhysics.create(level, def)` 可以接收这样的 `WorldDef`。在这个规模下超过四个线程就没什么收益了，小世界反而会因为线程交接变慢。
- **绑定层很便宜。** 单线程时 Box3D 自身的 step 占整个 tick 的 93–97%；其余是读回移动过的刚体，用于插值和事件。

## 地形改动

地形是一种体素形状：一个 16×16×16 的区块段是一个碰撞体编号的网格，改一个方块就是改一个格子，什么都不用重建。作为对比，把同一个区块段重建成三角网格（每个外露的方块面一个四边形，不合并），交给 Box3D 的网格构建器。

<figure>
<img class="only-light" src="/assets/minebox3d/bench/terrain-edits-light.svg" alt="改一个方块、替换一个区块段、重建三角网格的开销，对数坐标">
<img class="only-dark" src="/assets/minebox3d/bench/terrain-edits-dark.svg" alt="改一个方块、替换一个区块段、重建三角网格的开销，对数坐标">
<figcaption>400 次的中位数，对数坐标。</figcaption>
</figure>

| 地形改动 | 中位数 | p95 |
|---|---:|---:|
| 改一个方块 | 0.8 µs | 3.1 µs |
| 替换一个 16×16×16 区块段 | 6.3 µs | 12.1 µs |
| 把它重建成三角网格（2,156 个三角形） | 596 µs | 919 µs |

一次改动几百个方块的爆炸，体素网格这部分只要零点几毫秒；把新加载的区块段放进网格只要几微秒，大头是从区块里读出这些方块。三角网格地形还得处理区块段之间的接缝，体素形状没有这个问题。

## 查询与调用

| 操作 | 开销 |
|---|---|
| 最近命中射线检测，48 m 向下穿过上面有 2,000 个刚体的地形 | 0.83 µs |
| 对 1,000 个运动学刚体逐个调用 `setTargetTransform` | 71 µs（每个刚体 71 ns） |

每次调用原生代码只要几十纳秒，所以不必为了速度批量调用。`BodyBatch` 的用途是用一个经过校验的数组驱动许多运动学刚体，而不是省时间。

## 自己运行

基准测试在 MineBox3D 仓库里：

```text
./gradlew bench -PbenchCpu="<你的 CPU>"
python docs/bench/charts.py build/bench/results.json docs/bench
```

第一条命令写出 `build/bench/results.json`；第二条画出这些图表，并把表格写进 `results.md`。`-Pbench=quick` 运行一个简短版本。本页数据来自 AMD Ryzen 9 9900X（12 核 24 线程）、Windows 11、OpenJDK 21。

::: info 在真实的 level 里
level 的 tick 还要在运动的刚体周围流送地形、移动实体代理、构建同步数据包。这些开销取决于有多少刚体进入新的地面或靠近实体，而不是堆的大小。`LevelPhysics.lastTickMillis()` 在两端都给出整个 tick 的耗时，`/minebox3d stats` 显示客户端 level 的。
:::
