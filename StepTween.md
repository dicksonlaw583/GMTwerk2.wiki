# `StepTween`

```
StepTween(subject, target, step, <opts>)
```

`StepTween` animates a variable to a new value by taking fixed-size increments every step, then snapping when close enough.

## Parameters

- `{GMTwerkSelector} subject`: The subject selector to get values from.
- `{real|int} target`: The target value to get to.
- `{real|int} step`: The size of the increment per step. Must be positive.

## Extra Methods

- `done()`: Jump directly to the target value and finish. This also calls the `onDone` callback.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{script} blend`: Specify a [blend kernel](Blend-Kernels) to use with the value. Default: None
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{bool} integerOnly`: Whether to set the selector only to integers while animating. Default: `false`
- `{method} onDone`: Action to perform after the target value is reached.
- `{method} onLost`: Action to perform when the subject selector becomes inaccessible.
- `{method} onStop`: Action to perform if explicitly stopped.

## Examples

### Example 1

Fade in a logo at a constant rate.

**Create event (`obj_logo`)**
```
StepTween(InstanceVar("image_alpha").set(0), 1, 0.02);
```

### Example 2

Create a typewriter effect.

**Create event (`obj_text`)**
```
text = "This is a typewriter effect.";
textProgress = 0;
StepTween(InstanceVar("textProgress"), string_length(text), 1);
```

**Draw event (`obj_text`)**
```
draw_set_font(fnt_text);
draw_set_colour(c_red);
draw_text(x, y, string_copy(text, 1, textProgress));
```
