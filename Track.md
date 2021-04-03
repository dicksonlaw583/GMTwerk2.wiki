# `Track`

```
Track(subject, target, time, <opts>)
```

`Track` smoothly synchronizes a value with another by tweening whenever the two values become different.

## Parameters

- `{GMTwerkSelector} subject`: The subject selector to get values from.
- `{GMTwerkSelector} target`: The target selector to follow.
- `{real|int64} time`: The time to take to transition to the target value each time it becomes different.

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
- `{script} type`: Specify a [tween equation](Tween-Equation) to use with the value. Default: `te_swing`

## Examples

### Example 1

Smoothly animate a 6-frame door sprite to open/close when the space bar is pressed with the player in contact with it from below.

**Create event (`obj_door`)**
```
image_speed = 0;
open = false;
image_index = 0;
_image_index = 0;
Track(InstanceVar("image_index"), InstanceVar("_image_index"), 750, ["type", te_linear]);
```

**Step event (`obj_door`)**
```
if (keyboard_check_pressed(vk_space) && place_meeting(x, y+1, obj_player)) {
	open = !open;
	_image_index = open ? 5 : 0;
}
```

### Example 2

Smoothly animate a subtle zoom effect when a button is moused over.

**Create event (`obj_button`)**
```
scale = 1;
_scale = 1;
Track(InstanceVar("scale"), InstanceVar("_scale"), 500);
```

**Step event (`obj_button`)**
```
_scale = position_meeting(mouse_x, mouse_y, id) ? 1.25 : 1;
```

**Draw event (`obj_button`)**
```
draw_sprite_ext(sprite_index, image_index, x, y, scale, scale, 0, image_blend, image_alpha);
```
