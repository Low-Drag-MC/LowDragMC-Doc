# 加载与预加载

资产在第一次被用到时加载，之后一直留着。一个大预制体第一次生成时，游戏可能会因为加载卡一下；预加载把这部分工作提前做掉。

| 什么时候 | ES 加载 |
| --- | --- |
| 预制体第一次生成或被穿上 | 它显示出来需要的东西 |
| 紧接着 | 它之后才用到的东西（还没出过的招式的片段、特效……），在后台加载 |
| 你运行 `/es preload` | 它用到的一切，在任何东西生成之前 |

## 命令

<figure>
<img src="/assets/entitystudio/assets/preload-chat.webp" alt="运行 /es preload es:my_first_entity 之后的聊天栏">
</figure>

| 命令 | 作用 |
| --- | --- |
| `/es preload <prefab>` | 加载这个预制体和它用到的一切，并报告花了多久 |
| `/es preload unload <prefab>` | 放掉一个预加载的预制体 |
| `/es preload` | 哪些已经预加载、哪些还在等 |
| `/es reload` | 你改了预制体之后，按存档文件重新构建世界里的每个预制体 |

脚本也能做同样的事：**Preload Prefab**、**Is Prefab Preloaded** 和 **Unload Prefab**。

## 配置

**Preload On Spawn**（`preload.preloadOnSpawn`，默认开）就是第一次生成之后的后台加载，客户端和服务端配置里都有。关掉它，就只在需要的时候加载需要的东西。
