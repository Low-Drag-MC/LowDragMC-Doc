# 脚本、抖动与镜头切换

游戏运行时，脚本可以读取和修改 Camera（摄像机）和 Spring Arm（弹簧臂）的每一行：冲刺时把视野放宽，瞄准时把臂拉近，切换到另一个摄像机。镜头抖动、淡入淡出和带混合的镜头切换属于序列。这些 Java 全都能做到。这一页讲这些节点、它们必须在哪里运行、哪些只有序列能做，以及 Java API。

## 摄像机和弹簧臂节点

<figure>
<img src="/assets/entitystudio/movement/camera-script-nodes.webp" alt="脚本的 Add Node 列表，Camera 文件夹展开：从 Get Perspective 到 Set Hurt Tilt 的 Get 和 Set 条目，然后是 Get Target Arm Length 到 Set Lag Max Distance；两对 Follow View Rotation 标出了各自的组件">
<figcaption>Add Node → <b>Camera</b>：每一行都有一个 <b>Get</b> 和一个 <b>Set</b>，先是 Camera 的，再是 Spring Arm 的。</figcaption>
</figure>

每一行都有一个 **Get**（获取）节点和一个 **Set**（设置）节点，在节点菜单的 **Camera**（摄像机）下：**Set Field Of View**（设置视场角）、**Get Target Arm Length**（获取目标臂长度），依此类推。

| 引脚 | |
| --- | --- |
| **Target**（目标） | Camera 或 Spring Arm 组件，或者一个对象：取它自身或它下面第一个这类组件。未连线：用脚本自己的对象，取法相同 |
| 值 | Set：新的值，用和检视面板里那一行相同的编辑控件。Get：现在的值 |

::: warning 两个摄像机，一个未连线的 Target
未连线时，Target 是脚本的对象自身或它下面、按层级顺序的第一个 Camera。在脚本放在根对象上的 `my_character` 里，那是头下面的 `fp_camera`，不是 `follow_camera`：对象树里 `es_player` 排在前面。用 **Find Object**（查找对象）配上摄像机对象的名字来连 Target。
:::

节点按检视面板里那一行的名字命名：**Get Film Width**（获取底片宽度）、**Set Minecraft's Hands**（设置 Minecraft 的手）。两个组件都有 **Follow View Rotation**（跟随视图旋转），所以它的条目会标出各自的组件：**Set Follow View Rotation (Camera Component)**（设置跟随视图旋转（摄像机组件））、**Set Follow View Rotation (Spring Arm Component)**（设置跟随视图旋转（弹簧臂组件））。

| 组件 | 有节点的行 |
| --- | --- |
| Camera | Perspective、Anchor、Field Of View、Focal Length、Film Width、Film Height、Constrain Aspect Ratio、Aperture、Focus Distance、First Person Field Of View、Minecraft's Hands、Roll、Pitch Min、Pitch Max、Follow View Rotation、Hurt Tilt |
| Spring Arm | Target Arm Length、Socket Offset、Target Offset、Do Collision Test、Follow View Rotation、Inherit Yaw、Inherit Pitch、Inherit Roll、Rotation Lag、Position Lag、Lag Max Distance |

修改在下一帧一次性生效：旧值和新值之间没有缓动。

## 在哪里改

修改作用在脚本所运行的那一份预制体副本上，摄像机的任何东西都不会发到别处。只有玩家自己的游戏会画他们的视角，所以修改必须在那里运行。

| 脚本从哪里运行 | 能不能改变玩家看到的 |
| --- | --- |
| **Input Action**（输入动作）入口 | 能：它在操控这个身体的玩家的游戏里运行 |
| **Client RPC**（客户端 RPC，服务端用 **Call Client RPC**（调用客户端 RPC）调用它） | 能：它在这个身体的玩家的游戏里运行 |
| **Multicast RPC**（多播 RPC） | 能，而且在其他每个看得到这个身体的游戏里也会运行，各自改自己的副本 |
| **Begin Play**（开始运行）、**Tick**（每 tick） | 能：它们在服务端和每个游戏里都运行，各自在自己的副本上 |
| **Server RPC**（服务端 RPC），以及任何响应命中或服务端事件的东西 | 不能：只有服务端的副本被改了，而服务端什么都不画 |

<!-- check: link the scripting chapter's RPC page (Server RPC, Client RPC, Multicast RPC) once it exists -->

## 例子：冲刺时视野变宽

[冲刺](../moves/motion-warping.md#例子：冲刺)从 `my_dash` 动作的入口开始，在玩家自己的游戏里。往同一个入口里加上：

| 节点 | 引脚 |
| --- | --- |
| **Input Action** `my_dash` | 从 **Started**（已开始）出 |
| **Find Object** | **Path**（路径）`follow_camera` |
| **Set Field Of View** | **Target** ← Find Object 的结果，**Field Of View** 90 |
| **Delay**（延迟） | **Duration**（持续时间）0.2 |
| **Set Field Of View** | **Target** ← 同一个 Find Object，**Field Of View** 0 |

视角跳到 90°，持续五分之一秒，然后回到玩家自己的。为 90 时，Minecraft 自己疾跑时的变宽被取代，而不是叠加上去。

<!-- check: verify in game that a Delay inside an Input Action entry resumes and resets the field of view -->

## 更多用法

| 你想要 | 做法 |
| --- | --- |
| 按住某个键时放大 | 一个带 **Down**（持续按下）触发器的动作：**Started** → **Set Field Of View** 30；**Completed**（已完成）和 **Canceled**（已取消）→ **Set Field Of View** 0 |
| 瞄准时把臂拉近 | 开始瞄准时 **Set Target Arm Length**（设置目标臂长度）1.5，结束时改回 3 |
| 换肩 | **Set Socket Offset**（设置插槽偏移）X 设为 −0.6，再改回 0.6 |
| 受击时让视角倾斜 | 命中发生在服务端：**Call Client RPC**，在那个 **Client RPC** 里 **Set Roll**（设置翻滚）8 → **Delay** 0.15 → **Set Roll** 0 |
| 切换到另一个摄像机 | 对负责的那个 Camera 用 **Set Enabled**（设置启用）关掉：排在后面的下一个立刻接手，是硬切。再打开就切回来 |
| 暂时把摄像机锁在身体后面 | 对臂用 **Set Follow View Rotation** 关掉（这时它沿 `camera_boom` 的 −Z 指，跟着身体转），之后再打开 |

## 只有序列能做的

| | 序列 | 脚本 |
| --- | --- | --- |
| 切到另一个摄像机，带混入混出 | **Camera Cuts**（镜头切换） | 不能：切换摄像机总是硬切 |
| 让摄像机抖动，和动作对上时间 | **Camera Shakes**（镜头抖动） | 没有节点 |
| 让屏幕淡成某种颜色 | **Fade**（淡入淡出） | 没有节点 |
| 某个镜头拿着视角时隐藏 HUD | 镜头切换上的 **Hide HUD**（隐藏 HUD） | 没有节点 |
| 叠在画面上的后处理效果 | **Post Effect**（后处理效果） | 没有节点 |

脚本可以播放序列，所以抖动或切换镜头仍然可以从脚本里开始。见序列章。<!-- link: Sequences chapter, when it exists -->

`/es shake` 在你自己的视角上播放内置的冲击抖动；`/es shake 2.5` 以两倍半的强度播放。和所有 `/es` 命令一样，它需要管理员权限。

## Java

### 负责的摄像机

两个组件都是普通字段，每帧都会读取：设了一个，下一帧就会显示出来。只在玩家的游戏里。

```java
import com.lowdragmc.entitystudio.client.camera.ESCameraDriver;
import com.lowdragmc.entitystudio.runtime.camera.CameraComponent;
import com.lowdragmc.entitystudio.runtime.camera.SpringArmComponent;

// 客户端：这个玩家正在透过的那个东西上，按他们的人称视角负责的摄像机
Entity body = Minecraft.getInstance().getCameraEntity();
CameraComponent camera = CameraComponent.inCharge(body, ESCameraDriver.perspective());
if (camera != null) {
    camera.fov = 90f; // 设为 0 就还给玩家自己的
    SpringArmComponent arm = camera.arm();
    if (arm != null) {
        arm.targetArmLength = 1.5f;
    }
}
```

| 成员 | |
| --- | --- |
| `CameraComponent.inCharge(Entity body, ViewPerspective perspective)` | 在那个人称视角下透过 `body` 看时用的摄像机，按[用哪个摄像机](./index.md#用哪个摄像机)的规则；没有时为 `null` |
| `ESCameraDriver.perspective()` | 这个游戏当前的人称视角：**F5** 的那个 |
| `ESCameraDriver.placedCamera()`、`placedArm()` | 上一帧摆放时用的摄像机和臂，或 `null` |
| `CameraComponent.arm()` | 镜头挂着的 Spring Arm，或 `null` |
| Camera 的字段 | `perspective`、`anchor`、`fov`、`focalLength`、`sensorWidth`、`sensorHeight`、`constrainAspectRatio`、`aperture`、`focusDistance`、`firstPersonFov`、`vanillaHands`、`roll`、`pitchMin`、`pitchMax`、`followViewRotation`、`hurtTilt` |
| Spring Arm 的字段 | `targetArmLength`、`socketOffset`、`targetOffset`（`Vector3f`）、`doCollisionTest`、`followViewRotation`、`inheritYaw`、`inheritPitch`、`inheritRoll`、`rotationLagSpeed`、`positionLagSpeed`、`lagMaxDistance` |

### 透过另一个身体看

```java
ESCameraDriver.viewThrough(securityCamera); // 客户端：透过那个实体看
// ...
ESCameraDriver.restoreView();               // 回到玩家自己的眼睛
```

`viewThrough(@Nullable Entity entity)` 立刻把视角交给 `entity`：没有混合。由它穿着的预制体决定视角，包括它的 Camera 和 Spring Arm；没有的话，就是 Minecraft 从它眼睛看出去的视角。准星和点击打中的东西跟着视角走。`null`（或 `restoreView()`）回到玩家。

### 抖动

```java
import com.lowdragmc.entitystudio.runtime.camera.CameraShake;
import com.lowdragmc.entitystudio.runtime.camera.CameraShakes;

// 服务端：重重落地时，12 格以内的人都会抖，4 格以内是全强度
CameraShake thud = CameraShake.builder()
        .duration(0.6f)
        .blend(0.02f, 0.4f)
        .frequency(18f)
        .position(0f, 0.08f, 0f)
        .rotation(2.5f, 0.5f, 1f)
        .build();
CameraShakes.playAt(serverLevel, landedAt, thud, 4f, 12f, 1f);
```

| 构建方法 | 默认 | |
| --- | --- | --- |
| `duration(float seconds)` | 0.5 | 持续多久。没有长度的抖动不会播放 |
| `blend(float in, float out)` | 0.05, 0.2 | 升到全强度用几秒，以及结尾消退用几秒 |
| `frequency(float perSecond)` | 20 | 抖得多快 |
| `pattern(CameraShake.Pattern)` | `NOISE` | `NOISE`：平滑，每次都不一样，像隆隆声。`WAVE`：均匀的摆动，像引擎 |
| `position(float right, float up, float forward)` | 0 | 沿视角自身的轴移动多远，单位是格 |
| `rotation(float pitch, float yaw, float roll)` | 0 | 转动多少，单位是度 |
| `fov(float degrees)` | 0 | 视场角张开和收拢多少 |

`CameraShake.IMPACT` 是 `/es shake` 播放的内置冲击（0.45 秒）。

| 播放方式 | |
| --- | --- |
| `CameraShakes.play(ServerPlayer player, CameraShake shake, float scale)` | 从服务端，在一个玩家的视角上。`scale` 为 0 或更小时什么都不发 |
| `CameraShakes.playAt(ServerLevel level, Vec3 at, CameraShake shake, float innerRadius, float outerRadius, float scale)` | 从服务端，在 `at` 附近每个玩家的视角上：`innerRadius` 以内是全强度，到 `outerRadius` 逐渐减弱到没有 |
| `ViewOverlays.shake(CameraShake shake, float scale)` | 直接在玩家自己的游戏里 |

抖动叠加在玩家透过去看的任何东西上，不管是预制体的摄像机还是 Minecraft 的，并按游戏的 tick 运行：游戏暂停时它也停住。

### 在视角上再叠加偏移

`ViewOverlays.add(Overlay)` 在摄像机摆放好视角之后，每帧把你自己的偏移叠加上去；`remove(Overlay)` 把它去掉。叠加层结束时返回 `false`，然后就被丢掉。

```java
import com.lowdragmc.entitystudio.client.camera.ViewOverlays;

// 客户端：后坐力，视角往上一顶，在四分之一秒内缓回来
long start = Util.getMillis();
ViewOverlays.add((partialTicks, dest) -> {
    float t = (Util.getMillis() - start) / 1000f;
    if (t > 0.25f) {
        return false;
    }
    dest.turn(0f, -3f * (1f - t / 0.25f), 0f); // 俯仰为负是向上
    return true;
});
```

| `ViewOffset` | |
| --- | --- |
| `move(float right, float up, float forward)` | 格，沿视角自身的轴 |
| `turn(float yaw, float pitch, float roll)` | 度：偏航向右，俯仰向下，翻滚向右倾 |
| `fov` | 加到视场角上的度数 |
| `fovTowards(float target, float weight)` | 让视场角按 `weight`（0 到 1）朝 `target` 移动：用来让缩放有缓动。有好几个叠加层时，权重最高的生效 |

### 屏幕

```java
import com.lowdragmc.entitystudio.client.camera.ViewScreen;

// 客户端：淡到黑屏并隐藏 HUD，之后两样都还回去
ViewScreen.fade(this, 1f, 0x000000);
ViewScreen.hideHud(this, true);
// ...
ViewScreen.release(this);
```

| 成员 | |
| --- | --- |
| `fade(Object by, float amount, int color)` | 用 `color`（`0xRRGGBB`）按 `amount`（0 到 1）盖住屏幕，直到 `by` 改变或释放它。`amount` 为 0 时去掉。也会盖在 HUD 上；有好几个时会一层层叠着画 |
| `hideHud(Object by, boolean hidden)` | 只要还有人要求隐藏，就隐藏 HUD，包括其他模组的层 |
| `release(Object by)` | 还回 `by` 要求过的一切 |

`ESCameraDriver`、`ViewOverlays` 和 `ViewScreen` 是客户端类：只在客户端代码里调用。`CameraShakes` 在服务端调用。
