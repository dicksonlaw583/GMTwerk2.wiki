# `StepTrack`

```
StepTrack(subject, target, step, <opts>)
```

`StepTrack` syncrhonizes a variable to another by taking fixed-size increments every step, then snapping when close enough.

## Parameters

- `{GMTwerkSelector} subject`: The subject selector to get values from.
- `{GMTwerkSelector} target`: The target selector to get to.
- `{real|int} step`: The size of the increment per step. Must be positive.

## Extra Methods

- `done()`: Jump directly to the target value and finish. This also calls the `onDone` callback.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{script} blend`: Specify a [blend kernel](Blend-Kernels) to use with the value. Default: None
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{bool} integerOnly`: Whether to set the selector only to integers while animating. Default: `false`
- `{method} onDone`: Action to perform when `done()` is explicitly called.
- `{method} onLost`: Action to perform when the subject selector becomes inaccessible.
- `{method} onNudge`: Action to perform when the target value becomes different from the subject.
- `{method} onReach`: Action to perform when the target value is reached.
- `{method} onStop`: Action to perform if explicitly stopped.

## Examples

### Example 1

Make a ticking effect for a score counter.

**Create event (`obj_score_counter`)**
```
points = 0;
_points = 0;
StepTrack(InstanceVar("_points"), InstanceVar("points"), 1);
```

**Draw GUI event (`obj_score_counter`)**
```
draw_set_font(fnt_score);
draw_set_colour(c_navy);
draw_text("Score: " + string(_points));
```

### Example 2

Smoothly animate a checkbox sprite to its last frame when it is checked, and back to its first frame when it is unchecked.

**Create event (`obj_checkbox`)**
```
image_speed = 0;
image_index = 0;
_image_index = 0;
checked = false;
StepTrack(InstanceVar("image_index"), InstanceVar("_image_index"), 1);
```

**Step event (`obj_checkbox`)**
```
if (mouse_check_button_released(mb_left) && position_meeting(mouse_x, mouse_y, id)) {
	checked = !checked;
}
_image_index = checked ? image_number-1 : 0;
```
