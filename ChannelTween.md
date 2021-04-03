# `ChannelTween`

```
ChannelTween(subject, target, time, channel, <opts>)
```

`ChannelTween` smoothly animates a variable to a new value over time using the behaviour of a channel from an animation curve.

## Parameters

- `{GMTwerkSelector} subject`: The subject selector to get values from.
- `{real|int} target`: The target value to get to.
- `{real|int64} time`: The time to take to get to the target value.
- `{channel|array|animcurve} channel`: The channel to use. It can be specified in one of 3 ways:
	- As a channel struct, such as the one returned by `animcurve_get_channel()`
	- As a 2-entry array with the animation curve's ID and the channel's ID/name (e.g. `[ac_example, "curve1"]`)
	- An animation curve's ID (this will automatically use its first channel)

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
- `{real} y0`: The vertical value in the channel's curve to treat as the lower limit. Default: 0
- `{real} y1`: The vertical value in the channel's curve to treat as the upper limit. Default: 1

## Examples

### Example 1

Use an animation curve to animate a logo to drop down from above.

**Create event (`obj_logo`)**
```
ChannelTween(InstanceVar("y").set(-sprite_height), ystart, 750, ac_enter);
```

*Note: The animation curve should connect (0, 0) to (1, 1), and look like an upside-down image of the general motion you want.*

### Example 2

Use an animation curve to fade in a logo with a slight flicker.

**Create event (`obj_logo`)**
```
ChannelTween(InstanceVar("image_alpha").set(0), 1, 2000, ac_enter);
```

*Note: The animation curve should connect (0, 0) to (1, 1), and consist of several "humps" that start low and trend higher to the right.*
