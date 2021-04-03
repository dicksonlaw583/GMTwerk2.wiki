# `Workflow`

```
Workflow(actions, <opts>)
```

`Workflow` runs an array of action methods in order, starting the next when the current one is done. These methods can optionally return GMTwerk actors, in which case `Workflow` will wait for it to finish before moving onto the next action method.

## Parameters

- `{method[]} actions` An array of one or more methods.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{bool} deltaTime`: Whether this actor runs using delta time. **The subsidiary actors' `deltaTime` setting must all match this, no mixing of step-based and delta-time-based actors is allowed.** Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onDone`: Action to perform after the last provided action method is done.
- `{method} onLost`: Action to perform if any of the returned GMTwerk actors report a "lost" event.
- `{method} onStop`: Action to perform if this actor or any of the returned GMTwerk actors is explicitly stopped.

## Examples

### Example 1

Play 3 sounds spaced 0.75 seconds apart, then shake once.

**Create event (`obj_ttc_chime`)**
```
Workflow([
		function() {
				return ForEach(750, [snd_ding, snd_dang, snd_dong], function(snd) {
						audio_play_sound(snd, 1, false);
				});
		},
		function() {
				return ShakeTwerk(InstanceVar("x"), x+32, 1, 500)
		}
]);
```

### Example 2

Float down, remain for 5 seconds, then fade out and self-destruct.

**Create event (`obj_gameover`)**
```
Workflow([
		function() {
				return Tween(InstanceVar("y").set(-sprite_height), y, 750);
		},
		function() {
				return Delay(5000);
		},
		function() {
				return Tween(InstanceVar("image_alpha"), 0, 750);
		}
], [
	"onDone", function() {
		instance_destroy();
	}
]);
```
