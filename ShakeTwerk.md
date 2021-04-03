# `ShakeTwerk`

```
ShakeTwerk(subject, target, times, length, <opts>)
```

`ShakeTwerk` creates a randomized shaking effect between the selector's current value and the target value, with an optional decay over time.

## Parameters

- `{GMTwerkSelector} subject`: The subject selector.
- `{real|int|colour} target`: The target value.
- `{int} times`: The number of times to repeat.
- `{real|int64} length`: The duration of the shake.

## Extra Methods

- `done()`: Jump directly back to the originating value and finish. This also calls the `onDone` callback.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{script} blend`: Specify a [blend kernel](Blend-Kernels) to use with the value. Default: None
- `{method|undefined} decay`: The tweening equation to use to decay the amplitude down to 0 over the duration of the shake. If set to `undefined`, the amplitude remains constant. Default: `te_quadratic_out`
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onDone`: Action to perform after the target value is reached.
- `{method} onLost`: Action to perform when the subject selector becomes inaccessible.
- `{method} onStop`: Action to perform if explicitly stopped.
- `{bool} positiveOnly`: Whether the wave should only cover the distance between the current value and the target value (true), or if it should also cover the negative distance behind the current value (false). Default: `false`

## Examples

### Example 1

Make an avatar shake whenever it is damaged.

**Create event (`obj_controller`)**
```
hp = 100;
shakeDelta = 0;
shaker = undefined;
damage = function(amount) {
	hp -= amount;
	if (!is_undefined(shaker)) {
		shaker.stop();
	}
	shaker = ShakeTwerk(InstanceVar("shakeDelta"), max(2, amount/8), 1, 750);
};
```

**Draw GUI event (`obj_controller`)**
```
draw_sprite(spr_player_avatar, 0, 24+shakeDelta, 24);
```

### Example 2

Add random noisy shadows behind a logo for a horror-like effect.

**Step event (`obj_logo`)**
```
if (random(1) < 1/room_speed) {
	instance_create_depth(x+random_range(-2, 2), y+random_range(-2, 2), depth+1, obj_logo_noise);
}
```

**Create event (`obj_logo_noise`)**
```
image_alpha = random_range(0.2, 0.8);
ShakeTwerk(InstanceVar("x"), x+4, 1, irandom_range(500, 1000), [
	"decay", undefined,
	"onDone", function() {
		instance_destroy();
	}
]);
```
