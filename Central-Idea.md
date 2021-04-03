# Central Idea

## Overview

GMTwerk 2 aims to package common Step event code patterns into lightweight "actors", then queue them aside into "banks". These "banks" can then run enqueued "actors" in the background. This reduces the size of Step event code and allows follow-up actions to be specified at source.

### Example: Replacing Self-Restarting Alarm Event with `Repeat`

**Original**

Create:
```
alarm[0] = room_speed;
```

Alarm 0:
```
audio_play_sound(snd_beep, 1, false);
alarm[0] = room_speed;
```

**With GMTwerk 2**

Create:
```
Repeat(1000, infinity, function() {
    audio_play_sound(snd_beep, 1, false);
});
```

Notice the following in the version using GMTwerk 2:

- There is no additional code to specify in other events with GMTwerk 2. `Repeat` generates a `RepeatActor` actor and queues it in the background to run every step. There are more functions like this in GMTwerk 2.
- The follow-up action (i.e. `audio_play_sound(snd_beep, 1, false);`) is specified where the self-repeating cycle is started.

## Recommended Starters

GMTwerk 2 comes with many different actors for various tasks. If you are new to the library, here are some common actors that you can start with:

### Delays

- [`Delay`](Delay): Run an action after a certain delay.
- [`Repeat`](Repeat): Repeat an action with a certain delay in between.
- [`Itinerary`](Itinerary): Run a series of actions with a given timetable.

### Animating Values

These help you animate values smoothly. There are 3 main types:

- "Tweens" move one way and end up at the target value.
- "Twerks" move back and forth between the target value and the original value, ending at the original value.
- "Tracks" monitor two selectors, and when their values become different, move the first selector towards the second selector.

- [`Tween`](Tween): Select a value and transition it to a target value over a set amount of time.
- [`ZenosTween`](ZenosTween): Select a value and transition it to a target value by a fraction of the distance every step.
- [`Track`](Track): Same as `Tween`, except the target is another value selector.
- [`ZenosTrack`](ZenosTrack): Same as `ZenosTween`, except the target is another value selector.
- [`FlashTwerk`](FlashTwerk): Blink back and forth between the current value and a target value.
- [`ShakeTwerk`](ShakeTwerk): Create a shaking effect centered at the current value and vibrating up to the target value.
- [`WaveTwerk`](WaveTwerk): Transition back and forth between the current value and a target value.

## Passing Options

All GMTwerk 2 actors come with an optional `<opts>` argument for additional options, which takes an array of alternating key-value entries. Consult the entry for each actor type for what is accepted. Here is an example of using the `onDone` option in `Tween`:

```
Tween(InstanceVar("image_alpha"), 0, 500, [
    "onDone", function() {
        instance_destroy();
    }
]);
```

## The Lifecycle of a GMTwerk 2 Actor

All GMTwerk 2 actors inherit off the `GMTwerkActor` class, which is a self-contained finite state machine implementing 5 states as illustrated below (each is a value in the `GMTWERK_STATE` enum):

```
*
|
|
v
ACTIVE --+--> DONE ----+
 |  ^    |             |
 |  |    +--> STOPPED -+--> X
 |  |    |             |
 v  |    +--> LOST ----+
PAUSED
```

- `GMTWERK_STATE.ACTIVE`: The actor is alive and will act once every step.
- `GMTWERK_STATE.PAUSED`: The actor is paused and will skip if asked to act. You can send an active actor `actor` to this state using `actor.pause();` or `actor.pause(true);`, and back to the active state using `actor.unpause();` or `actor.pause(false);`.
- `GMTWERK_STATE.DONE`: The actor has successfully completed its task, and will be dequeued the next step. You can force an actor `actor` to finish using `actor.done()`.
- `GMTWERK_STATE.STOPPED`: The actor has been interrupted midway, and will be dequeued the next step. You can interrupt an actor `actor` and send it to this state using `actor.stop()`.
- `GMTWERK_STATE.LOST`: The subject that the actor is trying to act on ceased to exist, and the actor can no longer continue. It will be dequeued next step.

When an actor is generated and enqueued, it starts in the `GMTWERK_STATE.ACTIVE` state. Under normal conditions, it will act every step in the background until it finishes.
