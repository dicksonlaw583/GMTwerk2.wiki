# `ChannelTwerk`

```
ChannelTwerk(subject, target, times, length, channel, <opts>)
```

`ChannelTwerk` animates a selector to and from a target value using the behaviour of a channel from an animation curve.

## Parameters

- `{GMTwerkSelector} subject`: The subject selector.
- `{real|int|colour} target`: The target value.
- `{int} times`: The number of times to repeat.
- `{real|int64} time`: The round-trip time to and from the target value.
- `{channel|array|animcurve} channel`: The channel to use. It can be specified in one of 3 ways:
	- As a channel struct, such as the one returned by `animcurve_get_channel()`
	- As a 2-entry array with the animation curve's ID and the channel's ID/name (e.g. `[ac_example, "curve1"]`)
	- An animation curve's ID (this will automatically use its first channel)

## Extra Methods

- `done()`: Jump directly back to the originating value and finish. This also calls the `onDone` callback.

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

Use an animation curve to make a logo jump once.

**Create event (`obj_logo`)**
```
ChannelTwerk(InstanceVar("y"), y-64, 1, 1000, ac_jump);
```

*Note: The animation curve should connect (0, 0) to (1, 0), and contain several jumping humps reaching at most a height of 1.*

### Example 2

Use an animation curve to make a heart sprite look like it's beating.

**Create event (`obj_heart`)**
```
ChannelTwerk(InstanceVar("image_xscale"), 1.25, infinity, 750, ac_ekg);
ChannelTwerk(InstanceVar("image_yscale"), 1.25, infinity, 750, ac_ekg);
```

*Note: The animation curve should connect (0, 0) to (1, 0), and contain a jagged shape in the middle resembling [an EKG](https://en.wikipedia.org/wiki/Electrocardiography#/media/File:SinusRhythmLabels.svg). The sprite's origin should also be in the centre.*
