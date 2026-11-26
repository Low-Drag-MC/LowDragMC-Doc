# 快速开始

本页把 MineBox3D 加进一个模组，在服务端往世界里丢一个木箱，再在客户端把它画出来。

## 玩家

把 MineBox3D 的 jar 和用到它的模组一起放进 `mods` 文件夹。一个 jar 覆盖所有支持的平台：Windows x64、Linux x64 与 arm64、Apple 芯片与 Intel 的 macOS，不需要另外安装任何东西。

想确认世界里的物理能用，打开聊天栏运行客户端命令：

```text
/minebox3d spawn box 20
/minebox3d debug
/minebox3d clear
```

`spawn` 从你的视线方向把刚体扔进客户端自己的物理世界，`debug` 开关线框视图，`clear` 删除它们。这些刚体只存在于你的客户端。详见[调试](minecraft/debugging.md)。

## 添加依赖

MineBox3D 发布在 LowDragMC 的 Maven 仓库。

```groovy
repositories {
    maven { url = 'https://maven.firstdark.dev/snapshots' }
}

dependencies {
    implementation "com.lowdragmc.minebox3d:minebox3d-1.21.1:0.4.0"
}
```

在 `neoforge.mods.toml` 里声明依赖，这样缺了它时游戏直接拒绝启动，而不是之后才出错：

```toml
[[dependencies.yourmod]]
modId = "minebox3d"
type = "required"
versionRange = "[0.4.0,)"
ordering = "NONE"
side = "BOTH"
```

如果想把 MineBox3D 打进自己的 jar，用 NeoForge 的 Jar-in-Jar：

```groovy
dependencies {
    jarJar(implementation("com.lowdragmc.minebox3d:minebox3d-1.21.1")) {
        version {
            strictly '[0.4.0,)'
            prefer '0.4.0'
        }
    }
}
```

::: warning 两端都需要
服务端通过 MineBox3D 自己的网络通道把同步刚体发给客户端。没装 MineBox3D 的客户端仍能连接，但看不到同步刚体。客户端的 MineBox3D 若使用不同版本的通道，连接时会被拒绝，所以服务端和客户端请使用同一个 MineBox3D 版本。
:::

## 第一个刚体

刚体放在 level 的 `LevelPhysics` 里，每个 level 在每一端各有一个。服务端在每个 level tick 末尾推进它：三步，每步 1/60 秒，每步 4 个子步。动态刚体会自动把周围的方块带进模拟。

```java
import com.lowdragmc.minebox3d.mc.LevelBodies;
import com.lowdragmc.minebox3d.mc.LevelPhysics;
import com.lowdragmc.minebox3d.physics.Body;
import com.lowdragmc.minebox3d.physics.BodyDef;
import com.lowdragmc.minebox3d.physics.BodyType;
import com.lowdragmc.minebox3d.physics.Geometry;
import com.lowdragmc.minebox3d.physics.ShapeDef;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.phys.Vec3;

public final class Crates {
    /** 在 at 处丢下一个木箱；在服务端线程上调用。 */
    public static Body drop(ServerLevel level, Vec3 at) {
        LevelPhysics physics = LevelPhysics.of(level);
        if (physics == null) {
            return null; // 这个平台上没有原生库
        }
        Body crate = physics.createBody(new BodyDef()
                .type(BodyType.DYNAMIC)
                .position(at.x, at.y, at.z));
        crate.createShape(new ShapeDef().density(400).friction(0.6f), Geometry.Box.of(0.4f, 0.4f, 0.4f));
        LevelBodies.setSynced(crate, true); // 发给附近的客户端
        return crate;
    }
}
```

单位和 Minecraft 一致：一格是一米，质量是千克，时间是秒。`Geometry.Box.of` 接收的是半边长，所以这个木箱宽 0.8 格。重力是 `(0, -32, 0)`，也就是原版实体下落的加速度。

刚体一直存在，直到你调用 `crate.destroy()` 或它所在的 level 卸载。

::: warning 线程
`LevelPhysics.of` 以及对其中刚体的所有调用都属于 level 的线程：`ServerLevel` 是服务端线程，客户端的 level 是渲染线程。在别的线程调用会抛出 `WrongThreadException`。见[多线程](physics/threading.md)。
:::

## 把它画出来

MineBox3D 不绘制刚体，木箱长什么样由你的模组决定。同步刚体在客户端以**副本**（replica）的形式出现：它是客户端 level `LevelPhysics` 里的一个运动学刚体，每 tick 被移到服务端告诉它的位置。用 `renderPosition` 和 `renderRotation` 在 tick 之间绘制它：

```java
import com.lowdragmc.minebox3d.mc.LevelPhysics;
import com.lowdragmc.minebox3d.mc.sync.SyncedBodies;
import com.lowdragmc.minebox3d.physics.Body;
import net.minecraft.client.Minecraft;
import net.neoforged.neoforge.client.event.RenderLevelStageEvent;
import org.joml.Quaternionf;
import org.joml.Vector3d;

static void onRenderLevel(RenderLevelStageEvent event) {
    Minecraft minecraft = Minecraft.getInstance();
    if (event.getStage() != RenderLevelStageEvent.Stage.AFTER_ENTITIES || minecraft.level == null) {
        return;
    }
    LevelPhysics physics = LevelPhysics.existing(minecraft.level);
    if (physics == null) {
        return;
    }
    float partial = event.getPartialTick().getGameTimeDeltaPartialTick(false);
    var camera = event.getCamera().getPosition();
    var pose = event.getPoseStack();
    Vector3d position = new Vector3d();
    Quaternionf rotation = new Quaternionf();
    for (Body body : physics.world().bodies()) {
        if (!SyncedBodies.isReplica(body)) {
            continue;
        }
        body.renderPosition(partial, position);
        body.renderRotation(partial, rotation);
        pose.pushPose();
        pose.translate(position.x - camera.x, position.y - camera.y, position.z - camera.z);
        pose.mulPose(rotation);
        // 在这里画木箱：方块模型、实体模型、网格……
        pose.popPose();
    }
}
```

只在客户端用 `NeoForge.EVENT_BUS.addListener(...)` 注册它。副本的形状就是服务端刚体的形状，所以渲染器可以通过 `body.shapes()` 知道自己在画什么。模组通常会维护一张以 `SyncedBodies.networkId(body)` 为键、记录外观的表。

## 原生库缺失时

在没有原生库的平台上，或原生库加载失败时，`LevelPhysics.of` 返回 `null`，MineBox3D 不做任何别的事。使用它的代码应当在没有物理的情况下继续运行。`NativeLibrary.failure()` 说明加载失败的原因，启动日志里也会有一行记录。

## 下一步

- [物理 API](physics/index.md)：刚体、形状和关节能做的一切。
- [地形](minecraft/terrain.md)：方块怎样变成碰撞；[实体](minecraft/entities.md)：实体和刚体怎样相遇。
- [同步](minecraft/sync.md)：客户端能看到服务端刚体的哪些东西。
