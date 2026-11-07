# Lifetime and Speed Modules

![The shield project combining color, size, and shader-driven motion](/assets/photon2/editor-shield-overview.webp)

*Lifetime and speed modules are most useful in combination: the shield layers several emitters whose size, color, and motion evolve together.*

Lifetime modules sample with normalized particle age. Speed modules first map current speed through a configured range. They multiply or add to the start values instead of replacing the whole particle state blindly.

## Lifetime Mode

<VersionBadge version="2.2.11" label="Since" icon="tag" />

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/photon2/videos/lifetime-modes.webp" style="width: 100%">
<source src="/assets/photon2/videos/lifetime-modes.mp4" type="video/mp4">
<track kind="captions" src="/assets/photon2/videos/lifetime-modes.en.vtt" srclang="en" label="English" default>
</video>
<figcaption>Once, Loop and PingPong from left to right: blue at birth, red at the end of life. The clips end at 6 s.</figcaption>
</figure>

**Lifetime Mode**, next to Start Lifetime in a particle emitter's settings, decides how a particle's lifetime turns into the normalized age that every over-lifetime module samples:

| Mode | Normalized age | The particle dies |
| --- | --- | --- |
| Once (default) | Runs from 0 to 1 once. | At the end of its lifetime, as before. |
| Loop | Runs from 0 to 1 and starts over every lifetime. | When its emitter is stopped, at the end of the cycle it is in. |
| PingPong | Runs from 0 to 1 and back, over and over. | When its emitter is stopped, at the end of the cycle it is in. |

An emitter is stopped when it winds down: a [Drain](../timeline/activator-control-and-speed.md#on-exit) clip ends, or the effect is stopped with `destroy(false)`. An emitter that reaches the end of its own Duration is not stopped, so a burst of Loop particles keeps cycling after its emitter has finished. This makes a burst of Loop or PingPong particles a cheap ring or aura that lasts as long as its [section](../timeline/sections.md).

Particles without a lifetime (a Start Lifetime of `0`) now end at once when their emitter is stopped. Before 2.2.11 they never ended, so the effect never finished.

## Module Reference

| Module | Input | Effect |
| --- | --- | --- |
| Color over Lifetime | normalized age | Multiply particle color/alpha by a gradient or color function. |
| Size over Lifetime | normalized age | Scale X/Y/Z size. |
| Rotation over Lifetime | normalized age | Add roll, pitch, and yaw about the axes picked by its Space. |
| Velocity over Lifetime | normalized age | Add linear/orbital/radial velocity and speed modification. |
| Force over Lifetime | normalized age | Integrate acceleration into velocity. |
| Color by Speed | remapped speed | Multiply color according to movement speed. |
| Size by Speed | remapped speed | Scale size according to speed. |
| Rotation by Speed | remapped speed | Add rotation according to speed. |
| Lifetime by Emitter Speed | emitter speed | Adjust lifetime assigned at spawn. |
| Fixed Light | normalized age | Set the vanilla Sky Light and Block Light values. See [Fixed Light](./physics-noise-lighting-uv.md#fixed-light). |
| Light Emission | normalized age | Turn a share of the particles into dynamic lights that follow them and fade with them. See [Light Emission](../dynamic-lights/lit-particles-and-shaders.md#light-emission). |

<VersionBadge version="2.2.8" label="Since" icon="tag" /> Light Emission.

## Enable Is a Runtime Value

<VersionBadge version="2.2.0" label="Animatable module enables since" icon="tag" />

Toggle modules expose their enable state through the emitter runtime. Timeline animation can therefore turn a module on and off without rewriting authored config.

## Speed Range

By Speed modules remap the configured minimum and maximum to `0..1` before sampling their function. Keep the range representative of real particle velocity; a range far above actual speed makes the function remain near its first key.

## Value Space

Vector-producing modules may expose a `ValueSpace` field. It picks the axes their values are authored in: `Local`, `World`, or `Custom`. It does not change the emitter's Particle Simulation Space.

<VersionBadge version="2.2.8" label="Since" icon="tag" />

`Custom` shows a **Custom Space** picker. Drag an object from the hierarchy into it, and the values use that object's current axes. While it is unset, or after the object is deleted, `Custom` uses the world axes.

| Module | Field | Default | `Local` | `World` and `Custom` |
| --- | --- | --- | --- | --- |
| Force over Lifetime | Simulation Space | `Local` | The emitter's axes. | World axes, or the object's axes. |
| Velocity over Lifetime | Space | `Local` | The emitter's axes. | World axes, or the object's axes. With `Custom`, the orbital and radial pivot moves to the object's origin. |
| Rotation over Lifetime | Space (new in 2.2.8) | `Local` | The particle's own axes, as before 2.2.8. | Spin about world axes or the object's axes. Applies to the Model, Horizontal, Vertical, and None render modes only. |
| AraTrail Physics | Gravity Space (new in 2.2.8) | `World` | The emitter's axes. | World axes, or the object's axes. |

- For billboard render modes, keep Rotation over Lifetime's Space on `Local`.
- AraTrail files saved before 2.2.8 map Gravity Space from the trail's space, so they look the same.
- A sub-emitter's Inherit Rotation ignores a `World` or `Custom` Rotation over Lifetime.

## Combining Modules

Start Color × Color over Lifetime × Color by Speed produces the effective particle color before material logic. Size follows an equivalent pattern. Rotation and motion modules accumulate contributions.

When debugging:

1. Set the start value to a simple constant.
2. Enable one module.
3. Use a visible linear curve from zero to one.
4. Add the second module only after confirming the first input range.
