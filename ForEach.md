# `ForEach`

```
ForEach(interval, iterable, onIterate, <opts>)
```

`ForEach` repeats an action for each entry in an array or iterator. On each iteration, the action will be given the value and index of the current value.

## Parameters

- `{real|int64} interval`: The time interval between iterations.
- `{array|Iterable} iterable`: An array, or a struct implementing `hasNext()` and `next()`.
- `{method} onIterate`: Action to perform upon each iteration (will be passed the value and index).

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onDone`: Action to perform after the last iteration.
- `{method} onStop`: Action to perform if explicitly stopped.
- `{real|int64} time`: The time to wait until the first iteration. Default: Value set for `interval`

## Examples

### Example 1

Play 3 sounds in sequence, spaced 0.75 seconds apart.

**Create event (`obj_ttc_chime`)**
```
ForEach(750, [snd_ding, snd_dang, snd_dong], function(snd) {
	audio_play_sound(snd, 1, false);
});
```

### Example 2

Spawn a line of 20 soldiers, spaced 32 pixels apart, with 0.5 seconds of pause between each.

**Create event (`obj_soldier_generator`)**
```
ForEach(500, {
	_n: 20,
	_spacing: 32,
	index: 0,
	value: 0,
	hasNext: function() { return index < _n; },
	next: function() { value = _spacing*(++index); },
}, function(dx) {
	instance_create_layer(x+dx, y, layer, obj_soldier);
});
```
