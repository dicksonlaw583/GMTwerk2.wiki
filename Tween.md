# `Tween`

```
Tween(subject, target, time, <opts>)
```

`Tween` smoothly animates a variable to a new value over time.

## Parameters

- `{GMTwerkSelector} subject`: The subject selector to get values from.
- `{real|int} target`: The target value to get to.
- `{real|int64} time`: The time to take to get to the target value.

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
- `{script} type`: Specify a [tween equation](Tween-Equation) to use with the value. Default: `te_swing`

## Examples

### Example 1

Animate a logo to drop down from above with a bouncing effect.

**Create event (`obj_logo`)**
```
Tween(InstanceVar("y").set(-sprite_height), ystart, 750, ["type", te_bounce_out]);
```

### Example 2

Animate a logo to fade in while spinning.

**Create event (`obj_logo`)**
```
var duration = 1000;
var equation = te_quadratic_out;
Tween(InstanceVar("image_alpha").set(0), 1, duration, ["type", equation]);
Tween(InstanceVar("image_xscale").set(0), 1, duration, ["type", equation]);
Tween(InstanceVar("image_yscale").set(0), 1, duration, ["type", equation]);
Tween(InstanceVar("image_angle").set(270), 0, duration, ["type", equation]);
```
