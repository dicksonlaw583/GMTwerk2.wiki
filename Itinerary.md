# Itinerary

```
Itinerary(time, itinerary, <opts>)
```

`Itinerary` keeps an internal clock and performs actions at specified time points, then finishes after the last action is done. This can be used to replace timelines.

## Parameters

- `{real|int64} time`: The time to start at. If it is greater than 0, it becomes a count-down timer, and the moments must be ordered high-to-low. Otherwise, it becomes a count-up timer, and the moments must be ordered low-to-high.
- `{[real|int64,method][]|Iterable} itinerary`: The list of moments and their associated actions. Must be in one of the following forms:
    - An array of time-method pair arrays
    ```
    [
        [1000, function() { audio_play_sound(snd_1, 1, false); }],
        [2000, function() { audio_play_sound(snd_2, 1, false); }],
    ]
    ```
    - An iterator struct implementing `hasNext()` and `next()`, placing the current moment's time in `.index` and action in `.value`.
    ```
    {
        _i: 0,
        _sounds: [snd_1, snd_2],
        index: 1000,
        value: function() { audio_play_sound(_sounds[_i], 1, false); },
        hasNext: function() { return _i < array_length(_sounds); },
        next: function() { index += 1000; ++_i; },
    }
    ```

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onDone`: Action to perform after the last moment in the itinerary.
- `{method} onStop`: Action to perform if explicitly stopped.

## Examples

### Example 1

A 90-second timekeepr that gives 3 warning beeps on its 3 final seconds and goes to `rm_gameover` when it elapses.

**Create event (`obj_controller`)**
```
timekeeper = Itinerary(90000, [
    [3000, function() { audio_play_sound(snd_warning_beep, 1, false); }],
    [2000, function() { audio_play_sound(snd_warning_beep, 1, false); }],
    [1000, function() { audio_play_sound(snd_warning_beep, 1, false); }],
    [0, function() { room_goto(rm_gameover); }],
]);
```

### Example 2

Create 6 rainbow-coloured bullets in sequence with a delay of 0.25 seconds in between when space is pressed.

**Create event (`obj_player`)**
```
can_shoot = true;
shooter = undefined;
```

**Step event (`obj_player`)**
```
if (keyboard_check(vk_space) && can_shoot) {
    can_shoot = false;
    shooter = Itinerary(0, {
        _i: 0,
        my: id,
        value: function() {
            with (instance_create_layer(my.x, my.y, my.layer, obj_bullet)) {
                speed = 5;
                direction = other.my.direction;
                image_blend = make_colour_hsv(255*_i/6, 192, 255);
            }
        }
        hasNext: function() { return _i < 6; },
        next: function() { index += 250; ++_i; },
    }, [
        "onDone", function() {
            can_shoot = true;
            shooter = undefined;
        }
    ]);
}
```
