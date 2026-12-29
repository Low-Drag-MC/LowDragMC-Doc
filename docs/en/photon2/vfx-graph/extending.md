# Extending

Besides the **Custom Code** module inside a graph, you can add modules, nodes, attributes, shapes and reactions of your own in Java. They show up in the editor by themselves and work like the built-in ones.

This page is for developers who know the [Java API](../java-api/index.md). Everything here is registered on the client only.

## A New Module

A module extends `VFXBlock`, declares its options and inputs, and writes its GLSL:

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

- `vfx.read(...)` and `vfx.write(...)` return expressions to put into the GLSL. Only attributes that are really used take memory.
- `ctx.input(...)` is the current value of an input, whether it is fixed, a curve or computed by nodes.
- **Only When** and switching off are taken care of by the compiler.
- If a module can end particles, override `mayEnd()` and return `true`.

Names and descriptions come from the language files: `mymod_hover`, `mymod_hover.keywords`, `kg.node.mymod_hover.tooltip`, `kg.node.mymod_hover.in.height`.

## Other Things to Extend

| To add | How |
| --- | --- |
| An operator node | Extend `VFXOperator`; one that reads particles can only be used where there are particles |
| A particle attribute | `VFXAttributes.register(...)` |
| A shape | `VFXShapes.register(...)`; every module with a shape supports it |
| Outside data such as buffers and textures | Implement `VFXData`; only modules that use it bind it |
| A source of volumes | `@LDLRegisterClient(registry = "photon:volume_source")` |
| A reaction to events | `@LDLRegisterClient(registry = "photon:vfx_reaction")` |

## Building a Graph in Code

`VFXSystemBuilder` builds complete graphs, which helps to make effects from data:

```java
var graph = new VFXGraph(false);
var sparks = graph.system().named("sparks").world().capacity(1024);
sparks.spawn(SpawnRateBlock.class).input("rate", 160f);
sparks.start(SpeedBlock.class).input("min", 2f).input("max", 6f);
sparks.start(SetAttributeBlock.Lifetime.class).between(0.6f, 1.4f);
sparks.update(GravityBlock.class).input("force", new Vector3f(0, -9.8f, 0));
sparks.output(QuadOutputContext.class);
```

Such a graph is the same as one made by hand. It can be saved to the library and edited further.
