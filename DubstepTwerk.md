# `DubstepTwerk`

```
DubstepTwerk(subject, target, times, length, <opts>)
```

`DubstepTwerk` uses tweening equations to animate a selector's value to and then from a target value.

## Parameters

- `{GMTwerkSelector} subject`: The subject selector.
- `{real|int|colour} target`: The target value.
- `{int} times`: The number of times to repeat.
- `{real|int64} length`: The duration of the shake.

## Extra Methods

- `done()`: Jump directly back to the originating value and finish. This also calls the `onDone` callback.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{method} backward`: The tweening equation for animating from the target value back to the source value. Default: `te_swing`
- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{script} blend`: Specify a [blend kernel](Blend-Kernels) to use with the value. Default: None
- `{method} forward`: The tweening equation for animating from the source value to the target value. Default: `te_swing`
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onDone`: Action to perform after the target value is reached.
- `{method} onLost`: Action to perform when the subject selector becomes inaccessible.
- `{method} onStop`: Action to perform if explicitly stopped.

## Examples

### Example 1

Make a lightbulb sprite go back and forth between red and green.

**Create event (`obj_lightbulb`)**
```
DubstepTwerk(InstanceVar("image_blend").set(c_red), c_lime, infinity, 1000, ["blend", tb_rgb]);
```

### Example 2

Make a logo jump up and then land with a bouncing effect once.

**Create event (`obj_logo`)**
```
DubstepTwerk(InstanceVar("y"), y-96, 1, 1000, ["forward", te_quadratic_out, "backward", te_bounce_out]);
```
