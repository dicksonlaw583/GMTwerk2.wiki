# `FlashTwerk`

```
FlashTwerk(subject, target, times, onTime, offTime, <opts>)
```

`FlashTwerk` jumps a selector to and from a target value.

## Parameters

- `{GMTwerkSelector} subject`: The subject selector.
- `{real|int|colour} target`: The target value.
- `{int} times`: The number of times to repeat.
- `{real|int64} onTime`: The time to stay on the target value.
- `{real|int64} offTime`: The time to stay on the original value.

## Extra Methods

- `done()`: Jump directly back to the originating value and finish. This also calls the `onDone` callback.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{bool} flashOn`: Whether to start at the target value (true) or at the source value (false). Default: true
- `{method} onDone`: Action to perform after the target value is reached.
- `{method} onLost`: Action to perform when the subject selector becomes inaccessible.
- `{method} onStop`: Action to perform if explicitly stopped.

## Examples

### Example 1

Make a unit blink every 2 seconds. Its frame 0 has open eyes and frame 1 closed eyes.

**Create event (`obj_unit`)**
```
image_speed = 0;
blink = FlashTwerk(InstanceVar("image_index").set(0), 1, infinity, 150, 2000, ["flashOn", false]);
```

### Example 2

Draw a flashing HP figure as long as a player's HP is 10 or less.

**Create event (`obj_controller`)**
```
hp = 50;
lowHpFlash = undefined;
showHp = true;
```

**Step event (`obj_controller`)**
```
if (hp < 10) {
	if (is_undefined(lowHpFlash)) {
		lowHpFlash = FlashTwerk(InstanceVar("showHp"), false, infinity, 250, 250);
	}
} else {
	if (!is_undefined(lowHpFlash)) {
		lowHpFlash.stop();
		lowHpFlash = undefined;
	}
}
```

**Draw GUI event (`obj_controller`)**
```
draw_set_font(fnt_hud);
if (showHp) {
	draw_set_colour((hp < 10) ? c_red : c_black);
	draw_text(64, 32, string(hp));
}
```
