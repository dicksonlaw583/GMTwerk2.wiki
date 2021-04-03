# `ZenosTrack`

```
ZenosTrack(subject, target, fraction, <opts>)
```

`ZenosTrack` smoothly synchronizes a variable with another variable by going a fraction of the distance to the target every step, then snapping when the distance falls under a tolerance (default 1).

## Parameters

- `{GMTwerkSelector} subject`: The subject selector to get values from.
- `{GMTwerkSelector} target`: The target selector to follow.
- `{real} fraction`: The fraction of the distance to go each step. Must lie strictly between 0 and 1.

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
- `{real} tolerance`: The distance at which to snap directly to the target value. Default: 1

## Examples

### Example 1

Get a pet to gradually follow the player's coordinates.

**Create event (`obj_pet`)**
```
var owner = obj_player.id;
ZenosTrack(InstanceVar("x"), InstanceVar("x", owner), 0.20);
ZenosTrack(InstanceVar("y"), InstanceVar("y", owner), 0.20);
```

### Example 2

Make a hint that fades in when the player's mouse is over the top end of the screen, and fades back out when the mouse moves away.

**Create event (`obj_top_hint`)**
```
hint_alpha = 0;
_hint_alpha = 0;
top_margin = 64;
spacing = 4;
hint = "You should head north.";
ZenosTrack(InstanceVar("hint_alpha"), InstanceVar("_hint_alpha"), 0.1);
```

**Step event (`obj_top_hint`)**
```
_hint_alpha = (device_mouse_y_to_gui(0) < top_margin) ? 1 : 0;
```

**Draw GUI event (`obj_top_hint`)**
```
var gui_width = display_get_gui_width();
if (hint_alpha > 0) {
	draw_set_alpha(hint_alpha);
	draw_set_colour(c_white);
	draw_rectangle(0, 0, gui_width, top_margin, false);
	draw_set_colour(c_black);
	draw_rectangle(0, 0, gui_width, top_margin, true);
	draw_set_font(fnt_hint);
	draw_text(spacing, spacing, hint);
	draw_set_alpha(1);
}
```
