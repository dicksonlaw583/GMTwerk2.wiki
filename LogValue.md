# `LogValue`

```
LogValue(subject, size, interval, <opts>)
```

`LogValue` periodically logs historical values of the given subject selector.

## Parameters

- `{GMTwerkSelector} subject`: The subject selector to get values from.
- `{int} size`: Maximum number of old values to retain. If this size is reached, the oldest values will be discarded to make way for new ones. Can be `infinity` to keep track of as many as memory will allow.
- `{real|int64} interval`: The time interval between logging attempts. You can set it to:
	- A value greater than 0: Log subject values periodically.
	- Exactly 0: Log only upon change of the subject value.
	- A value less than 0: Log subject values periodically, but only upon change since last run.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onDone`: Action to perform after the last iteration.
- `{method} onLog`: Action to perform upon every time a new value is logged. Will be given the logged value as a parameter.
- `{method} onLost`: Action to perform when the subject selector becomes inaccessible.
- `{method} onStop`: Action to perform if explicitly stopped.
- `{*} startValue`: The default value to fill the log with and to start with. Applies only when `size` is finite. Default: Current value from `subject`.
- `{real|int64} time`: The time to wait until the first iteration. Default: Value set for `interval`

## Extra Methods

- `log(<value>)`: Log the optional given value. If no value is given, the subject selector's current value will be logged.
- `get(<n>)`: Return a historical value of the subject selector. If no value is given for `n`, the previous value will be given. If a value is given:
	- `0...size-1`: Logged values from oldest to newest
	- `-1...-size`: Logged values from newest to oldest

## Examples

### Example 1

Show debug messages for whenever a global variable changes.

**Create event (`obj_controller`)**
```
LogValue(GlobalVar("points"), 1, 0, [
	"onLog", function(v) {
		show_debug_message("Score changed to: " + string(v));
	}
]);
```

### Example 2

Draw a trail of coloured sprites for what a unit looked like over the past second.

**Create event (`obj_mage_unit`)**
```
trail_n = 5;
trail_duration = 1000;
trail_blend = c_cyan;
trail_logger_sprite_index = LogValue(InstanceVar("sprite_index"), trail_n, trail_duration/trail_n);
trail_logger_image_index = LogValue(InstanceVar("image_index"), trail_n, trail_duration/trail_n);
trail_logger_x = LogValue(InstanceVar("x"), trail_n, trail_duration/trail_n);
trail_logger_y = LogValue(InstanceVar("y"), trail_n, trail_duration/trail_n);
```

**Draw event (`obj_mage_unit`)**
```
for (var i = 0; i < trail_n; ++i) {
	draw_sprite_ext(
		trail_logger_sprite_index.get(i),
		trail_logger_image_index.get(i),
		trail_logger_x.get(i),
		trail_logger_y.get(i),
		1, 1, 0, trail_blend, (i+1)/trail_n
		);
}
draw_self();
```
