# `WaveTwerk`

```
WaveTwerk(subject, target, times, wavelength, <opts>)
```

`WaveTwerk` animates a selector to and from a target value using a wave specified by a function.

## Parameters

- `{GMTwerkSelector} subject`: The subject selector.
- `{real|int|colour} target`: The target value.
- `{int} times`: The number of times to repeat.
- `{real|int64} wavelength`: The round-trip time to and from the target value.

## Extra Methods

- `done()`: Jump directly back to the originating value and finish. This also calls the `onDone` callback.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{script} blend`: Specify a [blend kernel](Blend-Kernels) to use with the value. Default: None
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onDone`: Action to perform after the target value is reached.
- `{method} onLost`: Action to perform when the subject selector becomes inaccessible.
- `{method} onStop`: Action to perform if explicitly stopped.
- `{real|int64} phase`: The phase of the wave to start at. Default: 0
- `{bool} positiveOnly`: Whether the wave should only cover the distance between the current value and the target value (true), or if it should also cover the negative distance behind the current value (false). Default: `true`
- `{script} wave`: A function returning an amplitude between -1 and 1, given a phase of 0 and 1 and a `positiveOnly` parameter. You can write your own or use any of the 4 built-in waves:
	- `tw_sawtooth`
	- `tw_sawtooth_reverse`
	- `tw_sinusoid` (default)
	- `tw_triangle`

## Examples

### Example 1

Make a logo wobble up and down.

**Create event (`obj_logo`)**
```
WaveTwerk(InstanceVar("y"), y-32, infinity, 1000, ["positiveOnly", false]);
```

### Example 2

Make a text marquee scroll across the room twice before disappearing.

**Create event (`obj_text_marquee`)**
```
// Set up the text
text = "Important announcement! GMTwerk 2 is now available!"
draw_set_font(fnt_marquee);
textWidth = string_width(text);

// Move in position and twerk
WaveTwerk(InstanceVar("x").set(room_width), -textWidth, 2, 4000, ["wave", tw_sawtooth]);
```

**Draw event (`obj_text_marquee`)**
```
draw_set_font(fnt_marquee);
draw_set_colour(c_red);
draw_text(x, y, text);
```
