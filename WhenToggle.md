# `WhenToggle`

```
WhenToggle(condition, onFalseTrue, onTrueFalse, <opts>)
```

`WhenToggle` runs some specified action when the given condition changes from false to true or vice versa between steps.

## Parameters

- `{method} condition`: A method that returns a boolean value.
- `{method} onFalseTrue`: The action to run when the value returned by `condition` changes from false to true.
- `{method} onTrueFalse`: The action to run when the value returned by `condition` changes from true to false.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onDone`: Action to perform if the `done` method is explicitly called.
- `{method} onStop`: Action to perform if explicitly stopped.
- `{bool} toggleState`: Override the initial state of the condition that this actor sees. Default: Value given by `condition()` when the actor is first created

## Examples

### Example 1

Play different splash sounds when the player enters or exits water.

**Create event (`obj_player`)**
```
splasher = WhenToggle(function() {
    return place_meeting(x, y, obj_water);
}, function() {
    audio_play_sound(snd_splash_in, 1, false);
}, function() {
    audio_play_sound(snd_splash_out, 1, false);
});
```

### Example 2

Play an "ow" sound once, take damage and temporarily turn red when a player collides with an enemy.

**Create event (`obj_player`)**
```
colliding_enemy = noone;
collider = WhenToggle(function() {
    colliding_enemy = instance_place(x, y, obj_enemy);
    return colliding_enemy != noone;
}, function() {
    audio_play_sound(snd_ow, 1, false);
    hp -= colliding_enemy.damage;
    image_blend = c_red;
}, function() {
    image_blend = c_white;
});
```
