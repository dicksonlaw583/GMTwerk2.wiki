# `Repeat`

```
Repeat(interval, repeats, onIterate, <opts>)
```

`Repeat` repeats an action periodically for a specified number of times. This is designed to replace self-restarting alarms.

## Parameters

- `{real|int64} interval`: The time interval between iterations.
- `{int} repeats`: Number of times to repeat the action. Can be `infinity` to repeat indefinitely.
- `{method} onIterate` The action to perform.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onDone`: Action to perform after the last iteration.
- `{method} onStop`: Action to perform if explicitly stopped.
- `{real|int64} time`: The time to wait until the first iteration. Default: Value set for `interval`

## Examples

### Example 1

Spawn an asteroid off the top of the screen at a random `x` position every 2 seconds.

**Create event (`obj_asteroid_controller`)**
```
spawner = Repeat(2000, infinity, function() {
	instance_create_layer(irandom_range(100, room_width-100), -100, layer, obj_asteroid);
});
```

### Example 2

Upon pressing space, create 5 bullets with a delay of 0.25 seconds between each.

**Create event (`obj_player`)**
```
can_shoot = true;
shooter = undefined;
```

**Step event (`obj_player`)**
```
if (keyboard_check_pressed(vk_space) && can_shoot) {
	can_shoot = false;
    shooter = Repeat(250, 5, function() {
		instance_create_layer(x, y, layer, obj_bullet);
	}, [
		"onDone", function() {
			can_shoot = true;
			shooter = undefined;
		}
	]);
}
```
