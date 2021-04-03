# `WhenTrue`

```
WhenTrue(condition, onDone, <opts>)
```

`WhenTrue` runs some specified action and finishes when the given condition changes from false to true.

## Parameters

- `{method} condition`: A method that returns a boolean value.
- `{method} onDone`: The action to run when the value returned by `condition` changes from false to true.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onStop`: Action to perform if explicitly stopped.

## Examples

### Example 1

Go to the next room when Player 1's score reaches 500.

**Create event (`obj_controller`)**
```
WhenTrue(function() {
	return global.p1_score >= 500;
}, function() {
    room_goto_next();
});
```

### Example 2

Play a short piece of music, and go to the next room when it is done playing.

**Create event (`obj_jingle`)**
```
sinst_jingle = audio_play_sound(snd_jingle, 1, false);
WhenTrue(function() {
    return !audio_is_playing(sinst_jingle);
}, function() {
	room_goto_next();
});
```
