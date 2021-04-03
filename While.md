# `While`

```
While(interval, condition, onIterate, <opts>)
```

`While` repeats an action periodically as long as the given condition method is true.

## Parameters

- `{real|int64} interval`: The time interval between iterations.
- `{method} condition`: A method that returns whether this actor should keep iterating.
- `{method} onIterate`: The action to perform.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onDone`: Action to perform after the last iteration.
- `{method} onStop`: Action to perform if explicitly stopped.
- `{real|int64} time`: The time to wait until the first iteration. Default: Value set for `interval`

## Examples

### Example 1

Keep repeating a heartbeat sound until there are no more enemies.

**Create event (`obj_player`)**

```
heartbeat = While(750, function() {
    return instance_exists(obj_enemy);
}, function() {
    audio_play_sound(snd_heartbeat, 1, false);
});
```

### Example 2

Keep shooting periodically at the player until out of range.

**Create event (`obj_enemy`)**

```
shooter = undefined;
range = 450;
rate = 4;
```

**Step event (`obj_enemy`)**

```
if (distance_to_object(obj_player) < range && is_undefined(shooter)) {
    shooter = While(1000/rate, function() {
        return distance_to_object(obj_player) < range;
    }, function() {
        with (instance_create_layer(x, y, layer, obj_bullet)) {
            speed = 6;
            direction = point_direction(x, y, obj_player.x, obj_player.y);
        }
    }, [
        "onDone", function() {
            shooter = undefined;
        }
    ]);
}
```
