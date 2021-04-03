# `ChannelTrack`

```
ChannelTrack(subject, target, time, channel, <opts>)
```

`ChannelTrack` smoothly synchronizes a value with another by tweening with an animation curve channel whenever the two values become different.

## Parameters

- `{GMTwerkSelector} subject`: The subject selector to get values from.
- `{GMTwerkSelector} target`: The target selector to follow.
- `{real|int64} time`: The time to take to transition to the target value each time it becomes different.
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
- `{method} onDone`: Action to perform when `done()` is explicitly called.
- `{method} onLost`: Action to perform when the subject selector becomes inaccessible.
- `{method} onNudge`: Action to perform when the target value becomes different from the subject.
- `{method} onReach`: Action to perform when the target value is reached.
- `{method} onStop`: Action to perform if explicitly stopped.
- `{real} y0`: The vertical value in the channel's curve to treat as the lower limit. Default: 0
- `{real} y1`: The vertical value in the channel's curve to treat as the upper limit. Default: 1

## Examples

### Example 1

Make a wobbly zoom effect when a button is moused over.

**Create event (`obj_button`)**
```
scale = 1;
_scale = 1;
ChannelTrack(InstanceVar("scale"), InstanceVar("_scale"), 750, ac_wobble_grow);
```

**Step event (`obj_button`)**
```
_scale = position_meeting(mouse_x, mouse_y, id) ? 1.25 : 1;
```

**Draw event (`obj_button`)**
```
draw_sprite_ext(sprite_index, image_index, x, y, scale, scale, 0, image_blend, image_alpha);
```

*Note: The animation curve should connect (0, 0) to (1, 1), and consist of several "humps" that start low and trend higher to the right.*

### Example 2

Make a hint that eases in when the player's mouse is over the top end of the screen, and eases back out when the mouse moves away.

**Create event (`obj_top_hint`)**
```
top_margin = 64;
spacing = 4;
y = -top_margin;
_y = y;
hint = "You should do XYZ.";
ChannelTrack(InstanceVar("y"), InstanceVar("_y"), 750, ac_enter);
```

**Step event (`obj_top_hint`)**
```
_y = (device_mouse_y_to_gui(0) < top_margin) ? 0 : -top_margin;
```

**Draw GUI event (`obj_top_hint`)**
```
var gui_width = display_get_gui_width();
draw_set_colour(c_white);
draw_rectangle(0, y, gui_width, y+top_margin, false);
draw_set_colour(c_black);
draw_rectangle(0, y, gui_width, y+top_margin, true);
draw_set_font(fnt_hint);
draw_text(spacing, y+spacing, hint);
```

*Note: The animation curve should connect (0, 0) to (1, 1), and look like an upside-down image of the general motion you want.*
