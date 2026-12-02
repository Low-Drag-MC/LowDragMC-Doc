# Java 中的标签、属性与效果

作者在 **Tags**（标签）、**Attribute Set**（属性集）、**Gameplay Effect**（Gameplay 效果）和 **Calculation**（计算）页里做的一切，都能用 Java 做，而且模组还能加上编辑器做不到的：用代码算出的数、用 Java 写的公式、挂到剑打中的任何东西上的效果。这一页列出模组用来声明标签、属性和效果，找到身体的技能系统，挂上效果、读取、拿掉，以及监听发生了什么的每个调用，并说明每个调用该在哪一端调。

这些部分是什么，见 [Gameplay 标签](../tags.md)、[属性与属性集](../attributes.md)和[效果](../effects/index.md)；这一页假定你已经了解它们。技能和提示见 [Java 中的技能与提示](./abilities.md)。下面的包都在 `com.lowdragmc.entitystudio` 之下。

## 在哪里运行

身体在服务端上的副本决定它的属性、它的效果以及这些效果给的标签。客户端收到的是结果。

| 什么 | 在哪里调用 |
| --- | --- |
| 声明标签，注册属性集、效果、公式和数值 | 通用初始化阶段，客户端和专用服务端上都要，在世界开始之前 |
| 挂上效果、拿掉效果、改等级或参数 | 服务端线程。客户端只在技能的预测里应用，见 [Java 中的技能与提示](./abilities.md) |
| 读取标签、属性和效果 | 任何副本，在它自己的游戏线程上。客户端读到的是发给它的内容 |
| 松散标签 | 任何副本：每份持有自己的 |
| 监听器 | 你在哪份副本上添加，就在哪份上；下面每个都说明在哪里收到通知 |

在客户端、技能之外调用时，`applyEffectToSelf` 返回 false，`applyEffect` 返回 -1：什么也没挂上，服务端也不会被告知。移除、等级和参数的调用在那里同样什么也不做。

## 注册

```java
public final class MyGameplay {
    public static final GameplayTag BLEEDING =
            GameplayTags.define("state.mymod.bleeding", "Losing blood, a little every second", "mymod");
    public static final String BLEED = "mymod:bleed";

    public static void register() {
        GameplayEffects.register(EffectDef.builder(BLEED)
                .lasting(4.5f)
                .every(1f, true)
                .modifier(EffectModifier.of(AttributeSets.DAMAGE, ModOp.ADD_BASE,
                        EffectMagnitude.setByCaller(EsGameplayTags.DATA_DAMAGE).withWhenUnset(1f)))
                .component(new EffectComponents.AssetTags(GameplayTagContainer.of(EsGameplayTags.EFFECT_DEBUFF)))
                .component(new EffectComponents.GrantTagsToTarget(GameplayTagContainer.of(BLEEDING)))
                .stacking(Stacking.Type.AGGREGATE_BY_TARGET, 3)
                .build());
    }
}

// in your mod's constructor
modEventBus.addListener(FMLCommonSetupEvent.class, event -> event.enqueueWork(MyGameplay::register));
```

这是一个流血效果：护甲减免之前每秒 1 点伤害（或者应用方作为 `data.damage` 传进来的数），持续期间带着标签 `state.mymod.bleeding`，最多叠三层、每层多一点，并带着 `effect.debuff`，这样内置的 `es:cleanse` 就能把它拿掉。怎样把它挂到被打中的身体上，见[例子：流血的剑](#例子：流血的剑)。
<!-- check: verify in game: 4.5 s with a 1 s period and a tick on application gives five ticks of damage; three stacks take 3 a tick -->
<!-- check: compile the snippets of this page against master (MyItems.SERRATED_SWORD stands for a mod's own item) -->

两端都要注册，就像 ES 在通用初始化里注册自己的那样：效果会在客户端上被预测，也会在服务端发送的内容里按名字提到；属性集每份副本都持有；只在一端声明的标签，在另一端就是另一张表。

作者的资产凡是按引用指定某样东西的地方（消耗、授予行、公式、条件效果），都先问注册表，再问身体的库：

```mermaid
flowchart LR
    R["一个引用"] --> J["Java 注册表"]
    J --> L["库里的文件"]
    L --> N["都没有：警告一次"]
```

所以资源包里的文件抢不走模组注册过的名字。效果通过应用它的那个身体的库来查找，不是被打中的那个：模组的效果挂到原版僵尸身上，照样能解析。

| 注册表 | 注册什么 | 同一个 id 再注册一次 | 在编辑器里 |
| --- | --- | --- | --- |
| `GameplayTags.define(name, comment, source)` | 一个标签和它的上级 | 保留第一次的注释，除非新的有文字 | 出现在每个标签选择器里，带着注释，以及 **Declared by**（声明于）和它的来源 |
| `AttributeSets.register(AttributeSetDef)` | 一个属性集 | 替换它 | 在 **Attribute Set** 页的 **registered** 文件夹里只读显示；**Attribute Sets**（属性集）和每个属性选择器里都能选到 |
| `GameplayEffects.register(EffectDef)` | 一个效果 | 替换它 | 在 **Gameplay Effect** 页的 **registered** 文件夹里只读显示；每个效果选择器里都能选到 |
| `Executions.register(String id, Execution)` | 一个公式 | 替换它 | 在 **Calculation** 页的 **registered** 文件夹里；在 **Executions**（执行计算）→ **Calculation** 里能选到 |
| `CustomMagnitudes.register(String id, Calculation)` | 一个用代码算出的数 | 替换它 | **Magnitude From**（数值来源）是 **Custom Calculation**（自定义计算）时能选到 |
| `VanillaRule.register(VanillaRule)` | 把一种 Minecraft 行为变成一个数，见[你自己的 Minecraft 行为](#你自己的-minecraft-行为) | 替换它 | — |

所有东西都用你自己的命名空间起名。ES 自己的 id（`es:poison`、`es:vitals`）在 ES 初始化时注册进同样的表，同一个 id 注册两次，对每个身体来说都以最后那次为准。

## 找到身体的技能系统

```java
AbilitySystemComponent system = AbilitySystems.of(entity); // null: nothing it wears has one
if (system != null && system.isAuthority()) {
    // the server's copy: the one that decides
}
```

| 调用 | 回答 |
| --- | --- |
| `AbilitySystems.of(Entity)` | 实体穿着的任何东西上的 **Ability System**（技能系统），先找操控它的那个预制体。原版生物，以及身上没穿任何带技能系统的东西的玩家，为 null |
| `AbilitySystems.of(Object)` | 同上，从预制体树里的一个对象或它的某个组件出发：先往树上找，再到实体的各个挂载点上找 |
| `system.isAuthority()` | 这份副本是否做决定：服务端的，或者不在任何世界里的树（编辑器的预览） |
| `system.isLocallyControlled()` | 这份副本是否由本端操控 |
| `system.hostEntity()` | 它挂在哪个实体上；进入世界之前为 null |

没有技能系统的身体照样能被效果打中：见[应用效果](#应用效果)。

## 标签

### 声明

只要有东西提到一个标签的名字，它就存在了：`GameplayTag.of("state.mymod.bleeding")` 就造出了它。声明它，会加上光提名字得不到的东西：

| 声明了 | 没声明 |
| --- | --- |
| 列在每个标签选择器里，带着注释 | 要手打，显示为 **(undeclared)**（未声明） |
| 在服务端于每个客户端登录时发给它的那张表里：过网络时是一个数字 | 过网络时用完整的名字 |

| 调用 | 做什么 |
| --- | --- |
| `GameplayTag define(String name, String comment, String source)` | 声明这个标签和它隐含的每个上级：`state.mymod.bleeding` 会声明 `state.mymod` 和 `state`。在静态初始化里调用也安全。名字为空时抛异常 |
| `GameplayTag define(String name)` | 同上，没有注释也没有来源 |
| `void redirect(String oldName, String newName)` | 调用之后读取的一切，旧名字都解析成新名字：在初始化阶段、读资产之前调用。已经按旧名字发出去的标签保持原样 |
| `GameplayTag lookup(String)` | 有东西提到过这个名字就返回这个标签，否则 null。不会造出新标签 |
| `List<GameplayTag> registered()`、`children(GameplayTag)`、`descendants(GameplayTag)` | 声明过的标签，按名字排序 |

在通用初始化里声明：服务端启动时，按已经声明的标签建出它要发送的那张表。

标签在选择器里的短名和说明是语言键，任何模组或资源包都能加：`es.tag.<名字>`（显示在名字后面的方括号里）和 `es.tag.<名字>.desc`。没有说明时，选择器显示 `define` 拿到的注释。

```json
{
  "es.tag.state.mymod.bleeding": "Bleeding",
  "es.tag.state.mymod.bleeding.desc": "Losing blood: a point of health every second."
}
```

### 创建与匹配

| 调用 | 做什么 |
| --- | --- |
| `GameplayTag.of(String)` | 这个标签，转成小写。名字不是由 `a-z`、`0-9`、`_` 和 `-` 组成、用点分隔的几段时，抛 `IllegalArgumentException`；空名字或 null 就是 `GameplayTag.NONE` |
| `GameplayTag.tryOf(String)`、`isWellFormed(String)` | 返回 null 而不是抛异常；一个名字是否会被接受 |
| `tag.matches(other)` | 按层级：`state.cc.stunned` 匹配 `state.cc`，反过来不行。`NONE` 什么都不匹配 |
| `tag.matchesExact(other)`、`isChildOf(other)` | 同一个标签；严格的后代 |
| `name()`、`leaf()`、`parent()`、`depth()`、`root()` | 对 `state.cc.stunned`：`state.cc.stunned`、`stunned`、`state.cc`、3、`state` |
| `GameplayTagContainer.of(GameplayTag...)`、`GameplayTagContainer.parse(String)` | 一组标签。`parse` 接受用逗号、分号或空格分隔的名字，跳过格式不对的 |
| `container.hasTag(t)`、`hasAny(c)`、`hasAll(c)` | 按层级，和 `matches` 一样 |
| `container.hasTagExact(t)`、`hasAnyExact(c)`、`hasAllExact(c)` | 精确匹配 |
| `GameplayTagQuery.parse(String)` | 作者输入的那种查询：`allOf(any(state.armed), none(state.cc.stunned))`。文字有错时抛异常并给出位置；`tryParse` 则返回 null。空文字是空查询，什么都不匹配 |
| `GameplayTagQuery.matchingAny(c)`、`matchingAll(c)`、`matchingNone(c)` | 在代码里构建的查询 |
| `query.matches(GameplayTagContainer)` | 这些标签是否满足它 |
| `new GameplayTagRequirements(require, ignore, query)` | 一个 **Require Tags**（需要标签）/ **Ignore Tags**（忽略标签）/ **Tag Query**（标签查询）块。`met(container)`：`require` 全有、`ignore` 全无，查询不为空时还要满足查询 |

`EsGameplayTags`（`runtime.tags`）把 ES 自己的标签作为常量放着：`EsGameplayTags.DATA_DAMAGE`、`STATE_POISONED`、`EFFECT_DEBUFF`、`INPUT_ATTACK` 等等。每个是什么意思，见[内置标签](../built-ins/tags.md)。

### 身体上的标签

读取：

| `AbilitySystemComponent` 上的方法 | 回答 |
| --- | --- |
| `hasTag(GameplayTag)`、`hasTagExact(GameplayTag)` | 身体是否持有它，按层级或精确匹配 |
| `hasAny(GameplayTagContainer)`、`hasAll(GameplayTagContainer)` | 其中任意一个或全部，按层级 |
| `tagCount(GameplayTag)` | 它被持有了几次，子标签也算 |
| `ownedTags()` | 它持有的每个标签，放在一个新容器里 |
| `matches(GameplayTagQuery)`、`meets(GameplayTagRequirements)` | 它的标签是否满足一个查询；是否满足一个要求块（空的总是满足） |

身体持有的标签是三层合起来看：只在这份副本上持有的标签、服务端持有并发送的标签，以及它的移动的标签（`mover.*`，见 [Java 中的移动](../../movement/java/movement.md)）。效果给的标签按身体的 **Replication Mode**（复制模式）传到客户端。

写入：

| 方法 | 做什么 |
| --- | --- |
| `addLooseTag(tag)`、`addLooseTag(tag, count)` | 在这份副本上持有它，多持有 `count` 次。按次数计：加了两次，就要移除两次。从不发送 |
| `removeLooseTag(tag)`、`removeLooseTag(tag, count)` | 放开它；不会低于零 |
| `setLooseTagCount(tag, count)` | 正好持有 `count` 次 |
| `addLooseTag(tag, count, TagReplicationState)`、`removeLooseTag(tag, count, TagReplicationState)` | 在服务端上，持有它并按这个状态告诉客户端：`NONE`、`SIMULATED_TAG_ONLY`（除拥有者以外的所有人）、`TAG_ONLY`（是否持有，告诉所有人）、`COUNT_TO_OWNER`（是否持有告诉所有人，次数告诉拥有者）、`TAG_AND_COUNT_TO_ALL`。在客户端上这个状态没有意义：标签就是那份副本自己的 |
| `boolean addReplicatedTag(tag[, count])`、`removeReplicatedTag(tag[, count])`、`setReplicatedTagCount(tag, count)` | 由服务端持有，连同次数发给每个客户端。在客户端上返回 false，并警告一次：在服务端改，或者持有一个松散标签 |

只在服务端加的松散标签，玩家的客户端上看不到。两端都必须看到的东西，要通过服务端挂上：作为复制的标签，或者用一个授予它的效果。

### 监听标签

```java
AbilitySystemComponent.TagRegistration bleeding = system.addTagListener(
        MyGameplay.BLEEDING, GameplayTagCountContainer.EventType.NEW_OR_REMOVED,
        (tag, now, was) -> {
            if (now > 0) {
                // started bleeding
            } else {
                // stopped
            }
        });
// when it no longer matters
system.removeTagListener(bleeding);
```

| 调用 | 听什么 |
| --- | --- |
| `addTagListener(GameplayTag, EventType, GameplayTagCountContainer.Listener)` | 这个标签，子标签也算。`EventType.NEW_OR_REMOVED`：它的次数从 0 变成非 0，或者变回 0。`ANY_COUNT_CHANGE`：每一次变化。监听器收到 `(tag, newCount, oldCount)` |
| `addTagListener(EventType, Listener)` | 每个标签 |
| `removeTagListener(TagRegistration)` | 停止它 |
| `tagListenerCount()` | 有多少个在听：一直在涨的计数，就是有监听器没人移除 |

在添加它的那份副本上收到通知，在一次变化完整之后：服务端在变化发生时，客户端在得知变化时。

## 属性

### 声明属性集

```java
public static final String FURY = "mymod:fury";          // the set
public static final String RAGE = "mymod:rage";          // its attributes
public static final String MAX_RAGE = "mymod:max_rage";

AttributeSets.register(AttributeSetDef.of(FURY,
        AttributeDef.of(MAX_RAGE, 100f, 1f, Float.POSITIVE_INFINITY),
        AttributeDef.atLeast(RAGE, 0f, 0f).withMaxAttribute(MAX_RAGE)));
```

| 调用 | 声明 |
| --- | --- |
| `AttributeDef.of(String id, float base, float min, float max)` | 一个夹在两个边界之间的值，发给每个看得到它的客户端 |
| `AttributeDef.atLeast(String id, float base, float min)` | 同上，没有上限 |
| `AttributeDef.meta(String id)` | 一次计算用的工作数，像 `es:damage`：从不发送，也不保存 |
| `new AttributeDef(id, base, min, max, meta, replicate)` | 所有开关：**Meta**（元属性）会关掉 **Replicate**（复制） |
| `.withMaxAttribute(String ceiling)` | 永远不超过另一个属性。上限降低时，服务端会把这个属性的基础值跟着降下来 |
| `.withBaseCurve(ClipCurve curve, boolean onlyAtFirst)` | 它的基础值是身体在 **Attribute Level**（属性等级）下的 `base × curve(level)`。`onlyAtFirst` 就是 **Initial Only**（仅初始设置） |
| `.withOwnerOnly(boolean)` | 只发给拥有它的玩家的客户端；其他每个客户端根据它知道的效果自己算出来 |
| `AttributeSetDef.of(String id, AttributeDef...)` | 属性集；里面重复的属性保留第一个 |

id 会转成小写。属性 id 是全局的：两个属性集都声明了 `mymod:rage`，在同时拿到这两个属性集的身体上就是同一个属性，由先给的那个属性集决定它的边界。`AttributeSets` 把 ES 的 id 作为常量放着（`AttributeSets.HEALTH`、`ARMOR`、`DAMAGE`、`DAMAGE_TAKEN`、`VITALS`、`COMBAT`、`VANILLA`……）；它们装着什么，见[属性与属性集](../attributes.md)。

### 给身体

作者像加别的属性集一样，把注册过的属性集加到 **Ability System** 的 **Attribute Sets** 里。用代码搭的预制体，在身体加载之前写明：

```java
AbilitySystemComponent system = new AbilitySystemComponent();
// the list replaces the defaults: keep them
system.setAttributeSets(List.of(AttributeSets.VITALS, AttributeSets.COMBAT, AttributeSets.VANILLA, FURY));
system.setAttributeLevel(1);
```

| 方法 | 做什么 |
| --- | --- |
| `setAttributeSets(List<String>)`、`attributeSets()` | **Attribute Sets**，按顺序：第一个声明某个 id 的属性集给出它 |
| `setAttributeLevel(int)`、`attributeLevel()` | **Attribute Level**，1 或更大：等级曲线读的就是它 |
| `initAttributeSetDefaults(int level, boolean initialInit)` | 只在服务端：把每个有等级曲线的基础值设为它在 `level` 时的值；带 `initialInit` 时，**Initial Only** 的也一起设 |

### 读取与监听

| 方法 | 回答 |
| --- | --- |
| `system.attribute(String id)` | 当前值：经过它身上每个修饰器之后的基础值。玩法读的就是它 |
| `system.attributes()` | 身体的 `AttributeContainer` |
| `attributes().current(id)`、`base(id)` | 这两个值；身体没有的属性为 0 |
| `attributes().has(id)`、`def(id)`、`ids()` | 是否有它；它的声明；它有的每个 id |
| `attributes().addListener(AttributeContainer.Listener)`、`removeListener` | 当前值变了之后，在添加它的副本上收到 `(owner, def, oldValue, newValue)`：服务端在效果改动它时，客户端在收到数值时 |

```java
AttributeContainer.Listener lowHealth = (owner, def, was, now) -> {
    if (def.id().equals(AttributeSets.HEALTH) && was >= 6f && now < 6f) {
        // below three hearts
    }
};
system.attributes().addListener(lowHealth);
```

::: warning 用效果改属性
改属性的办法是效果：**Instant**（即时）的改基础值，持续的挂一个修饰器。这条路会钳制数值、通知监听器、标记身体需要发送，并把 `es:health` 一直写到 Minecraft 的血条上。`AttributeContainer.setBase` 和 `addToBase` 也有：它们会钳制，用它们改的复制属性也会发给客户端。但用它们设的 `es:health`，会在下一个 tick 被 Minecraft 自己的生命值复制回去。没有别的 setter，Java 里和脚本里都没有。
:::

### 你自己的 Minecraft 行为

`es:vanilla` 属性集把 Minecraft 的行为变成数：1 是照 Minecraft 原样，0 是完全没有。模组可以照同样的方式做一个自己的，让效果去改它：

```java
public static final VanillaRule DROWNING =
        VanillaRule.fraction("mymod:vanilla.drowning", "mymod:vanilla_drowning");

// common setup: the attribute must be in a set the body has
AttributeSets.register(AttributeSetDef.of("mymod:vanilla_extra", DROWNING.def()));

// server: your own handler of the behaviour reads it
NeoForge.EVENT_BUS.addListener(LivingIncomingDamageEvent.class, event -> {
    if (event.getSource().is(DamageTypes.DROWN)) {
        AbilitySystemComponent system = AbilitySystems.of(event.getEntity());
        if (system != null) {
            event.setAmount(event.getAmount() * Math.max(0f, system.vanillaFactor(DROWNING)));
        }
    }
});
```

| 调用 | 做什么 |
| --- | --- |
| `VanillaRule.fraction(String id, String attribute)` | 一条规则，它的属性默认为 1，永远不低于 0 |
| `new VanillaRule(id, attribute, defaultValue, min, max[, boolean replicated])` | 任意默认值：ES 的受击保护时间是 20，单位 tick。`replicated` 把这个数发给客户端，用于客户端要读的行为：ES 的 `es:vanilla_hurt_sound` 就是这样的 |
| `rule.def()` | 属性的声明：除非规则是 `replicated`，否则不发给客户端 |
| `system.vanillaFactor(VanillaRule)` | 身体的那个数；身体没有这个属性时是规则的默认值，所以没有这个属性集的身体表现得和 Minecraft 一样 |

ES 启动时用自己的十一条规则建出 `es:vanilla`。模组的规则不会加进去：像上面那样，把 `rule.def()` 放进你自己的属性集。ES 从不读你的规则；读它的是你的处理代码。

## 效果

### 构建效果

`EffectDef.builder(id)` 造出的东西，和 **Gameplay Effect** 页保存的一样。效果是共享的，建好之后就不再改变。

| 构建器调用 | 行 | 默认 |
| --- | --- | --- |
| `duration(EffectDuration)` | **Duration**（持续时间）：`INSTANT`、`HAS_DURATION`、`INFINITE` | `INSTANT` |
| `lasting(float seconds)`、`lasting(EffectMagnitude)` | **Has Duration**（有持续时间），以及它的 **Duration Magnitude**（持续时间数值） | |
| `infinite()` | **Infinite**（无限） | |
| `maxDuration(float)`、`maxDuration(EffectMagnitude)` | **Max Duration Magnitude**（最长持续时间数值）；0 或更小表示没有上限 | 0 |
| `every(float seconds, boolean now)`、`every(EffectMagnitude, boolean now)` | **Period (seconds)**（周期（秒））和 **Execute On Application**（应用时执行） | 没有周期 |
| `periodInhibitionPolicy(PeriodInhibitionPolicy)` | **Period Inhibition Policy**（周期抑制策略）：`NEVER_RESET`、`RESET_PERIOD`、`EXECUTE_AND_RESET_PERIOD` | `NEVER_RESET` |
| `modifier(EffectModifier)`、`modifiers(List)` | **Modifiers**（修饰器） | 无 |
| `component(EffectComponent)` | **Components**（组件） | 无 |
| `execution(String id)`、`execution(ExecutionDef)`、`executions(List)` | **Executions** | 无 |
| `stacking(Stacking.Type, int limit)` | **Stack**（堆叠方式）：`NONE`、`AGGREGATE_BY_SOURCE`、`AGGREGATE_BY_TARGET`；**Stack Limit**（堆叠上限），0 表示没有 | `NONE` |
| `stackPolicies(DurationPolicy, PeriodPolicy, ExpirationPolicy)` | **On New Stack (Duration)**（新堆叠时（持续时间））、**On New Stack (Period)**（新堆叠时（周期））、**On Expiry**（到期时） | Refresh on Successful Application（成功应用时刷新）、Reset on Successful Application（成功应用时重置）、Clear Entire Stack（清除整个堆叠） |
| `overflow(List<String> effects, boolean deny)`、`clearStackOnOverflow(boolean)` | **Overflow Effects**（溢出效果）、**Deny Overflow Application**（拒绝溢出应用）、**Clear Stack On Overflow**（溢出时清空堆叠） | 无、关、关 |
| `factorInStackCount(boolean)` | **Stacks Scale Modifiers**（堆叠数缩放修饰器） | 开 |
| `cue(EffectCue)`、`cues(List)` | **Gameplay Cues**（Gameplay 提示）→ **Cues**（提示列表） | 无 |
| `requireModifierSuccessToTriggerCues(boolean)`、`suppressStackingCues(boolean)` | 它们下面的那两行 | 开、关 |
| `build()` | 这个效果 | |

`EffectDef.instant(String id, EffectModifier...)` 是一行写完的即时效果：

```java
GameplayEffects.register(EffectDef.instant("mymod:rage_burst",
        EffectModifier.of(MyGameplay.RAGE, ModOp.ADD_BASE, 25f)));
```

每一行做什么，见[持续时间、周期与堆叠](../effects/duration-and-stacking.md)和[修饰器与数值](../effects/modifiers.md)。

### 修饰器与数值

| 调用 | 是什么 |
| --- | --- |
| `EffectModifier.of(String attribute, ModOp op, float magnitude)` | 带一个常数的一行 |
| `EffectModifier.of(String attribute, ModOp op, EffectMagnitude magnitude)` | 带任意数值的一行 |
| `new EffectModifier(AttributeRef, ModOp, EffectMagnitude, sourceTags, targetTags)` | 带 **Only When**（仅当）的一行：**Source Has**（来源拥有）和 **Target Has**（目标拥有），要全部都有 |

`ModOp` 就是 **Operation**（运算）：`ADD_BASE`、`MULTIPLY_ADDITIVE`、`DIVIDE_ADDITIVE`、`OVERRIDE`、`MULTIPLY_COMPOUND`、`ADD_FINAL`。乘数按倍数写：+50% 写 1.5。

| `EffectMagnitude` | **Magnitude From** | 是什么 |
| --- | --- | --- |
| `constant(float)` | **Scalable Float**（可缩放浮点） | 一个数 |
| `scalable(float value, ClipCurve curve)` | **Scalable Float** 加一条 **Level Curve**（等级曲线） | `value × curve(level)` |
| `fromAttribute(float coefficient, AttributeCapture capture, float preAdd, float postAdd)` | **Attribute Based**（基于属性） | `coefficient × (preAdd + 捕获的值) + postAdd` |
| `setByCaller(GameplayTag)`、`setByCaller(GameplayTag, float coefficient)` | **Parameter**（来自参数） | 应用方放在这个标签下传进来的数，乘上系数（-1 表示扣掉） |
| `.withWhenUnset(float)` | **Default When Unset**（没填时用默认值）/ **Default**（默认值） | 没人传时读到的数。没有它时，没传的参数读作 0，并记一次日志 |
| `setByCallerName(String)` | 只有 Java | 放在一个普通名字下传进来的数：见[规格](#规格) |
| `custom(String id)` | **Custom Calculation** | 一个注册过的计算，见[自定义数值](#自定义数值) |

`AttributeCapture.of(String attribute, Side side, boolean snapshot)` 读 `SOURCE`（应用它的一方）或 `TARGET`（拥有它的一方）的当前值；`new AttributeCapture(AttributeRef, Side, Calculation, snapshot)` 可以选 `MAGNITUDE`、`BASE_VALUE` 或 `BONUS_MAGNITUDE`。快照只在构建规格时读一次。

```java
// damage = 1.5 × the attacker's attack power, read as the blow is made
EffectModifier.of(AttributeSets.DAMAGE, ModOp.ADD_BASE, EffectMagnitude.fromAttribute(
        1.5f, AttributeCapture.of(AttributeSets.ATTACK_POWER, AttributeCapture.Side.SOURCE, true), 0f, 0f));
```

### 组件

作者能选的十五种组件，是 `EffectComponents` 里的 record：

| 类 | 组件 |
| --- | --- |
| `GrantTagsToTarget(GameplayTagContainer)` | **Grant Tags to Target Actor**（向目标 Actor 授予标签） |
| `AssetTags(GameplayTagContainer)` | **Tags This Effect Has (Asset Tags)**（此效果拥有的标签（资产标签）） |
| `TargetTagRequirements(GameplayTagRequirements application, GameplayTagRequirements ongoing, GameplayTagQuery removal)` | **Require Tags to Apply/Continue This Effect**（应用/维持此效果所需的标签） |
| `BlockAbilityTags(tags, except)` | **Block Abilities with Tags**（按标签阻止技能） |
| `CancelAbilityTags(tags, except)` | **Cancel Abilities with Tags**（按标签取消技能） |
| `Immunity(List<EffectQuery>)` | **Immunity to Other Effects**（免疫其他效果） |
| `RemoveOtherEffects(List<EffectQuery>)` | **Remove Other Effects**（移除其他效果） |
| `ChanceToApply(EffectMagnitude)` | **Chance To Apply This Effect**（此效果的应用概率） |
| `AdditionalEffects(copyData, onApplication, onCompleteAlways, onCompleteNormal, onCompletePrematurely)` | **Apply Additional Effects**（应用附加效果） |
| `GrantAbilities(List<AbilityGrant>)` | **Grant Gameplay Abilities**（授予 Gameplay 技能）；用 `GrantAbilities.AbilityGrant.of(String ability)`，或者对要由按键启动的技能用 `new AbilityGrant(ability, level, inputId, GameplayTagContainer inputTags, removalPolicy)`：`inputTags` 就是它的 **Input Tags**（输入 Tags） |
| `Knockback(EffectMagnitude)` | **Knock Back Target**（击退目标）；力度为 null 时是 0.4 |
| `Knockup(EffectMagnitude)` | **Knock Up Target**（击飞目标）；高度为 null 时是 1.5 格 |
| `UIData(nameKey, descriptionKey, icon)` | **UI Data**（UI 数据） |
| `ApplyVanillaMobEffect(String effectId, int amplifier)` | **Apply Vanilla Mob Effect**（应用原版状态效果） |
| `DamageType(String damageType)` | **Damage Type**（伤害类型）：它的伤害按哪种伤害类型造成，`"minecraft:magic"` 或 `"es:burning"` |

每个做什么，见[效果组件](../effects/components.md)。`EffectComponents.of(def, Class)` 和 `first(def, Class)` 找出效果里某一种组件；`def.assetTags()` 是它的资产标签。

你自己实现 `EffectComponent` 的类，可以放进你注册的效果里：它的钩子（`canApply`、`onApplied`、`onAdded`、`onExecuted`、`onInhibitionChanged`、`onRemoved`）和内置组件的一起被调用。它不能保存进效果资产，也不能在编辑器里选，编辑器只认识那十五种。组件不保存自己的状态：一个对象服务每个身体上的每一次应用。
<!-- check: verify in game: a custom EffectComponent in a registered effect has its hooks called -->

## 公式

公式就是 **Executions** → **Calculation** 运行的东西：它读两边的身体，然后提出改动。ES 自带四个（`DamageExecution.ID` 是 `es:damage_execution`，也就是 **Damage Formula**（伤害公式））；模组可以注册更多：

```java
/** The attack's damage, two more against a bleeding target, times the "multiplier" an effect's row may set. */
public final class CruelFormula implements Executions.Execution {
    public static final String ID = "mymod:cruel";

    @Override
    public void run(ExecutionContext context, ExecutionOutput output) {
        float raw = context.setByCaller(EsGameplayTags.DATA_DAMAGE, context.captureSource(AttributeSets.ATTACK_POWER));
        float bonus = context.targetTags().hasTag(MyGameplay.BLEEDING) ? 2f : 0f;
        float dealt = Math.max(0f, (raw + bonus) * context.transientValue("multiplier", 1f));
        output.add(AttributeSets.DAMAGE, dealt); // armour reduces it afterwards, as it reduces every hit
        output.setTriggerConditionalEffects(dealt > 0f); // nothing dealt: no conditional effects
    }

    @Override
    public List<EffectParameter> parameters() {
        // what Parameters It Reads and Fill In list for an effect that runs it
        return List.of(new EffectParameter(EsGameplayTags.DATA_DAMAGE, null, "es.parameter.missing.attack_power"));
    }

    @Override
    public List<String> transientNames() {
        // what the Name list of a scoped modifier offers on a row that runs it
        return List.of("multiplier");
    }
}

// common setup, both sides
Executions.register(CruelFormula.ID, new CruelFormula());
GameplayEffects.register(EffectDef.builder("mymod:cruel_hit")
        .execution(new ExecutionDef(CruelFormula.ID, GameplayTagContainer.EMPTY, List.of(),
                List.of(ConditionalEffect.of(MyGameplay.BLEED)))) // bleeds only when the formula dealt something
        .build());
```

公式算出的是这一击在目标的防御之前值多少。护甲、抗性提升和保护在之后减免每一击，效果的也不例外，然后 `es:damage_taken` 再缩放它：见[每一击，同一条路](../vanilla-health-and-damage.md#每一下伤害，同一条路)。公式要是也扣了目标的护甲，护甲就算了两次。要让一击无视护甲，给效果一个 `DamageType` 组件，指定一种护甲不减免的伤害类型，比如 `minecraft:magic`。

| `ExecutionContext` | 回答 |
| --- | --- |
| `captureSource(String)`、`captureTarget(String)` | 应用方在构建规格时的值；目标现在的值。身体没有的属性为 0 |
| `capture(AttributeCapture)` | 任意捕获，算上这一行的 **Scoped Modifiers**（作用域修饰器） |
| `setByCaller(GameplayTag, float defaultIfNotFound)`、`setByCallerName(String, float)` | 一个参数，或者默认值。没传时不警告 |
| `transientValue(String name, float fallback)`、`hasTransient(String)` | 这一行为这次运行设置的作用域值（伤害公式读 `multiplier`）。从 `transientNames()` 返回这些名字，编辑器就会在作用域修饰器的 **Name**（名称）列表里提供它们 |
| `sourceTags()`、`targetTags()`、`passedInTags()` | 应用方的标签、目标的标签、这一行的 **Passed-In Tags**（传入标签） |
| `level()`、`stacks()`、`spec()`、`getEffectContext()` | 规格的等级；有多少层在执行；规格；它从哪里来 |
| `source()`、`target()` | 两个属性容器，用来问身体有没有某个属性。永远别往里写 |

| `ExecutionOutput` | 做什么 |
| --- | --- |
| `add(String attribute, float)` | 把属性的基础值改动这么多：`ADD_BASE` |
| `addOutputModifier(String attribute, ModOp, float)` | 任意运算 |
| `setTriggerConditionalEffects(boolean)` | 这一行的 **Conditional Effects**（条件效果）是否跟着发生；除非关掉，否则为开 |
| `markStackCountHandledManually()` | 公式自己算了层数：输出不再乘以层数 |
| `markGameplayCuesHandledManually()` | 公式自己播放了提示 |

公式只在服务端运行，在效果的修饰器之后，从不预测。Java 公式要读什么属性就读什么：画出来的计算的 **Attributes It Reads**（读取的属性）列表对它不适用。`ExecutionDef.of(String id)` 是只有这个公式的一行。它在 **registered** 文件夹里的名字是语言键 `es.calculation.<命名空间>.<路径>`（`es.calculation.mymod.piercing`），加 `.desc` 是双击时打开的说明；没有时显示 id。

## 自定义数值

自定义数值是用代码算出的一个数，给修饰器、持续时间或概率用。作者在 **Magnitude From** → **Custom Calculation** 下选它；别的方式都做不出来。

```java
// 2 against a body at full health, up to 8 against one at none
CustomMagnitudes.register("mymod:finisher", (level, source, target, caller) -> {
    if (target == null || target.current(AttributeSets.MAX_HEALTH) <= 0f) {
        return 0f;
    }
    float missing = 1f - target.current(AttributeSets.HEALTH) / target.current(AttributeSets.MAX_HEALTH);
    return 2f + 6f * missing;
});

EffectModifier.of(AttributeSets.DAMAGE, ModOp.ADD_BASE, EffectMagnitude.custom("mymod:finisher"));
```

| `CustomMagnitudes.Calculation` | 是什么 |
| --- | --- |
| `float compute(int level, AttributeContainer source, AttributeContainer target, SetByCallerMagnitudes caller)` | 规格的等级、应用方的属性（没有应用方时为 null）、接收方的属性，以及传进来的参数（`caller.get(tag)`，没传时为 null） |
| `List<EffectParameter> parameters()` | 它读的参数，给 **Parameters It Reads**（读的参数）用：写成一个类来覆盖它，像上面的公式那样 |

没人注册的名字读作 0，并记一次日志，所以指定了某个没安装的模组的计算的资产照样能加载，只是不再起作用。

## 应用效果

```java
// server thread
AbilitySystemComponent source = AbilitySystems.of(player);
EffectDef bleed = GameplayEffects.def(MyGameplay.BLEED);
if (source != null && bleed != null) {
    source.applyEffectToSelf(bleed);                                     // on itself

    AbilitySystemComponent victim = AbilitySystems.of(target);
    if (victim != null) {                                               // on another body with an Ability System
        EffectSpec spec = source.makeOutgoingSpec(bleed, 1, EffectContext.from(player, player))
                .setByCaller(EsGameplayTags.DATA_DAMAGE, 2f);
        int handle = victim.applyEffect(spec, player.getId());
    }

    source.applyEffectToTargets(TargetDataHandle.fromActor(target), bleed, 1); // on anything alive
}
```

调用从哪个身体发起，哪个就是来源：用它的属性、它的标签和它的库。接收方是之后拥有这个效果的那一方。

| 方法 | 挂到 | 返回 |
| --- | --- | --- |
| `boolean applyEffectToSelf(EffectDef[, int level[, int stacks]])` | 身体自己，由自己挂 | 是否应用了 |
| `EffectSpec makeOutgoingSpec(EffectDef, int level, EffectContext)` | — | 一个出自这个身体的规格，等你填写 |
| `int applyEffect(EffectSpec, int sourceId)` | 这个身体，在接收方上调用 | 生效效果的句柄；即时效果为 0；被拒绝为 -1 |
| `int applyEffectToTargets(TargetDataHandle, EffectDef, int level[, int stacks])` | 目标数据指定的每个身体，由这个身体挂 | 落到了几个身体上 |
| `int applySpecToTargets(TargetDataHandle, EffectSpec, List<Integer> handles)` | 同上，用你填好的规格；每个句柄都加进列表 | 落到了几个身体上 |

`applyEffectToTargets` 是能在服务端够到没有技能系统的身体（比如原版僵尸）的那一个：ES 替它保存持续效果和周期效果，并让它们按 tick 运行，但不为它播放提示，不发送这些效果的任何信息，也不保存。它们的修饰器真的会生效：护甲、护甲韧性、攻击、击退抗性、速度、跳跃、生命上限和攻击速度在持续期间加到 Minecraft 自己的属性上，`es:damage_taken`、`state.invulnerable` 和 `state.super_armor` 也都算数。把它的生命值降到 0 的效果，会像一次攻击那样杀死它；击杀者如果有技能系统，会收到 `event.kill`。它不会把来源排除在外：目标列表里有施法者，就会打中施法者。`TargetDataHandle.fromActor(Entity)`、`fromActors(List, boolean onePerEntry)` 和 `fromHitResult(HitResult)`（ES 的 `runtime.collision.HitResult`，也就是它的追踪给出的东西）用来造出这个列表；目标数据在技能那一侧的用法见 [Java 中的技能与提示](./abilities.md)。

`sourceId` 是来源实体的 id（`getId()`），没有来源时为 0：按来源聚合时数的就是它。`EffectContext.from(Entity instigator, Entity causer)` 说明是谁干的、用什么干的；击杀归属和死亡消息读的就是它。

### 规格

| `EffectSpec` | 做什么 |
| --- | --- |
| `setByCaller(GameplayTag, float)` | 传一个参数：**Parameter** 数值在这个标签下读到的数 |
| `setByCallerName(String, float)` | 放在一个普通名字下传一个参数，给 `EffectMagnitude.setByCallerName` 和 `ExecutionContext.setByCallerName` 用。只有 Java：没有节点、也没有哪一行能按名字传 |
| `withStacks(int)` | 这一次应用算几层，只问一次堆叠规则 |
| `setDuration(float)` | 持续多久，不管它自己的持续时间怎么写 |
| `addDynamicGrantedTags(GameplayTagContainer)`、`addDynamicAssetTags(...)` | 这一次应用在效果自己的之外，再授予或带着的标签。`es:timed_state` 只授予这些 |
| `level()`、`stacks()`、`def()`、`context()`、`callerMagnitudes()` | 它装着的东西 |

### 作者做的效果

`GameplayEffects.def(id)` 只读注册表。身体的库里作为文件存在的效果，要按作者的引用那种方式来找：

```java
String ref = damageRef; // the effect's reference, as an effect picker holds it
EffectDef damage = GameplayAssets.get(ESAssetKinds.EFFECT, system, ref); // registries, then this body's library
```

通过应用效果的那个身体来解析：有这个文件的是它的库。

## 读取与移除效果

```java
List<ActiveEffect> bleeds = system.effects().matching(EffectQuery.ofDefinition(MyGameplay.BLEED));
if (!bleeds.isEmpty()) {
    ActiveEffect bleed = bleeds.getFirst();
    int stacks = bleed.stacks();
    float left = system.effects().timeRemaining(bleed); // -1 for one that never runs out
}
// server: a bandage
system.removeActiveEffects(EffectQuery.ofDefinition(MyGameplay.BLEED), -1);
```

| 读取 | 回答 |
| --- | --- |
| `system.effects().list()` | 身体当前的列表，包括正在被移除的那个 |
| `system.effects().matching(EffectQuery)` | 查询命中的那些，生效中的和被抑制的都算，按挂上的顺序，不含正在被移除的；`EffectQuery.EMPTY` 命中全部 |
| `system.effects().byHandle(int)` | 按句柄找一个，或 null |
| `system.effects().timeRemaining(ActiveEffect)` | 剩下的秒数；不会结束的为 -1 |
| `ActiveEffect`：`handle()`、`def()`、`spec()`、`stacks()`、`isInhibited()`、`periodSeconds()`、`untilNextTick()`、`durationSeconds()` | 它是什么，以及它的各个计时走到了哪里。被抑制就是 `isInhibited()` |
| `system.getGameplayEffectMagnitude(int handle, AttributeRef)` | 它在那个属性上第一个修饰器一层的数值；没有时为 -1 |

| `EffectQuery` | 命中哪些效果 |
| --- | --- |
| `ofDefinition(String id)` | 那个效果的 |
| `matchAnyEffectTags(c)`、`matchAllEffectTags(c)`、`matchNoEffectTags(c)` | 按它的资产标签 |
| `ofEffectTags(GameplayTagQuery)` | 按它的资产标签，对照一个查询 |
| `matchAnyOwningTags(c)`、`matchAllOwningTags(c)`、`matchNoOwningTags(c)` | 按它的资产标签和它给的标签，合在一起 |
| `matchAnySourceSpecTags(c)`（以及 `All`、`No`） | 按它的来源的规格带着的标签：技能的资产标签 |
| `matching(Predicate<ActiveEffect>)` | 按任何条件 |
| `query.ignoring(List<Integer> handles)` | 同上，但排除这些 |

移除和修改，全部在服务端；在别处什么也不做：

| 方法 | 做什么 |
| --- | --- |
| `boolean removeActiveGameplayEffect(int handle[, int stacksToRemove])` | 把它拿掉；比它的层数少，就只减少层数。-1 表示全部 |
| `int removeActiveEffects(EffectQuery, int stacksToRemove)` | 查询命中的每个效果；返回命中了几个 |
| `removeActiveEffectsWithTags(c)`、`removeActiveEffectsWithSourceTags(c)` | 资产标签里有其中任意一个；来源的规格标签里有其中任意一个 |
| `removeActiveEffectsWithAppliedTags(c)`、`removeActiveEffectsWithGrantedTags(c)` | 资产标签和它给的标签里有其中任意一个。这两个是同一个查询 |
| `int removeEffectsMatching(GameplayTagQuery)` | 按资产标签对照一个查询：相当于一次治愈 |
| `setActiveGameplayEffectLevel(int handle, int level)`、`setActiveGameplayEffectLevelUsingQuery(query, level)` | 新的等级；它的持续时间和周期保持原样 |
| `updateActiveGameplayEffectSetByCallerMagnitude(handle, tag, value)` | 一个参数，它的修饰器重新算一遍 |
| `updateActiveGameplayEffectSetByCallerMagnitudes(int handle, Map<GameplayTag, Float>)` | 一次改几个。只有 Java |

这些读的和改的是身体的技能系统。ES 为没有技能系统的身体保存的东西，通过它们够不到。

## 监听效果

```java
Subscription hits = system.onGameplayEffectAppliedToSelf().add(applied -> {
    if (applied.spec().allAssetTags().hasTag(EsGameplayTags.EFFECT_DAMAGE)) {
        Entity attacker = applied.body(); // the applier's body, or null
    }
});
// when the prefab comes off
hits.close();
```

| `AbilitySystemComponent` 上的委托 | 通知什么 | 在哪里 |
| --- | --- | --- |
| `onGameplayEffectAppliedToSelf()` | 有效果应用到这个身体上：即时的、新的持续效果、一层堆叠。`EffectApplied(abilitySystem, spec, activeHandle)`：其中是应用方的技能系统 | 做出这次应用的地方：服务端，或预测它的客户端 |
| `onGameplayEffectAppliedToTarget()` | 这个身体把一个效果应用到了一个有技能系统的身体上；其中是接收方的技能系统 | 同上 |
| `onActiveGameplayEffectAddedToSelf()` | 一个持续效果以未被抑制的状态挂上，或者恢复了 | 每份副本 |
| `onPeriodicGameplayEffectExecuteOnSelf()`、`...OnTarget()` | 一个周期跳了一次 | 服务端 |
| `onAnyGameplayEffectRemoved()` | 一个效果被拿掉：`EffectRemovalInfo(prematureRemoval, predictionRejected, stackCount, effectContext, activeEffect)` | 每份副本；在客户端上 `prematureRemoval` 总是 false |
| `onImmunityBlockGameplayEffect()` | 这个身体上的一个免疫挡掉了一个效果：`ImmunityBlocked(blockedSpec, immunity)` | 被拒绝的地方 |
| `activeEffectEvents(int handle)` | 一个效果的 `onEffectRemoved`、`onStackChanged`、`onTimeChanged`、`onInhibitionChanged`；没有效果用这个句柄时为 null | 持有它的副本 |

每个 `add` 返回一个 `Subscription`；`close()` 停止它，关两次也没关系。有技能系统的身体受到的每一击，也是它的 **Incoming Damage Effect**（受到伤害效果）的一次应用；Minecraft 给的每次治疗，也是它的 **Incoming Healing Effect**（受到治疗效果）的一次应用。不是 ES 造成的（Minecraft 的、其他模组的），只在那一次应用的资产标签里带着 `effect.damage.vanilla` 或 `effect.healing.vanilla`。

## 例子：流血的剑

你的模组里的一把剑，让它打中的任何东西流血，有没有技能系统都一样。效果是[注册](#注册)里的 `mymod:bleed`；玩家的预制体带着一个 **Ability System**。

```java
// common setup
NeoForge.EVENT_BUS.addListener(AttackEntityEvent.class, event -> {
    Player player = event.getEntity();
    if (player.level().isClientSide() || !player.getMainHandItem().is(MyItems.SERRATED_SWORD)) {
        return; // the server decides
    }
    AbilitySystemComponent attacker = AbilitySystems.of(player);
    EffectDef bleed = GameplayEffects.def(MyGameplay.BLEED);
    if (attacker != null && bleed != null) {
        attacker.applyEffectToTargets(TargetDataHandle.fromActor(event.getTarget()), bleed, 1);
    }
});
```

连砍三下，每秒流血 3 点：层数会缩放修饰器。护甲减免每一跳，和每一击一样：僵尸自带的 2 点护甲之后剩 2.94。在穿着这个预制体的玩家身上，F3+E 会显示这个效果、它的层数和计时，`/es effect apply @s bleed` 把它挂到你自己身上看看（带冒号的名字要加引号：`"mymod:bleed"`）。
<!-- check: verify in game: /es effect apply @s bleed finds mymod:bleed -->

来自 ES 技能的一击，最好通过技能来给：见[在脚本里应用效果](../effects/applying.md)和 [Java 中的技能与提示](./abilities.md)。这个监听器只听得到 Minecraft 自己的近战。

## 只有 Java 能做的

| Java | 编辑器和脚本里没有的 |
| --- | --- |
| `CustomMagnitudes.register` | 用代码算出的数值 |
| `EffectSpec.setByCallerName`、`EffectMagnitude.setByCallerName` | 按普通名字传参数 |
| `updateActiveGameplayEffectSetByCallerMagnitudes` | 一次改生效效果的几个参数 |
| 实现 `EffectComponent` 的类 | 十五种之外的规则，放在从 Java 注册的效果里 |
| `VanillaRule` | 把一种 Minecraft 行为变成一个数 |
| 从代码调用 `GameplayTags.redirect` | 不用标签表的重定向 |

## 常见问题

| 现象 | 原因 |
| --- | --- |
| `applyEffectToSelf` 返回 false，什么也没发生 | 在客户端、技能的预测之外调用了。在服务端调用 |
| 原版生物身上的效果什么也不做 | 用 `applyEffect` 或 `applyEffectToSelf` 应用的，它们需要技能系统。用 `applyEffectToTargets` |
| 参数读作 0，日志里提示一次 | 应用方没在那个标签下传任何东西，而数值没有 `withWhenUnset` |
| 用 `setBase` 改的 `es:health` 下一个 tick 就变回去 | 在效果的路径之外改的：Minecraft 的生命值被复制到它上面。用效果 |
| 用 `VanillaRule.register` 注册的规则在每个身体上都读到默认值 | 它的属性不在身体拥有的任何属性集里：用 `rule.def()` 注册一个属性集并加上去 |
| 你的某个含 `es:health` 的属性集什么也没改变 | `es:vitals` 先给，并且声明了 `es:health`；第一个声明某个 id 的属性集说了算 |
| 身体没了，标签监听器还在触发，`tagListenerCount()` 一直涨 | 它从没被移除：`removeTagListener` |
| 在客户端加的复制标签没被持有 | 客户端不能持有复制标签（返回 false，警告一次）。在服务端加 |
| 你的效果表现得像 ES 的，或者 ES 的像你的 | 同一个 id 注册了两次：保留的是最后那次。用你自己的命名空间 |
| Java 公式的效果在预测它的客户端上什么也不做 | 公式不预测：真正生效的是服务端运行的那次 |
