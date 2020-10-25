# `Workflow`

Normal Syntax:
```
Workflow(actors, <opts>)
```

Self-Hosted Syntax:
```
new WorkflowActor(actors, <opts>)
```

`Workflow` runs an array of **self-hosted** GMTwerk actors in order, starting the next when the current one is done.

## Parameters

- `{GMTwerkActor[]} actors` An array of one or more **self-hosted** GMTwerk actors.

## Options

- `{bool} deltaTime`: Whether this actor runs using delta time. **The subsidiary actors' `deltaTime` setting must all match this, no mixing of step-based and delta-time-based actors is allowed.** Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onDone`: Action to perform after the last provided actor is done.
- `{method} onLost`: Action to perform if any of the provided actors report a "lost" event.
- `{method} onStop`: Action to perform if this actor or any provided actor is explicitly stopped.

## Examples

### Example 1

Play 3 sounds spaced 0.75 seconds apart, then shake once.

**Create event (`obj_ttc_chime`)**
```
Workflow([
	new ForEachActor(750, [snd_ding, snd_dang, snd_dong], function(snd) {
		audio_play_sound(snd, 1, false);
	}),
	new ShakeTwerkActor(InstanceVar("x"), x+32, 1, 500),
]);
```

### Example 2

Float down, remain for 5 seconds, then fade out and self-destruct.

**Create event (`obj_gameover`)**
```
Workflow([
	new TweenActor(InstanceVar("y").set(-sprite_height), y, 750),
	new DelayActor(5000, function() {}),
	new TweenActor(InstanceVar("image_alpha"), 0, 750),
], "onDone", function() {
	instance_destroy();
});
```
