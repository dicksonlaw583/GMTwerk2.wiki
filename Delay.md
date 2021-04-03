# `Delay`

```
Delay(time, onDone, <opts>)
```

`Delay` executes some method in the future after a certain delay. This is designed to replace one-shot alarms.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onStop`: Action to perform if explicitly stopped.

## Examples

### Example 1

Shoot a bullet with the space key and a cooldown of 0.5 seconds.

**Create event (`obj_player`)**
```
can_shoot = true;
```

**Step event (`obj_player`)**
```
if (keyboard_check(vk_space) && can_shoot) {
	with (instance_create_layer(x, y, layer, obj_bullet)) {
        speed = 6;
        direction = other.direction;
    }
    can_shoot = false;
	Delay(500, function() {
		can_shoot = true;
	});
}
```

### Example 2

Go to the room `rm_gameover` after 3 minutes, unless all `obj_enemy` instances are destroyed.

**Create event (`obj_controller`)**
```
gameover_delayer = Delay(180000, function() {
	room_goto(rm_gameover);
})
```

**Step event (`obj_controller`)**
```
if (!instance_exists(obj_enemy) && !is_undefined(gameover_delayer)) {
    gameover_delayer.stop();
	gameover_delayer = undefined;
}
```
