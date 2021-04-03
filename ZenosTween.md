# `ZenosTween`

```
ZenosTween(subject, target, fraction, <opts>)
```

`ZenosTween` smoothly animates a variable to a new value by going a fraction of the distance to the target every step, then snapping when the distance falls under a tolerance (default 1).

## Parameters

- `{GMTwerkSelector} subject`: The subject selector to get values from.
- `{real|int} target`: The target value to get to.
- `{real} fraction`: The fraction of the distance to go each step. Must lie strictly between 0 and 1.

## Extra Methods

- `done()`: Jump directly to the target value and finish. This also calls the `onDone` callback.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{script} blend`: Specify a [blend kernel](Blend-Kernels) to use with the value. Default: None
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onDone`: Action to perform after the target value is reached.
- `{method} onLost`: Action to perform when the subject selector becomes inaccessible.
- `{method} onStop`: Action to perform if explicitly stopped.
- `{real} tolerance`: The distance at which to snap directly to the target value. Default: 1

## Examples

### Example 1

Turn red and then fade back to white.

```
ZenosTween(InstanceVar("image_blend").set(c_red), c_white, 0.20, ["blend", tb_rgb]);
```

### Example 2

Animate a logo to ease in from above with a fade-in effect.

**Create event (`obj_logo`)**
```
ZenosTween(InstanceVar("y").set(y-sprite_height), ystart, 0.16);
ZenosTween(InstanceVar("image_alpha").set(0), 1, 0.16);
```
