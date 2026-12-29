# 扩展

除了在图里使用 **自定义代码** 模块，还可以用 Java 添加自己的模块、节点、属性、形状和事件反应。它们会自动出现在编辑器里，用法和内置的完全一样。

本页面向熟悉 [Java 接口](../java-api/index.md)的开发者。先在项目里引入 Photon，内容只在客户端注册。

## 一个新模块

模块继承 `VFXBlock`，声明选项和输入，再写出它的 GLSL：

```java
@UseWithContext(UpdateContext.class)
@NodeAttribute(name = "mymod_hover", group = "vfx_block/vfx_force", graphTypes = VFXGraph.class)
public class HoverBlock extends VFXBlock {
    @Override
    public void onDefinePorts(IPortDefinitionContext context) {
        context.addInputPort("height", TypeHandles.FLOAT).withDefaultValue(1.5f);
        context.addInputPort("strength", TypeHandles.FLOAT).withDefaultValue(4f);
    }

    @Override
    public void emit(ShaderCompileContext ctx, VFXScope vfx) {
        var position = vfx.read(VFXAttributes.POSITION);
        var velocity = vfx.write(VFXAttributes.VELOCITY);
        ctx.line(velocity + ".y += (" + ctx.input("height") + " - " + position + ".y) * "
                + ctx.input("strength") + " * " + vfx.deltaTime() + ";");
    }
}
```

- `vfx.read(...)` 和 `vfx.write(...)` 返回可以直接写进 GLSL 的表达式。只有真正被用到的属性才会占用显存。
- `ctx.input(...)` 返回输入的当前值，无论它来自固定值、曲线还是节点。
- 不需要自己处理 **仅当**、启用和停用，这些由编译器统一完成。
- 模块会消灭粒子时，重写 `mayEnd()` 返回 `true`。

名称和说明写在语言文件里：`mymod_hover`、`mymod_hover.keywords`、`kg.node.mymod_hover.tooltip`、`kg.node.mymod_hover.in.height`。

## 其他扩展点

| 想添加 | 做法 |
| --- | --- |
| 运算节点 | 继承 `VFXOperator`，需要读取粒子时才能用在粒子阶段 |
| 粒子属性 | `VFXAttributes.register(...)` |
| 形状 | `VFXShapes.register(...)`，所有使用形状的模块自动支持 |
| 外部数据（缓冲、贴图） | 实现 `VFXData`，只有用到它的模块会绑定 |
| 体积数据来源 | `@LDLRegisterClient(registry = "photon:volume_source")` |
| 事件反应 | `@LDLRegisterClient(registry = "photon:vfx_reaction")` |

## 用代码搭一张图

`VFXSystemBuilder` 可以用代码搭出完整的图，适合根据数据生成特效：

```java
var graph = new VFXGraph(false);
var sparks = graph.system().named("sparks").world().capacity(1024);
sparks.spawn(SpawnRateBlock.class).input("rate", 160f);
sparks.start(SpeedBlock.class).input("min", 2f).input("max", 6f);
sparks.start(SetAttributeBlock.Lifetime.class).between(0.6f, 1.4f);
sparks.update(GravityBlock.class).input("force", new Vector3f(0, -9.8f, 0));
sparks.output(QuadOutputContext.class);
```

用它搭出来的图和手工做的没有区别，可以存进资源库再继续修改。
