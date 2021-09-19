# `QueueValue`

```
QueueValue(interval, onPop, <opts>)
```

`QueueValue` enqueues incoming values and releases them one-by-one in fixed time intervals.

If the queue is empty, the first pushed value will be released immediately, but subsequent values pushed within the fixed time interval will be spaced apart. This makes it useful for buffering frequently incoming actions and messages, while remaining immediately responsive.

## Parameters

- `{real|int64} interval`: The time interval between releases.
- `{method} onPop`: Action to perform whenever a value is released. The method should take the released value as an argument.

## Options

See [Central Idea > Passing Options](Central-Idea#passing-options) for how to use the `<opts>` parameter.

- `{GMTwerkBank} bank`: Specify a [custom bank](Helper-Hosted-vs-Self-Hosted#custom-banks) to enqueue into.
- `{bool} deltaTime`: Whether this actor runs using delta time. Default: Value set for `GMTWERK_DEFAULT_TIME_MODE`
- `{method} onClear`: Action to perform when the queue is explicitly cleared.
- `{method} onPush`: Action to perform every time a new value is enqueued. The method can take the pushed value as an argument.
- `{real|int64} time`: The time to wait until the first iteration. Default: Value set for `interval`

## Extra Methods

- `clear()`: Explicitly clear the queue and trigger `onClear`.
- `pop()`: Pop the next value from the queue and return it. Triggers `onPop`.
- `push(val)`: Push `val` into the queue and trigger `onPush`.
- `size()`: Returns the number of pending values.
- `top(<n>)`: Return the `n+1`th upcoming value. If `n` is unspecified, return the immediate upcoming value. If there is nothing at that position, return `undefined`.

## Examples

### Example 1

Play a sound response to each press of a number key, in the order that they are pressed and with at least 250ms between each.

**Create event (`obj_piano_controller`)**
```
soundQueue = QueueValue(250, function(num) {
	audio_play_sound(asset_get_index("snd_key_" + string(num)), 1, false);
});
```

**Step event (`obj_piano_controller`)**
```
for (var i = 0; i <= 9; ++i) {
	if (keyboard_check_pressed(ord("0")+i)) {
		soundQueue.push(i);
	}
}
```

### Example 2

Draw a message inbox where received messages are spaced at least 1 second apart.

**Create event (`obj_message_inbox`)**
```
inbox = [];
inboxSize = 5;
inboxQueue = QueueValue(1000, function(msg) {
	array_push(inbox, msg);
	if (array_length(inbox) > inboxSize) {
		array_delete(inbox, 0, 1);
	}
});

receive = function(msg) {
	inboxQueue.push(msg);
};
```

**Draw event (`obj_message_inbox`)**
```
draw_set_colour(c_white);
draw_rectangle(x, y, x+640, y+inboxSize*64, false);
draw_set_font(fnt_messages);
draw_set_colour(c_dkgray);
for (var i = array_length(inbox)-1; i >= 0; --i) {
	draw_text(x, y+64*i, inbox[i]);
}
```
