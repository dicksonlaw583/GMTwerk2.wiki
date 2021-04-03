# Helper-Hosted vs. Self-Hosted

All GMTwerk 2 actors can be spawned in one of two ways:

## Helper-Hosted

This method can be used if the instance running the action:

- Is not persistent, and
- Will not be deactivated

This should be applicable for a large majority of use cases.

To use this method, use the helper function for the actor type:

```
Delay(500, function() {
    show_message("Hello World!");
});
```

This will spawn an instance of `__gmtwerk_host__` if it doesn't exist, which contains an internal `GMTwerkBank` that holds actors. This non-persistent helper host will automatically run enqueued actors in the background for you.

## Self-Hosted

### Single Default Bank

When helper hosting is not applicable, you can use the self-hosted syntax. Just add `gmtwerk_host();` to the Create event, and `gmtwerk_run();` to the Step event. This will add a `GMTwerkBank` named `__gmtwerk_self_host__` in the current instance and run it every step.

Create:
```
gmtwerk_host();
Delay(500, function() {
    show_message("Hello World!");
});
```

Step:
```
gmtwerk_run();
```

### Custom Banks

You can also create independent banks manually to get their enqueued actors to run in different events (e.g. Draw event) or under specific conditions (e.g. only when gameplay world is not paused). To do this, use the `GMTwerkBank` constructor, and call its `act` method.

`obj_game_controller` Create:
```
paused = false;
runtimeBank = new GMTwerkBank();
overlayBank = new GMTwerkBank();
```

`obj_game_controller` Step:
```
if (!paused) {
    runtimeBank.act();
}
```

`obj_game_controller` Draw GUI:
```
overlayBank.act();
```

Actors can then be enqueued to a specific bank using the optional `bank` parameter:

```
Delay(60000, function() {
    show_message("Time's up!");
}, [
    "bank", obj_game_controller.runtimeBank
]);
```

```
Repeat(int64(1), room_speed, function() {
    draw_set_text(fnt_text);
    draw_set_text(c_red);
    draw_text(32, 32, "WARNING!");
}, [
    "bank", obj_game_controller.overlayBank
]);
```
